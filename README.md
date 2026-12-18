# pistachio-demo

A playground for [pistachio](https://github.com/winebarrel/pistachio) on
Cloudflare Workers. Visitors edit two schema files and see the DDL
`pista diff` prints for them. No database is involved.

pistachio parses SQL with pg_query_go, which calls libpg_query through cgo, so
it does not run inside a Worker. The Worker serves the page and forwards
`/api/*` to a [Cloudflare Container](https://developers.cloudflare.com/containers/)
that runs `pista`:

- `public/` holds the page and the sample schemas it starts with. The editors
  use CodeMirror, loaded from jsDelivr.
- `src/index.ts` is the Worker. It sends each `/api/*` request to one of a few
  container instances; `pista diff` keeps no state, so any instance can serve
  any request.
- `server/` is the HTTP server inside the container. `POST /api/diff` writes
  the two schemas to a temporary directory and runs `pista diff` on them.
  `POST /api/fmt` and `POST /api/lint` run `pista fmt` and `pista lint` the
  same way.
- `Dockerfile` puts the pista release binaries and the server into one image.
  `PISTA_VERSIONS` names the releases, newest first; each is installed as
  `pista-<version>`. The lint rules of each release, from `rules/`
  in the source archive of its tag, are installed in
  `/usr/local/share/pista/rules/<version>`, one subdirectory per rule
  set. The server passes the chosen set to `pista lint` with `--rules`.
  The runtime image is distroless (no shell or package manager), every file
  it adds is read-only, and the server runs as an unprivileged user that can
  write only the temporary directories.

## Requirements

- A Cloudflare account on the Workers Paid plan (Containers need it)
- Docker, to build the container image
- Node.js 22 or later

## Run locally

```sh
npm install
npm run dev
```

The first request waits for the container to start.

## Checks

```sh
npm run lint       # Biome
npm run typecheck  # tsc
npm run build      # bundle the Worker and build the container image, without deploying
```

The project is built and deployed with [cf](https://github.com/cloudflare/cf),
the Cloudflare CLI (in beta). `cloudflare.config.ts` defines the Worker, its
bindings and the container; `wrangler.config.ts` holds what cf passes to
Wrangler, which it still uses to bundle the Worker. `npm run typecheck`
generates the `Env` type from `cloudflare.config.ts` into `.cloudflare/types`.

The Go server is checked with golangci-lint, using `.golangci.yml` at the
root. CI runs all of these on each pull request.

## Deploy

CI deploys `main` once the checks pass. It reads these from the repository
settings:

- `CLOUDFLARE_ACCOUNT_ID` (variable): the account to deploy to
- `CLOUDFLARE_API_TOKEN` (secret): an API token that can edit Workers scripts
  and Containers on that account

To deploy from your machine instead, run `npx cf auth login`, then:

```sh
npm run deploy
```

## Share links

The Share button saves both schemas and the options to Workers KV and copies
a link of the form `/p/<id>`. The ID is the start of the SHA-256 of what was
saved, so the same input always gets the same link. A share is kept with no
expiry and can be up to 128 KiB.

When pista returns an error, a Report issue button appears next to Fix with
AI. It saves a share the same way and opens a new issue on
[winebarrel/pistachio](https://github.com/winebarrel/pistachio/issues) with
the pista version, the share link and the error filled in.

The KV namespace is the `SHARES` binding in `cloudflare.config.ts`. It has no
`id`, so `cf deploy` creates the namespace on the first deploy and reuses it
after that. For that, the API token
also needs Workers KV Storage: Edit.

## AI examples and fixes

The "Try an AI example" button next to the title asks Workers AI
(`@cf/meta/llama-3.3-70b-instruct-fp8-fast`) for a small current schema and a
desired one that differs by one change, fills the editors with them and runs
the diff. The Worker picks the subject and the change at random from lists in
`src/index.ts`, so examples vary. What the model writes can be invalid SQL;
pista then says so in the output.

When pista reports an error, a "Fix with AI" button appears by the output. It
sends both files and the error to the same model, which returns the file the
error is about with the fix. The page puts that file in its editor and runs
the diff again. The request may be up to 24 KiB.

Each client address gets 5 AI calls a minute, examples and fixes together,
through the `AI_LIMIT` rate limit binding, and all clients together get 1000 a
day (UTC), counted in the `USAGE` KV namespace. The daily cap bounds what
Workers AI costs. KV is not atomic, so requests at the same moment can go
slightly over it.

## Lint

The Lint button checks current.sql and desired.sql with `pista lint` and
the [lint rules of pistachio](https://github.com/winebarrel/pistachio/tree/main/rules)
of the chosen release, unchanged. Each directory in `rules/`, such as
`pgwiki/` and `gitlab/`, is a rule set, and lint rules in the options
chooses the one to use. It is `pgwiki` at first. Each file is checked in a run of its own,
since `pista lint` reads the files it is given as one schema and the two
files define the same objects. The output has one line for each object that
breaks a rule. `-- pista:lint-ignore` in a file works as it does anywhere
else.

The release archives do not hold the rules, so the image takes them from the
source archive of each release tag. That archive is not in `checksums.txt`.

## Star count

The GitHub link in the header shows the star count of winebarrel/pistachio.
The Worker reads it from the GitHub API at `GET /api/stars` and caches it for
an hour. When the count cannot be read, the link shows without it.

Without a token, GitHub allows 60 requests an hour per IP address, and
Workers share their outgoing addresses, so the count may often be missing.
Set a token as a Worker secret to avoid that. A fine-grained personal access
token with no permissions is enough, since it only reads a public repository:

```sh
npx cf workers secrets update GITHUB_TOKEN --worker pistachio-demo \
  --type secret_text --text "$GITHUB_TOKEN"
```

The secret stays across deploys, so this is needed once.

## Updating pista

The playground offers the newest three pistachio releases. The page picks
one from the Options box; the newest is the default, and an option that a
release does not have is greyed out.

The `Update pista` workflow checks the pistachio releases every day. When the
newest three differ from `PISTA_VERSIONS` in `Dockerfile`, it opens a pull
request that replaces the list and enables auto-merge on it, so it merges once
CI passes. It can also be run by hand from the Actions tab.

The workflow opens the pull request with a token of the GitHub App that the
pistachio release workflow uses, not `GITHUB_TOKEN`. CI on a pull request that
`GITHUB_TOKEN` opens waits for approval, and a merge made with it does not
deploy main. The App needs **Contents** and **Pull requests** write access to
this repository, and the repository needs the `RELEASE_APP_CLIENT_ID` variable
and the `RELEASE_APP_PRIVATE_KEY` secret. **Allow auto-merge** under
Settings > General must be on.

## API

`POST /api/diff` takes

```json
{
  "version": "1.66.0",
  "current": "CREATE TABLE ...",
  "desired": "CREATE TABLE ...",
  "allow_drop": ["column"],
  "manage_routine": true,
  "bulk_alter": false,
  "explain": false
}
```

and returns `{"output": "..."}`, or `{"error": "..."}` when pista fails.
Without `version` it runs the newest release; a version the image does not
have is answered with 400.

`GET /api/versions` returns the releases in the image, newest first, each
with the `pista diff` and `pista fmt` options and the lint rule sets it has:
`{"versions": [{"version": "1.66.0", "options": ["manage-routine", ...], "rule_sets": ["gitlab", "pgwiki"]}]}`.

`POST /api/lint` takes
`{"version": "...", "current": "...", "desired": "...", "rule_set": "pgwiki"}`
and returns `{"output": "...", "warnings": "..."}`. `output` has one line for
each object that breaks a rule, and is left out when none does. `warnings` is
what `pista lint` wrote to standard error, such as a `-- pista:lint-ignore`
that names no rule. When either file fails to parse it returns
`{"error": "..."}`. A release whose rules the image lacks has no `lint` in its
`options` in `/api/versions`, and `/api/lint` answers 400 for it.
`rule_set` names the rule set to use, one of `rule_sets` in `/api/versions`.
Without it every set of the release is used. A name the release does not
have is answered with 400.

`POST /api/fmt` takes
`{"version": "...", "current": "...", "desired": "...", "align": true}`,
formats both with `pista fmt`, and returns `{"current": "...", "desired": "..."}`.
`align` adds `--align`, which pista has from 1.94.3. When either file fails to
parse it returns only `{"error": "..."}`, naming the file.
