# `trustless-build` action

GitHub Action that wires a runner to a Trustless Nix binary cache and runs a
build command. No long-lived secrets: the action mints an ephemeral SSH key
by exchanging the job's OIDC token, writes the AWS `credential_process`
profile and Nix substituter config, then runs your command.

## Usage

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # required — used to mint the exchange token
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: trustless-build/build-action@v1
        with:
          org-slug: your-org
          # Default command is `nix flake check`. Override as needed:
          # command: nix build .#my-package
```

The repo running this action must be mapped to a cache in your Trustless org
(via direct assignment or a cache access rule).

### Self-hosted Trustless

The defaults are those of trustless.build. For a deployment of your own, name it:

```yaml
        with:
          org-slug: your-org
          api-endpoint: https://<dashboard host>/api
          audience: <dashboard host>
```

If the dashboard's certificate comes from a private CA, put that CA's
certificate in a PEM file on the runner and name it in `ca-file`.

## Inputs

| Name | Default | Description |
|------|---------|-------------|
| `org-slug` | required | Trustless organisation that owns the cache. |
| `nix` | `brix` | Which `nix` to use: `brix`, shipped with the action, or `system`, the one an earlier step installed — see "Which Nix" below. |
| `command` | `nix flake check` | Shell command to run after cache setup, with builds directed at Trustless. It may be several commands or lines. |
| `working-directory` | `.` | Working directory for `command`. |
| `versioned-packages` | | Space-separated packages to publish as version pointers after a successful build. |
| `versioned-nixos-configurations` | | Space-separated `nixosConfigurations` to publish as version pointers. |
| `versioned-flake` | `.` | Flake the versioned outputs are evaluated from. |
| `api-endpoint` | `https://www.trustless.build/api` | Trustless API for the OIDC exchange. |
| `audience` | `trustless.build` | OIDC audience claim. The server rejects any other than its own, and one that is not `trustless.build` is not requested while `api-endpoint` is the default. |
| `ca-file` | | PEM file with CA certificates to trust for `api-endpoint`, besides the public ones. |
| `validity-secs` | | How long the job's SSH key stays valid: 4 hours unless set, 24 at most. Set it for longer jobs. |
| `ssh-host` | | Ignored: the server names the build host. |
| `aws-config-path` | `/root/.aws/config` | Where the `[profile trustless-…]` block is written. Read by the nix daemon (root) to mint substituter creds. |
| `nix-conf-path` | `/etc/nix/nix.conf` | Where substituter + trusted-public-keys lines are appended (system-wide). |
| `github-token` | `${{ github.token }}` | Token used to download the release asset. Only override when this action's repo is private and consumed from a different repo — see "Private action repo" below. |
| `github-api-url` | `https://api.github.com` | API of the GitHub that hosts the action's repo — see "GitHub Enterprise Server" below. |
| `fetch-cache` | `false` | Persist Nix's flake download caches across jobs via `actions/cache`. Only with `nix: system`, and only if you trust every job that can write them — see "Flake fetch caching" below. |
| `cache-flake-inputs` | `false` | Copy the flake's locked inputs to the Trustless cache after a successful build — see "Flake inputs in the Trustless cache" below. |

## Which Nix

By default the action installs [brix](https://github.com/j-baker/brix), a
Nix-compatible evaluator, as `nix` for the rest of the job. It evaluates in
memory on the runner and builds on Trustless, so the job needs no Nix
installer, store or daemon.

Commands brix doesn't implement itself (`nix log`, `nix store …`,
`nix profile …`, …) are handed to the Nix installed by an earlier step. With
none installed they fail, saying so. `nix run`, `nix develop` and `nix shell`
execute things out of a local store, so they need an installed Nix too, and
have to be called without `trustless run`, which points nix at the remote
store.

To use your own Nix instead, install it first and set `nix: system`:

```yaml
- uses: DeterminateSystems/nix-installer-action@main
- uses: trustless-build/build-action@v1
  with:
    org-slug: your-org
    nix: system
```

## Flake fetch caching

This section applies to `nix: system` only. brix keeps the trees it fetches
unpacked and trusts them once written, so its caches are not shared between
jobs: each job downloads its flake inputs afresh.

With `nix: system` and `fetch-cache: true` the action restores and saves Nix's flake *download* caches
(`~/.cache/nix/tarball-cache*`, `gitv*`, `fetcher-cache*` — all globs, since
Nix version-suffixes these names: `tarball-cache-v2`, `gitv3`, …) with
`actions/cache`, keyed on `flake.lock`, so jobs stop re-fetching unchanged
flake inputs from source. GitHub owns the storage and the cleanup: caches
unused for 7 days are evicted, and the per-repo quota (10 GB) is reclaimed
LRU. The save only happens when the exact key missed, i.e. when
`flake.lock` changed.

It is off by default, because **nothing checks what is restored**. Nix believes
these caches, also about whether a tree has the hash in `flake.lock`. So any job
that can write the Actions cache of your default branch can run code in this job
and decide what it builds, signs and publishes, even if that job has no
`id-token: write` of its own: a compromised dependency of a lint job is enough.
GitHub gives pull requests from forks a cache of their own.

Turn it on only if you trust all those jobs alike. `cache-flake-inputs`, below,
saves the same downloads without this: writing to the Trustless cache needs
access to it.

## Flake inputs in the Trustless cache

A build uploads only the sources its derivations refer to, so most flake inputs
never reach your cache. With `cache-flake-inputs: true` the action runs
`nix flake prefetch-inputs` against the cache after a successful build. It
copies everything in the `flake.lock` of the flake in `working-directory`, but
not that flake's own source:

```yaml
- uses: trustless-build/build-action@v1
  with:
    org-slug: your-org
    cache-flake-inputs: true
```

Nix looks for a locked input in its substituters before it fetches it, so later
jobs, and everyone else who has the cache as a substituter, get it from there.
That helps most with private inputs, slow or rate-limited hosts, and upstreams
that disappear. An input that isn't locked, as in `nix run github:foo/bar` or
during `nix flake update`, is still fetched from its source.

- **Everyone who can read the cache can read these sources**, private inputs
  included, without access to the repositories they come from.
- Inputs the build didn't use are copied too. What the cache already has is
  neither fetched nor uploaded again.
- If the copy fails, the job fails.
- With `nix: system` it needs Nix 2.31 or later.

## Private action repo

If you're consuming this action from a different repo than the one hosting it
— even within the same organization — the default `GITHUB_TOKEN` can't read
the action repo's releases, because it's scoped to the caller's repo only.
The symptom is `release not found` on the download step.

Fix: create a PAT (or fine-grained token, or GitHub App install token) with
`Contents:read` on the action's repo, add it as a secret to the consumer
repo, and pass it in:

```yaml
- uses: owner/build-action@v1
  with:
    github-token: ${{ secrets.TRUSTLESS_BUILD_PAT }}
```

You don't need this if the action's repo is public. The action has to be called
as `owner/repo@ref`: called by a local path (`uses: ./path/to/action`) it cannot
tell which release is its own, and stops.

## GitHub Enterprise Server

If your server gets the action from github.com through GitHub Connect, it works
as is: the release is downloaded from github.com, without a token, because the
job's own means nothing there. github.com limits such requests per address. If
your runners run into that, pass a github.com token as `github-token`.

If you copied the action's repo to your server, copy the release too, with its
files, and point the action at your server:

```yaml
- uses: owner/build-action@v1
  with:
    org-slug: your-org
    github-api-url: ${{ github.api_url }}
```

## Pinning

Every published copy of the action records which release it belongs to and the
SHA-256 of that release's files, and checks what it downloads against them. So
pinning the action to a commit pins the binaries as well:

```yaml
- uses: trustless-build/build-action@<commit> # v1.2.3
```

## Prerequisites

- **A Linux runner**, x86_64 or aarch64.
- **Nix**, only with `nix: system` or for the commands listed under "Which
  Nix": install it in an earlier step, with
  `DeterminateSystems/nix-installer-action` or `cachix/install-nix-action`.
- **`id-token: write`** permission on the job, so GitHub will issue the OIDC
  token used for the exchange.

## How it works

1. Downloads the `trustless` CLI, and brix unless `nix: system`, from the
   release this copy of the action belongs to. `@v1` tracks the latest release
   and `@v1.2` the latest patch of that minor line.
2. Runs `trustless setup`, which:
   - Exchanges the GitHub OIDC token for an ephemeral SSH key tied to this
     job (4 hours unless `validity-secs` says otherwise) and writes it to
     `/root/.ssh/trustless_ed25519`.
   - Adds the server-pinned build-host key to `/root/.ssh/known_hosts`.
   - Writes a `Host` block for the build host to `/root/.ssh/config`. It
     names that key, and has keepalives (`ServerAliveInterval 15`,
     `ServerAliveCountMax 3`), so every SSH
     connection to the build host detects a dead server and fails within
     ~45s instead of hanging the job until the workflow timeout.
   - Writes an AWS `[profile trustless-<cache>]` block with a
     `credential_process = ssh <build-host> creds <cache>` line.
   - Appends `extra-substituters` and `extra-trusted-public-keys` entries
     for your cache to the Nix config.
   - Exercises the `credential_process` once, so a broken credential chain
     fails setup with the real ssh error instead of surfacing later as an
     S3 403.
3. Copies the SSH key, host-key line, and `Host` block to the runner
   user's `~/.ssh` (the build and version-push steps run unprivileged), and
   the AWS profile to its `~/.aws/config`, for `brix`, which reads the cache
   as that user rather than through the nix daemon.
4. Restarts `nix-daemon`, if the runner has one, so the new config is picked
   up.
5. Runs your `command` in bash via `trustless run`, which injects
   `store = ssh-ng://<build-host>` through NIX_CONFIG and, for each
   `nix <subcommand>` in it, `--eval-store auto` into the
   argv (`eval-store` is not a Nix setting, so it cannot ride in NIX_CONFIG):
   evaluation happens on the runner, builds are realised remotely. (When
   `nix` is brix the flag is left out: brix always evaluates on the runner,
   and without it reads import-from-derivation outputs from the cache.) A script
   that `command` calls still works — its nix calls evaluate against the remote
   store.
   `nix flake check` is passed through as is: brix, and a nix with upstream
   PR 16125, build checks the remote store hasn't seen; a nix without that
   fix silently skips them.

All config writes are idempotent (BEGIN/END markers) — re-running the action
replaces its blocks in place without duplicating or clobbering unrelated
config. The files belong to the runner's user, though, so on a persistent
runner two jobs of different repos must not run as the same user at once: the
second would replace the first one's key.

## Troubleshooting

- **"this repo has no cache assigned"** — your repo isn't mapped to a cache
  yet. Configure a cache access rule in your Trustless org. Access rules are
  scoped per SCM connection, so the rule must be created under the connection
  matching your CI provider (e.g. your GitHub connection for GitHub Actions).
- **"the assigned cache has no signing key yet"** — the server creates one
  during setup if the cache's CloudFormation stack allows it, so the stack
  predates that. Update it to the latest template.
- **"Audience mismatch"** — `audience` is not that of the deployment at
  `api-endpoint`.
- **SSH authentication fails late in a long job** — the job's key has expired.
  Set `validity-secs`.
- **`nix build` doesn't use the substituter** — check `nix show-config` for
  `extra-substituters` + `trusted-public-keys` lines. If they're missing,
  the `trusted-users` setting might be too restrictive; Nix silently drops
  substituters from untrusted users.
