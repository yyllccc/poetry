---
title: "Enterprise Publishing"
draft: false
type: docs
layout: "docs"

menu:
  docs:
    weight: 55
---

# Enterprise Publishing

This guide describes how to publish packages to a **private, enterprise-managed package
index** (such as JFrog Artifactory, Sonatype Nexus, devpi, GitLab Package Registry, or
Azure Artifacts) using Poetry 2.x. It focuses on the operational workflow — configuration,
version discipline, validation, and rollback — and builds on the fundamentals documented
elsewhere:

- For configuring package **sources**, **credentials**, **keyring**, and **certificates**,
  see [Repositories]({{< relref "repositories" >}}).
- For [PEP 440](https://peps.python.org/pep-0440/) versioning rules and packaging basics,
  see [Libraries]({{< relref "libraries" >}}).
- For where configuration files live, see [Configuration]({{< relref "configuration" >}}).

{{% note %}}
This guide assumes Poetry **2.0 or newer**. Project metadata examples use the
[PEP 621](https://peps.python.org/pep-0621/) `[project]` table, which is the recommended
form in Poetry 2.x. The legacy `[tool.poetry]` table is still supported; where it differs,
this is called out explicitly.
{{% /note %}}

## 1. Configuring the publish target

A common point of confusion is that Poetry uses **two different configuration scopes** for
private indexes, depending on whether you are *installing from* or *publishing to* them.

| Concern | Install (resolve dependencies *from* the index) | Publish (upload artifacts *to* the index) |
|---|---|---|
| Scope | Project-level | User-level (global) |
| File | `pyproject.toml` | `config.toml` (and `auth.toml` for credentials) |
| Key | `[[tool.poetry.source]]` | `repositories.<name>` |
| Configured via | `poetry source add ...` | `poetry config repositories.<name> ...` |
| Committed to VCS? | **Yes** — sources are part of the project | **No** — never commit credentials/targets |
| URL form | Simple API, e.g. `.../simple/` | Legacy Upload API, e.g. `.../legacy/` |

In short: **package sources live in `pyproject.toml`; publish targets live in
`config.toml`.** They are independent and frequently point at different URLs on the same
host.

### Project-level: the install source (`pyproject.toml`)

Declare where the project resolves its dependencies from. For an enterprise index that
*replaces* PyPI, use a `primary` source; to *augment* PyPI, use `supplemental`; to pin
specific packages, use `explicit`.

```bash
poetry source add --priority=primary corp https://pypi.corp.example/simple/
```

This writes a committed snippet to `pyproject.toml`:

```toml
[[tool.poetry.source]]
name = "corp"
url = "https://pypi.corp.example/simple/"
priority = "primary"
```

{{% warning %}}
Configuring at least one `primary` source **disables the implicit PyPI source**. If your
team must reach both your private index and PyPI, add PyPI back explicitly (omitting its
`url`). See [Package Sources]({{< relref "repositories#package-sources" >}}) for the full
priority model and dependency-confusion considerations.
{{% /warning %}}

### User-level: the publish target (`config.toml`)

Publish targets are **not** stored in `pyproject.toml`. Register the Upload API endpoint
globally with the [`config`]({{< relref "cli#config" >}}) command:

```bash
poetry config repositories.corp https://pypi.corp.example/legacy/
```

Then configure credentials (token or HTTP basic). It is recommended to use a **distinct
name** for the publish target if it needs different credentials than the install source:

```bash
poetry config repositories.corp-pub https://pypi.corp.example/legacy/
poetry config pypi-token.corp-pub <token>          # token-based
# or
poetry config http-basic.corp-pub <username> <password>
```

For CI, prefer environment variables so nothing is written to disk on shared runners:

```bash
export POETRY_REPOSITORIES_CORP_PUB_URL=https://pypi.corp.example/legacy/
export POETRY_PYPI_TOKEN_CORP_PUB=<token>
# or, for HTTP basic:
export POETRY_HTTP_BASIC_CORP_PUB_USERNAME=<username>
export POETRY_HTTP_BASIC_CORP_PUB_PASSWORD=<password>
```

See [Configuring Credentials]({{< relref "repositories#configuring-credentials" >}}) for
keyring behavior, custom CAs / mutual TLS, and
[Using environment variables]({{< relref "configuration#using-environment-variables" >}})
for the naming rules (repository name uppercased, `.` and `-` become `_`).

{{% note %}}
**Per-project overrides.** If a single machine publishes several projects to different
targets, you can keep machine-wide defaults in `config.toml` and override per project with
`poetry config ... --local`, which writes to a project-local `poetry.toml` (separate from
`pyproject.toml`). Local configuration takes precedence over global. Be careful not to
commit secrets in `poetry.toml`.
{{% /note %}}

## 2. Version numbering

Enterprise pipelines need a single, predictable source of truth for the version. Choose
**one** of the two strategies below — do not mix them.

### Strategy A — Explicit bumps with `poetry version`

The [`version`]({{< relref "cli#version" >}}) command reads and writes the project version
in `pyproject.toml`. In Poetry 2.x this is `[project].version`; if your project still uses
the legacy table, it writes `[tool.poetry].version` instead (it updates whichever is
present).

```bash
poetry version            # show current version
poetry version patch      # bump and write the new version back
poetry version --short    # print only the number (useful for scripts/CI)
poetry version minor --dry-run   # preview without modifying pyproject.toml
```

Valid bump rules and their effect on a starting version of `1.2.3`:

| Rule | Result |
|---|---|
| `patch` | `1.2.4` |
| `minor` | `1.3.0` |
| `major` | `2.0.0` |
| `prepatch` | `1.2.4a0` |
| `preminor` | `1.3.0a0` |
| `premajor` | `2.0.0a0` |
| `prerelease` | `1.2.4a0` (from a stable release) |

For iterating on pre-releases, `prerelease` advances the number within a phase, while
`--next-phase` advances the phase itself (alpha → beta → rc):

```bash
# 1.2.4a0 -> 1.2.4a1
poetry version prerelease
# 1.2.4a0 -> 1.2.4b0
poetry version prerelease --next-phase
```

{{% note %}}
Versions must be [PEP 440](https://peps.python.org/pep-0440/)-compliant. A value such as
`1.0.0-hotfix.1` is **not** valid; use `1.0.0.post1` instead. See
[Libraries → Versioning]({{< relref "libraries" >}}).
{{% /note %}}

### Strategy B — Tag-derived versions with `poetry-dynamic-versioning`

For trunk-based workflows where the version is derived from VCS tags, the third-party
[`poetry-dynamic-versioning`](https://github.com/mtkennerly/poetry-dynamic-versioning)
plugin computes the version at build time from your Git history, so you never hand-edit it.

Install it into Poetry's own environment:

```bash
poetry self add "poetry-dynamic-versioning[plugin]"
```

A typical PEP 621 configuration declares the version as `dynamic` and switches the build
backend:

```toml
[project]
name = "my-internal-lib"
dynamic = ["version"]

[tool.poetry-dynamic-versioning]
enable = true
vcs = "git"
style = "pep440"

[build-system]
requires = ["poetry-core>=2.0.0", "poetry-dynamic-versioning>=1.0.0,<2.0.0"]
build-backend = "poetry_dynamic_versioning.backend"
```

{{% note %}}
With dynamic versioning enabled, the version comes from tags, so `poetry version <rule>`
should not be used to bump releases — tag the commit instead (e.g. `git tag v1.2.4`). The
exact configuration keys (`style`, `pattern`, `format-jinja`, …) are owned by the plugin;
consult its
[documentation](https://github.com/mtkennerly/poetry-dynamic-versioning) for the
authoritative reference.
{{% /note %}}

### Ephemeral CI build labels

For non-release artifacts (e.g. per-commit builds pushed to a snapshot channel), append a
[PEP 440 local version](https://peps.python.org/pep-0440/#local-version-identifiers)
label at build time instead of bumping the real version:

```bash
poetry build --config-settings local-version="$(date +%Y%m%d)git$(git rev-parse --short HEAD)"
# -> e.g. my_internal_lib-1.2.4+20260614gitab12cd3-py3-none-any.whl
```

{{% warning %}}
The older `--local-version` flag is **deprecated** in favor of
`--config-settings local-version=...` shown above.
{{% /warning %}}

## 3. Pre-publish validation

Most indexes are **immutable**: once a version is uploaded it cannot be overwritten.
Validate thoroughly *before* publishing. The recommended order is **check → build →
external check → dry-run → publish**.

```bash
# 1. Validate pyproject.toml itself
poetry check

# 2. Build into a clean dist/ (sdist + wheel)
poetry build --clean

# 3. Validate the built artifacts' metadata renders on the index (external tool)
twine check dist/*

# 4. Exercise the full publish path without uploading
poetry publish --repository corp-pub --dry-run

# 5. Publish for real
poetry publish --repository corp-pub
```

A few notes on each step:

- **`poetry check`** validates the structure of `pyproject.toml` (including source
  configuration). See [`check`]({{< relref "cli#check" >}}).
- **`poetry build --clean`** removes stale artifacts from `dist/` first, so you never
  upload an old wheel by accident. By default it produces both an sdist and a wheel; limit
  with `-f sdist` or `-f wheel`. See [`build`]({{< relref "cli#build" >}}).
- **`twine check`** is **not** bundled with Poetry — it is a complementary tool from the
  [`twine`](https://twine.readthedocs.io/) project that verifies the package's long
  description and metadata will render correctly on a Warehouse-style index. Install it
  separately, e.g. `pipx install twine`, or add it to a dev group with
  `poetry add --group dev twine`.
- **`poetry publish --dry-run`** performs every step *except* the upload, surfacing
  auth/URL problems before they matter.

{{% note %}}
**Idempotent CI.** If a pipeline may re-run after a partial success, add
`--skip-existing` so that files already present on the index are skipped instead of
failing the job:

```bash
poetry publish --repository corp-pub --build --skip-existing
```

The `--build` flag builds immediately before uploading; if `dist/` already contains files
it will warn (or, when interactive, prompt) before rebuilding.
{{% /note %}}

## 4. Rolling back a published version

{{% warning %}}
Poetry has **no `yank` or `delete` command**. Publishing is intentionally one-way, and
package indexes treat uploaded versions as immutable — you cannot re-upload the same
version number with different contents. Plan releases accordingly.
{{% /warning %}}

### Preferred: roll *forward* with a new patch

In almost all cases the correct response to a bad release is to publish a fixed version
rather than remove the broken one. Removing a version that downstream projects have already
pinned will break their installs; a new patch will not.

```bash
poetry version patch          # 1.2.4 -> 1.2.5
poetry build --clean
twine check dist/*
poetry publish --repository corp-pub
```

If the broken version must also be made uninstallable for *new* resolutions, **yank** it
(see below) — but still publish the fixed version.

### Yank vs. delete

- **Yank** (per [PEP 592](https://peps.python.org/pep-0592/)) keeps the files available so
  that environments which *already* pin the exact version continue to resolve, but excludes
  the version from new dependency resolution. This is the safer option.
- **Delete** removes the files entirely. This breaks any consumer pinned to that exact
  version and should be reserved for cases like leaked secrets.

### Index-native removal (outside Poetry)

Because Poetry does not implement removal, use your index's own tooling. The exact
mechanism depends on the backend:

| Index | How to yank / delete (index-native) |
|---|---|
| PyPI / private Warehouse | Yank or delete a release from the project's web UI (no delete via the upload API) |
| devpi | `devpi remove "<package>==<version>"` |
| JFrog Artifactory | Delete the artifact path via the web UI or the Artifactory REST API |
| Sonatype Nexus | Delete the component via the web UI or the Nexus REST API |
| GitLab Package Registry | Delete the package version via the web UI or the Packages REST API |
| Azure Artifacts | Unlist or delete the package version via the web UI or `az artifacts` |

{{% note %}}
After yanking or deleting on the index, also invalidate caches so resolution does not keep
selecting the removed file: clear Poetry's cache with
[`poetry cache clear`]({{< relref "cli#cache-clear" >}}) (and any proxy/CDN cache your
index sits behind), then re-run `poetry lock` so the lock file no longer references it.
{{% /note %}}

## See also

- [Repositories]({{< relref "repositories" >}}) — sources, credentials, keyring, certificates
- [Configuration]({{< relref "configuration" >}}) — config files and environment variables
- [Libraries]({{< relref "libraries" >}}) — versioning and packaging fundamentals
- [The `pyproject.toml` file]({{< relref "pyproject" >}}) — project metadata reference
