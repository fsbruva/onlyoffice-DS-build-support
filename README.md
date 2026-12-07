# onlyoffice-DS-build-support

Build-support artifacts and automation for packaging
[ONLYOFFICE DocumentServer](https://github.com/ONLYOFFICE/DocumentServer) as a
FreeBSD port in a network-isolated
[Poudriere](https://github.com/freebsd/poudriere) environment.

## Overview

ONLYOFFICE DocumentServer's build process depends on external resources that are
not reliably available—or deliberately unavailable—inside an isolated Poudriere
jail. This repository produces and versions the supporting artifacts ahead of the
port build, allowing the build to remain offline, reproducible, and auditable,
while keeping independently maintained upstream components aligned with the port's
needs.

Two artifacts are produced and published independently as distfiles attached to
the same build-support release:

- **[npm dependency cache](#npm-dependency-cache)** — lockfiles, a minimal npm
  cache containing the dependency tarballs, lifecycle-script approvals, and a
  composite Node source patch (the `@yao-pkg/pkg-fetch` Node patch plus the
  FreeBSD `www/node<major>` patches) used when the port compiles Node itself.
- **[SDKJS Marketplace plugin assets](#sdkjs-marketplace-plugin-assets)** — a
  limited archive of the Marketplace plugin bridge and SDKJS compatibility assets,
  sourced separately from the DocumentServer release because they are maintained
  independently upstream.

Both artifacts share a build-support release identifier, but each has its own
source selection, contents, and build process. The sections below describe each
artifact and how the FreeBSD port consumes it.

---

## npm dependency cache

This artifact supports the DocumentServer npm dependency installation during the
offline Poudriere build. For the separately versioned SDKJS Marketplace assets,
see [SDKJS Marketplace plugin assets](#sdkjs-marketplace-plugin-assets).

## Background

OnlyOffice DocumentServer's build system calls `npm install` across multiple
sub-projects. Poudriere jails are intentionally network-isolated, so all required
packages must be available before the build starts. A naive approach of
pre-downloading everything tends to include large amounts of registry metadata
(packuments) that bloat the cache and can still trigger network probes at install
time.

This repository solves that with a **minimal-packument** strategy, built on npm
12's `package-lock.json` (lockfile-version 3):

1. **Phase 1** — installs each sub-project into a temporary cache and generates a
   `package-lock.json` for it. A lockfile pins the full dependency tree to exact
   versions, eliminating all resolution queries at install time.
2. **Phase 2** — discards the temporary cache and rebuilds it from scratch using
   the generated lockfiles, plus three flags that suppress every remaining
   network probe: `--legacy-peer-deps`, `--no-audit`, `--no-fund`. What lands in
   the final cache is almost entirely tarballs, with minimal packuments.

npm 12 dropped support for `npm-shrinkwrap.json` for these trees — it is
silently ignored rather than honored — so this is a hard requirement, not a
preference. Any `npm-shrinkwrap.json`/`package-lock.json` shipped upstream is
removed before Phase 1 runs, so every lockfile in this repo is always generated
fresh by this workflow rather than trusted from the source tag.

npm 12 also introduced `allowScripts`, a per-project allow-list (stored in
`package.json`) of which dependencies are permitted to run install/postinstall
lifecycle scripts. This workflow treats that allow-list as something to audit
and commit deliberately, not something to leave implicit — see
[Lifecycle script policy](#lifecycle-script-policy) below.

The result is an offline cache that satisfies every `npm install` in the
DocumentServer build with `--offline`, on FreeBSD, for both `amd64` and
`aarch64`.

---

## Repository contents

| Path | Description |
|------|-------------|
| `package-locks/<source-relative-dir>/package-lock.json` | One per ordinary sub-project (11 total), always present |
| `package-locks/<source-relative-dir>/package.json` | Only present where this workflow patched, created, or approved lifecycle scripts for that directory — its presence is itself the signal that upstream's file should be overwritten |
| `yao-pkg-package-amd64.json` / `yao-pkg-package-aarch64.json` | `package.json` for the `@yao-pkg/pkg` install, per architecture |
| `yao-pkg-npm-package-lock-amd64.json` / `yao-pkg-npm-package-lock-aarch64.json` | `package-lock.json` for the `@yao-pkg/pkg` install, per architecture |
| `npm-allow-scripts.txt` | The lifecycle-script approval table: which directories may run install scripts for which packages, and why |
| `extra-patch-node.v<version>.patch` | Composite Node source patch, applied with `patch -p1` at the root of the extracted Node source tarball: the selected pkg-fetch Node patch (exact, or the closest one that applies cleanly) followed by every FreeBSD ports-tree `www/node<major>/files/patch-*`. Only the current Node version's file is kept in the repository |
| `.github/workflows/build-npm-cache.yml` | The workflow that produces all of the above |

`yao-pkg` is deliberately **not** nested inside `package-locks/`: it has two
independent, architecture-specific dependency trees rather than a
source-relative directory, so it's kept as four flat, arch-suffixed files at
the repository root. This lets a consumer (e.g. a port Makefile) treat
`package-locks/` with one generic recursive copy that never needs to know
`yao-pkg` exists, while `yao-pkg` gets its own small, explicit,
architecture-selected step.

The release tarball (attached to each GitHub Release) additionally contains:

| Path | Description |
|------|-------------|
| `_cacache/` | The npm cache directory (`content-v2` tarballs + `index-v5` metadata) |
| `build-info.txt` | Exact versions of Node, npm, `@yao-pkg/pkg`, `@yao-pkg/pkg-fetch`, plus which pkg-fetch Node patch was selected, how it was classified (`exact`, `nearest-lower`, `nearest-higher`), the pkg-fetch commit it came from, the composite patch name, the Node source tarball SHA256, and how many hunks needed fuzz |

---

## Covered sub-projects

The cache covers thirteen install targets across the DocumentServer source tree.
All installs use `--os freebsd` and `--cpu x64` (or `arm64` for the yao-pkg
aarch64 variant) so that platform-specific optional dependencies resolve
correctly even when building on a Linux runner.

**Production mode** (`NODE_ENV=production`):

| # | Directory | Notes |
|---|-----------|-------|
| 1 | `sdkjs/build` | |
| 2 | `web-apps/vendor/framework7-react` | `--include=dev` |
| 3 | `server/Metrics` | Patched `package.json` (adds `patch-package`); approved: `modern-syslog` |
| 4 | `server/FileConverter` | |
| 5 | `server/Common` | Approved: `win-ca` |
| 6 | `server` | Patched `package.json` |
| 7 | `server/DocService` | Patched `package.json` (multer bump, `patch-package` added, native build assets re-scoped); approved: `oracledb`, `sharp` |
| 8 | `document-server-integration/.../nodejs` | `--omit=dev` |

**Full mode** (no `NODE_ENV`):

| # | Directory | Notes |
|---|-----------|-------|
| 9 | `sdkjs` | Generated `package.json` (grunt + grunt-cli) — upstream ships none |
| 10 | `web-apps/build` | Patched `package.json` (grunt bump, `optipng-bin` + `patch-package` added, `postinstall: patch-package`); approved: `gifsicle`, `jpegtran-bin`, `optipng-bin` |
| 11 | `document-server-package/.../home/npm` | |
| 12a | `@yao-pkg/pkg` (amd64) | `--cpu x64`; seed `package.json`, no upstream equivalent; approved: `esbuild` |
| 12b | `@yao-pkg/pkg` (aarch64) | `--cpu arm64`; seed `package.json`, no upstream equivalent; approved: `esbuild` |

---

## Lifecycle script policy

npm 12's `approve-scripts` command flags any dependency in the tree that ships
an install/preinstall/postinstall lifecycle script. This workflow audits **all
13** target directories against that policy — not only the ones known in
advance to need it — so a package that newly gains an install script (via an
upstream dependency bump) fails the build loudly instead of silently shipping
an unreviewed script.

The audit runs in three passes:

1. **Before approval** — reports every directory's pending scripts, for
   visibility in the build log.
2. **Apply approvals** — runs `npm approve-scripts <packages>` for each
   directory listed in the approval table below.
3. **After approval** — re-audits all 13 directories. If anything is still
   pending, the build fails.

Current approval table (also written to `npm-allow-scripts.txt` in every
build, and included in the release tarball for auditability):

| Directory | Approved packages |
|-----------|--------------------|
| `server/Common` | `win-ca` |
| `server/DocService` | `oracledb`, `sharp` |
| `server/Metrics` | `modern-syslog` |
| `web-apps/build` | `gifsicle`, `jpegtran-bin`, `optipng-bin` |
| `@yao-pkg/pkg` (amd64 / aarch64) | `esbuild` |

To approve a newly-surfaced script, add a line to the `APPROVE_MAP` heredoc in
the *"Audit and approve npm lifecycle scripts"* step of the workflow.

Every `npm install` this workflow runs — Phase 1, Phase 2, the smoke test,
and the published-pkg-fetch probe install — passes `--ignore-scripts`, so
no install script from any dependency ever executes on the GitHub-hosted
runner. That flag has nothing to do with the runner not being trusted with
*this particular* code; it's there because the runner's only job is producing
lockfiles and a tarball cache — running arbitrary third-party install scripts
during that process serves no purpose and is pure exposure. The `allowScripts`
approvals recorded here are consumed later, inside the actual FreeBSD jail
build, where those scripts are expected to run and their output (e.g.
`esbuild`'s or `sharp`'s prebuilt native binaries) is actually needed.

---

## Version dependency chain

Two independent version chains meet in this workflow, and the FreeBSD ports
tree — not `@yao-pkg/pkg-fetch` — is the authority on which exact Node version
the cache must target:

```
FreeBSD ports tree (www/node<major>/Makefile.version, NODEJS_PORTVERSION)
    └─▶ FREEBSD_NODE_VER   (the exact Node version this cache MUST support)

@yao-pkg/pkg version  (you supply this)
    └─▶ @yao-pkg/pkg-fetch version  (resolved from pkg's package.json)
            └─▶ PUBLISHED_NODE_VER  (resolved from pkg-fetch's patch filenames)
```

The released `@yao-pkg/pkg-fetch` and the FreeBSD Node port move independently,
so `PUBLISHED_NODE_VER` is frequently behind, and sometimes *ahead* of,
`FREEBSD_NODE_VER`. For example, a pkg-fetch release may carry patches for Node
26.8.1 while the port is at 26.10.0 and pkg-fetch `HEAD` has already moved on to
26.12.0. Simply using `HEAD` in that situation would give a patch for the wrong
Node version, so the workflow does not assume any particular relationship
between the two.

### How the pkg-fetch patch is selected

The port compiles Node directly from the official source tarball rather than
letting `@yao-pkg/pkg-fetch` build it, and the resulting binary is then used by
`@yao-pkg/pkg` as its base. pkg-fetch is therefore used only as the **source of
the Node patch** that adds pkg's virtual file system support. Nothing inside
pkg-fetch is modified: there is no `patches.json` edit and no `patch-package`
step.

pkg-fetch renames `node.vX.Y.Z.cpp.patch` on every Node bump, so older patches
disappear from `HEAD` but remain in git history. The workflow uses both sources
and lets **trial application against the real Node source** decide which patch
to use, rather than trusting version numbers alone.

**1. Preflight — FreeBSD patches alone.**
The `files/patch-*` files from `www/node<major>` in the ports tree are
applied in order to a pristine copy of the Node source for `FREEBSD_NODE_VER`,
independent of any pkg-fetch patch. Each is dry-run first and then really
applied, so a patch that touches a file already changed by an earlier one sees
that change, as it does in the ports framework. Each is reported as `OK`,
`OK (fuzz)`, or `FAIL`. Because
these patches are the same regardless of which pkg-fetch patch is chosen, a
failure here is reported directly instead of being mistaken for a pkg-fetch
problem.

**2. Gather candidates.**
For the Node major in use, candidates come from:

- **pkg-fetch git history** — every `node.v<major>.*.cpp.patch` ever added is
  recovered at the *last revision in which it existed* (the commit before it
  was renamed or deleted, or `HEAD` if it is still present).
- **The published release** — its own patch is always used for its own version.

**3. Order candidates.**

1. the **exact** `FREEBSD_NODE_VER` patch, if one exists;
2. then the **nearest lower** versions, descending;
3. then the **nearest higher** versions, ascending.

The reasoning is that the ports tree rarely modifies its patches when Node
increments a patch version, and the upstream Node source those patches target
changes slowly between nearby releases, so the closest version below the target
is the most likely to still apply.

**4. Trial-apply each candidate.**
For each candidate, the pkg-fetch Node patch is combined with the FreeBSD patches
(exactly as they will ship) and **really applied** to a freshly extracted copy of
the Node source tarball for `FREEBSD_NODE_VER`, using the same flags as the port:
`patch -N -p1` at default fuzz. **The first candidate that applies cleanly wins.**
If none apply, the build fails and prints the relevant failure output for every
candidate.

Trial application deliberately uses `patch`'s **default fuzz**, not
`--fuzz=0`. The FreeBSD ports framework applies port patches with default fuzz,
and port patches are routinely a few lines out of position against newer
sources; a stricter check here would reject patches that the actual port
build accepts. Line-offset notices (`succeeded at N (offset M lines)`) are
normal and expected. Because default fuzz can also accept a hunk whose context
only loosely matches, the workflow counts hunks that needed fuzz, emits a
`::warning::` annotation if there are any, and records the count (`FUZZ_HUNKS`).

The Node source tarball itself is downloaded from nodejs.org and verified
against that release's `SHASUMS256.txt` before any patch is tried.

**5. Classify the selection.**

| Kind | Meaning |
|------|---------|
| `exact` | A pkg-fetch patch for exactly `FREEBSD_NODE_VER` was found |
| `nearest-lower` | The patch written for a lower Node version applied cleanly |
| `nearest-higher` | The patch written for a higher Node version applied cleanly |

Any result other than `exact` emits a GitHub Actions `::warning::` annotation.
The selected patch keeps its original content regardless of which Node version
it was written for.

**6. Produce the single composite patch.**
The selected pkg-fetch patch is written out verbatim, followed by the FreeBSD
ports patches. Each FreeBSD patch's `---`/`+++` file headers are prefixed with
`node/` (and `/dev/null` is left alone), which is the same path convention the
pkg-fetch patch already uses (`--- node/deps/v8/include/v8-initialization.h`).
Only real file headers are rewritten; hunk bodies are tracked by their `@@`
line counts, so a removed line that merely begins with `-- ` is never mistaken
for a header. The result is **one** file:

```
extra-patch-node.v<FREEBSD_NODE_VER>.patch
```

Every path in it resolves with **`-p1`** from the root of the extracted Node
source tarball (`node-v<FREEBSD_NODE_VER>/`). It will *not* apply at `-p0`.

The FreeBSD port therefore needs only one patch file. A separate step re-applies
the exact file that will be committed and released to a fresh extraction of the
Node tarball, with the port's own command line, and fails on any reject or if
the patch changes no files.

> **A clean apply is not proof of correctness.** `patch` only confirms that the
> hunks fit; it cannot tell whether a `nearest-lower` or `nearest-higher` patch
> is still semantically right for the target Node version, and fuzzed hunks are
> the least certain of all. When a build reports anything other than `exact`, or
> any fuzzed hunks, smoke-test the resulting `pkg` binary in the jail at least
> once before relying on it.

### What is recorded

For every build, `build-info.txt` (in the tarball) and the GitHub Release notes
include:

| Field | Meaning |
|-------|---------|
| `FREEBSD_NODE_VER` | The exact Node version the cache targets |
| `PUBLISHED_NODE_VER` | The Node version patched by the released pkg-fetch |
| `PKG_FETCH_BASELINE` | `published` if the published patch version equals the target, otherwise `pkg-fetch-history` |
| `PKG_FETCH_LEAPFROG` | `yes` if the published pkg-fetch did not match the target version, otherwise `no` |
| `PKG_FETCH_HEAD_SHA` | `HEAD` of the pkg-fetch history clone used for the search (empty if the clone failed and only the published patch was used) |
| `PKG_FETCH_PATCH_VER` | The Node version the selected pkg-fetch patch was originally written for |
| `PKG_FETCH_PATCH_KIND` | `exact`, `nearest-lower`, or `nearest-higher` |
| `PKG_FETCH_PATCH_COMMIT` | The pkg-fetch commit the selected patch came from, or `published (pkg-fetch <version>)` |
| `EXTRA_PATCH_NAME` | The composite patch file, `extra-patch-node.v<FREEBSD_NODE_VER>.patch` |
| `NODE_TARBALL_SHA256` | SHA256 of `node-v<FREEBSD_NODE_VER>.tar.gz`, as verified against nodejs.org's `SHASUMS256.txt` |
| `FUZZ_HUNKS` | Number of hunks in the composite patch that applied only with fuzz |

Any cache can therefore be traced back to exactly which pkg-fetch source
produced its patch, and whether that was a fallback.

`npm_version` is supplied separately and must exactly match `www/npm-node<major>`
in the ports tree — the workflow verifies both `node --version` and
`npm --version` against their expected values before Phase 1 begins.

---

## Triggering the workflow

Go to **Actions → Build FreeBSD ONLYOFFICE cache → Run workflow** and
fill in the inputs:

| Input | Description | Default |
|-------|-------------|---------|
| `ds_version` | OnlyOffice DocumentServer `DISTVERSION` | `10.0.0` |
| `ds_build` | DS build number | `169` |
| `node_major` | Node.js major version — exact minor/patch resolved from the FreeBSD ports tree | `26` |
| `npm_version` | npm version used in the Poudriere jail — must exactly match `www/npm-node<major>` in the ports tree | `12.2.3` |
| `yao_pkg_ver` | `@yao-pkg/pkg` version — `@yao-pkg/pkg-fetch` and its published Node patch are resolved from this | `6.26.2` |
| `publish_release` | Create a tag + GitHub Release + push the metadata commit. Uncheck for a metadata-only dry run — the tarball is still produced and attached as a workflow artifact instead | `true` (checked) |

The workflow also runs automatically on `push: tags: v*`, in which case
`DS_TAG` is taken directly from the pushed tag and every other input falls
back to its default.

The workflow fails fast, with a clear error, if:
- the requested `node_major` has no `NODEJS_PORTVERSION` in the FreeBSD ports
  tree,
- the FreeBSD port patches do not apply to the target Node source even with
  default fuzz (reported independently of pkg-fetch),
- no pkg-fetch patch candidate — exact, lower, or higher — applies cleanly
  together with the FreeBSD patches (really applied, not just dry-run),
- the installed Node/npm don't exactly match what was requested,
- the downloaded Node source tarball does not match nodejs.org's `SHASUMS256.txt`,
- the final composite patch fails to apply to a fresh extraction of the Node
  source (or applies but changes nothing, or leaves `.rej` files), or
- any lifecycle script goes unapproved after the audit.

When a non-exact pkg-fetch patch is used, or any hunk of the composite patch
needs fuzz, the build succeeds but emits a warning annotation; this is
intentional, since both are real behavior changes that should be reviewed.

### What the workflow does, step by step

1. **Bootstrap Node** — installs `node_major.x` (any patch) to get `npm` available.
2. **Checkout** this cache repository.
3. **Clone the FreeBSD ports tree** and read `NODEJS_PORTVERSION` from
   `www/node<major>/Makefile.version` — this becomes `FREEBSD_NODE_VER`, the
   authoritative target.
4. **Resolve the published pkg-fetch version** — installs `@yao-pkg/pkg` into a
   temp probe directory and reads which Node version its bundled `pkg-fetch`
   actually has a patch for (`PUBLISHED_NODE_VER`), and stages that published
   patch. It provides one of the candidates; it is not assumed to equal
   `FREEBSD_NODE_VER`.
5. **Install the exact target Node** (`FREEBSD_NODE_VER`), replacing the
   bootstrap version.
6. **Install jail-matched npm** and verify both `node --version` and
   `npm --version` exactly.
7. **Clone sources** — shallow-clones all five ONLYOFFICE repositories at the
   DS release tag.
8. **Create patches** — writes the inline `patch -p0` diffs applied to
   `server`, `server/DocService`, `server/Metrics`, and `web-apps/build`.
9. **Generate the composite Node source patch** — copies the FreeBSD port
   patches, downloads and checksum-verifies the Node source for
   `FREEBSD_NODE_VER`, preflights the FreeBSD patches (applied in order),
   gathers pkg-fetch candidates from the published release and git history,
   really applies them (exact → nearest lower → nearest higher) together with
   the FreeBSD patches, and writes the first that applies cleanly, with the
   FreeBSD patches appended, as `extra-patch-node.v<FREEBSD_NODE_VER>.patch`.
10. **Verify the patch** — applies the final file to a fresh Node source
    extraction with the port's own command line (`patch -N -s -p1`), as a
    second gate.
11. **Remove upstream lockfiles** — clears any `package-lock.json` or
    `npm-shrinkwrap.json` shipped upstream in every target directory, so Phase
    1 always generates fresh.
12. **Phase 1** — runs all 13 installs (`--ignore-scripts`,
    `--lockfile-version 3`) into a temporary cache, generating a
    `package-lock.json` for each.
13. **Audit and approve lifecycle scripts** — the three-pass process described
    above; writes `npm-allow-scripts.txt`.
14. **Capture package-lock files and package metadata** — builds the
    `package-locks/` tree (lockfile always, `package.json` only for
    patched/created/approved directories) plus the four flat yao-pkg root
    files.
15. **Phase 2** — discards the temporary cache, rebuilds using the captured
    lockfiles with `--legacy-peer-deps --no-audit --no-fund --ignore-scripts`
    to produce a tarballs-only cache.
16. **Smoke test** — verifies all 13 directories install successfully from the
    cache with `--offline`.
17. **Report statistics** — file counts, cache size, tarball/packument split,
    lockfile/package.json counts, resolved versions, pkg-fetch selection.
18. **Clean obsolete/stale artifacts** — removes old shrinkwrap-era files, every
    `extra-patch-*.patch` other than the current composite patch (this includes
    all files with the retired `extra-patch-pkg-fetch_patches_node.v*.patch`
    naming, whatever their version, and `extra-patch-node.v*.patch` for any
    other Node version), and root-level `*-package.json` files left over from
    earlier revisions of this workflow, from both the working tree and the git
    index.
19. **Create the release tarball**, with a reproducible, sorted, stable-mtime
    layout for consistent `distinfo` hashes.
20. **Commit metadata** — `package-locks/`, `npm-allow-scripts.txt`, the
    current `extra-patch-node.v*.patch`, and the four yao-pkg root files;
    `git add -u` picks up anything the cleanup step deleted.
21. **Push, tag, and create the GitHub Release** — only when `publish_release`
    is checked (or on a tag push). Otherwise the tarball is uploaded as a
    workflow artifact instead, so dry runs still produce something to inspect.

### Release tarball layout

```
.npm/
├── _cacache/                                   # npm cache (content-v2 + index-v5)
├── package-locks/                              # 11 sub-projects, mirroring source-relative paths
│   ├── sdkjs/
│   │   ├── build/package-lock.json
│   │   └── package-lock.json + package.json    # created from scratch
│   ├── server/
│   │   ├── package-lock.json + package.json    # patched
│   │   ├── Common/package-lock.json + package.json      # approved (win-ca)
│   │   ├── DocService/package-lock.json + package.json  # patched + approved
│   │   ├── FileConverter/package-lock.json
│   │   └── Metrics/package-lock.json + package.json     # patched + approved
│   ├── web-apps/
│   │   ├── build/package-lock.json + package.json       # patched + approved
│   │   └── vendor/framework7-react/package-lock.json
│   ├── document-server-integration/.../nodejs/package-lock.json
│   └── document-server-package/.../npm/package-lock.json
├── yao-pkg-package-amd64.json
├── yao-pkg-package-aarch64.json
├── yao-pkg-npm-package-lock-amd64.json
├── yao-pkg-npm-package-lock-aarch64.json
├── npm-allow-scripts.txt
├── extra-patch-node.v*.patch                  # composite Node source patch (apply with -p1)
└── build-info.txt
```

`package.json` is present only where noted above — its presence in a given
directory is the signal that upstream's file should be overwritten; its
absence means leave upstream's file alone.

The tarball is created with `--sort=name`, `--mtime='UTC 2020-01-01'`,
`--owner=0`, and `--group=0` for reproducible `distinfo` SHA256 hashes, which
are also printed in the build log and included in the GitHub Release notes.

---

## SDKJS Marketplace plugin assets

This artifact supplies Marketplace and SDKJS compatibility files that are not
included in the DocumentServer release source and are maintained independently of
its release tags. For the offline npm dependency cache, see
[npm dependency cache](#npm-dependency-cache).

The FreeBSD port also needs a small, separately versioned source archive from
[ONLYOFFICE/onlyoffice.github.io](https://github.com/ONLYOFFICE/onlyoffice.github.io).
This repository supplies the Marketplace plugin bridge and the legacy SDKJS
plugin support files used by DocumentServer. It is **not** part of the
DocumentServer source-tag/submodule set, and its release tags do not track
DocumentServer releases.

### Why these files are included

The Marketplace integration consists of two distinct pieces:

- `store/plugin/` is the Marketplace plugin package installed by DocumentServer
  under `sdkjs-plugins/marketplace/`. It contains the outer plugin bridge,
  including `scripts/code.js`.
- `sdkjs-plugins/v1/` contains compatibility/support assets used by the
  DocumentServer build. The port needs only `plugins.js`, `plugins-ui.js`, and
  `plugins.css` from this directory.

The current Marketplace bridge also addresses an initialization-order problem:
the Marketplace store can request the installed-plugin list before the outer
plugin bridge has finished initializing `window.Asc.plugin.executeMethod`.
Using the updated upstream bridge ensures that the Marketplace iframe is not
loaded until the plugin initialization path is ready (and the connectivity
check has completed), avoiding the race observed with the older bundled code.

### Deliberately limited source checkout

The workflow checks out the default-branch `HEAD` of
`ONLYOFFICE/onlyoffice.github.io` and uses sparse checkout to obtain only:

```text
store/plugin/
sdkjs-plugins/v1/plugins.js
sdkjs-plugins/v1/plugins-ui.js
sdkjs-plugins/v1/plugins.css
```

It does **not** download or package the complete repository. The full upstream
repository archive is approximately 290 MB, while the files needed by this port
are approximately 350 KB. Fetching and retaining the entire archive would add
hundreds of megabytes of irrelevant source to a build-support release and
unnecessarily increase download time, storage, and distfile handling. Sparse
checkout keeps the source acquisition and resulting distfile limited to the
assets the port actually consumes.

The workflow does not use an upstream Marketplace release tag as its source
selector. Marketplace changes are independent of DocumentServer release
numbers, and a Marketplace tag can lag behind fixes on the default branch.
Instead, each build captures the default-branch commit and records its full
40-character SHA in the archive metadata and GitHub Release notes. This gives
the port the current upstream files while retaining an auditable record of
exactly which source revision was used.

### Release naming and provenance

The Marketplace archive uses the **same build-support release identifier** as
the npm cache archive. For example, the port Makefile can set:

```makefile
_NPM_CACHE_TAG=         10.0.0.169-202611151200
_SDKJS_PLUGINS_TAG=     ${_NPM_CACHE_TAG}
```

`_SDKJS_PLUGINS_TAG` is therefore a build-support release identifier, **not**
the upstream Marketplace Git SHA. The SHA is provenance metadata, kept
separately so that the port Makefile does not need to be updated for every
Marketplace commit.

The resulting distfile is named:

```text
onlyoffice-DS-sdkjs-plugins-<build-support-release-id>.tar.gz
```

Its archive root and contents are:

```text
onlyoffice.github.io/
├── .build-info.txt
├── store/
│   └── plugin/
│       └── ...                         # complete Marketplace plugin package
└── sdkjs-plugins/
    └── v1/
        ├── plugins.js
        ├── plugins-ui.js
        └── plugins.css
```

`.build-info.txt` records the source repository, default branch, full upstream
commit SHA, commit date and subject, DocumentServer tag, build-support release
identifier, SDKJS archive tag, and build-support workflow commit. The GitHub
Release notes also identify the Marketplace source commit and summarize the
archive contents.

The npm cache and Marketplace assets are published as separate distfiles
attached to the same build-support release. A workflow run that does not publish
a release still makes the generated archives available as workflow artifacts.

### Using the Marketplace archive in the FreeBSD port

The port extracts the archive so that the source tree contains
`${WRKSRC}/onlyoffice.github.io/`. The existing port patches then use these
local files during the offline build:

- `build/tools/scripts/deploy/server.py` copies the three `sdkjs-plugins/v1`
  assets from the checked-out source instead of downloading them.
- `build/tools/scripts/base.py` copies the same three compatibility assets
  locally and disables the Marketplace git update, so the build does not try
  to contact GitHub from the Poudriere jail.
- The complete `store/plugin/` directory supplies the Marketplace plugin
  package installed into DocumentServer's `sdkjs-plugins/marketplace/`
  directory.

This keeps the Poudriere build network-independent while allowing the
Marketplace bridge to be refreshed independently of the DocumentServer
submodule tags. When updating the workflow, keep the sparse-checkout paths
aligned with the files consumed by the port patches; do not broaden the
archive to the complete `onlyoffice.github.io` repository unless the port
actually begins to require additional files.

---

## Using the cache in a Poudriere build

The port's Makefile installs this cache in two passes:

1. A **generic recursive copy** over `package-locks/`, matching `package-lock.json`
   and `package.json` and installing each at the same source-relative path
   under `${WRKSRC}`, overwriting upstream where a `package.json` is present.
2. A **small, explicit, `${MACHINE_ARCH}`-selected step** for `yao-pkg`, which
   copies `yao-pkg-package-${MACHINE_ARCH}.json` and
   `yao-pkg-npm-package-lock-${MACHINE_ARCH}.json` into place before running
   `npm install` there. FreeBSD's `${MACHINE_ARCH}` (`amd64` / `aarch64`) maps
   directly onto the workflow's file suffixes — no translation needed.

Unlike every `npm install` in this cache-build workflow, the jail's own
`npm install` for `yao-pkg` should **not** pass `--ignore-scripts`: this is the
one place the `allowScripts`-approved lifecycle scripts (`esbuild`, `sharp`,
`gifsicle`, etc.) are actually meant to run, since their output is needed by
the packaged software.

### Applying the Node patch

The port compiles Node itself, so the composite patch is applied to the
extracted Node source tree, not to anything inside `node_modules`:

```makefile
_NODE_WRKSRC=	${WRKDIR}/node-v${_PKGFETCH_NODE_VERSION}

post-patch:
	@cd ${_NODE_WRKSRC} && ${PATCH} -N -s -p1 -i \
		${WRKDIR}/.npm/extra-patch-node.v${_PKGFETCH_NODE_VERSION}.patch
```

Notes:

- **`-p1` is required.** Every path in the file starts with `node/`,
  which `-p1` strips; without it `patch` reports `No file to patch`.
- The file already contains the FreeBSD `www/node<major>/files/patch-*`
  patches. Do not apply those separately to the same tree.
- The patch was generated and verified against the official
  `node-v<version>.tar.gz`; the `.tar.xz` the ports tree fetches has the same
  contents. The tarball's SHA256 is in `build-info.txt`.
- The patch only covers source changes. Configuring and building Node (done in
  the port's pre-build phase) is the port's responsibility; the compiled binary
  is then handed to `@yao-pkg/pkg` via the `PKG_NODE_PATH` environment
  variable, so `@yao-pkg/pkg-fetch`'s own build code is never run or patched.

Specify the `_PKGFETCH_NODE_VERSION` and `_NPM_CACHE_TAG` variables in the
FreeBSD `www/onlyoffice-documentserver` Makefile, and ensure the version of
`www/npm-node<major>` in `LIB_DEPENDS` matches the `npm_version` this cache was
built with exactly — `npm --version` inside the jail must equal the `npm_version`
recorded in `build-info.txt`, or the captured `package.json` `allowScripts`
policy (an npm 12 feature) will not apply as expected.

---

## License

BSD 2-Clause. See [LICENSE](LICENSE).

The npm package tarballs cached by this tool remain under their own respective
licenses. This repository contains only the workflow automation and metadata
(lockfiles, approved-script table, and patches) needed to reproduce the cache —
not the cached packages themselves.
