---
title: "Enterprise Private PyPI Publishing Guide"
draft: false
type: docs
layout: "docs"

menu:
  docs:
    weight: 55
---

# Enterprise Private PyPI Publishing Guide

This guide provides a comprehensive walkthrough for publishing Python packages to
enterprise private PyPI repositories using Poetry 2.x. It covers private source
configuration, versioning standards, pre-publish validation, and rollback strategies.

{{% note %}}
This guide assumes you are using Poetry 2.x with the PEP 621 `[project]` table.
If you are migrating from Poetry 1.x, refer to the [FAQ]({{< relref "faq" >}})
for migration instructions.
{{% /note %}}

## Overview

Publishing to a private PyPI in an enterprise environment typically involves four
distinct concerns:

1. **Package Sources** — Where Poetry *discovers and installs* dependencies from
   (project-local, in `pyproject.toml`).
2. **Publishable Repositories** — Where Poetry *uploads* built packages to
   (user-global, in `config.toml`).
3. **Versioning** — How version numbers are assigned and managed before release.
4. **Validation & Rollback** — Pre-publish checks and post-publish recovery.

{{% warning %}}
[Package sources]({{< relref "repositories#package-sources" >}}) and
[publishable repositories]({{< relref "repositories#publishable-repositories" >}}) are
**separate concepts** in Poetry. A package source tells Poetry where to find packages
to install; a publishable repository tells Poetry where to upload packages you build.
They typically use different URLs (Simple API vs. Upload API) and may use different
credentials.
{{% /warning %}}

---

## 1. Private Source Configuration

### 1.1 Project-Level Configuration (pyproject.toml)

Package sources are configured in `pyproject.toml` under the
`[[tool.poetry.source]]` table. These sources control where Poetry **installs
dependencies from**. They are local to the project and should be committed to
version control.

Use the [`source add`]({{< relref "cli#source" >}}) command or edit
`pyproject.toml` directly:

```bash
poetry source add --priority=primary internal https://pypi.internal.example.com/simple/
```

This generates the following in your `pyproject.toml`:

```toml
[[tool.poetry.source]]
name = "internal"
url = "https://pypi.internal.example.com/simple/"
priority = "primary"
```

#### Priority Levels

Poetry supports three [priority levels]({{< relref "repositories#primary-package-sources" >}})
for package sources:

| Priority       | Behavior                                                                                       |
|----------------|------------------------------------------------------------------------------------------------|
| `primary`      | Searched first for all packages. Disables implicit PyPI when at least one primary source exists. |
| `supplemental` | Searched only if no higher-priority source provides the package.                               |
| `explicit`     | Searched only for packages that explicitly declare `source = "name"`.                          |

**Recommended enterprise pattern** — Use the internal index as the primary source,
and keep PyPI as supplemental for packages not hosted internally:

```toml
[[tool.poetry.source]]
name = "internal"
url = "https://pypi.internal.example.com/simple/"
priority = "primary"

[[tool.poetry.source]]
name = "pypi"
priority = "supplemental"
```

{{% note %}}
When PyPI is configured explicitly (as shown above), its `url` must be **omitted** —
PyPI's URL is managed internally by Poetry.
{{% /note %}}

#### Package Source Constraint

For packages that must only be fetched from your private index, add a
[source constraint]({{< relref "repositories#package-source-constraint" >}}) to
prevent [dependency confusion attacks](https://azure.microsoft.com/en-us/blog/securing-development-supply-chain-at-microsoft/):

```toml
[tool.poetry.dependencies]
my-internal-lib = { version = "^2.0", source = "internal" }
```

```bash
poetry add --source internal my-internal-lib
```

### 1.2 Global / User-Level Configuration (config.toml)

Publishable repositories are configured globally using the
[`config`]({{< relref "cli#config" >}}) command. These settings are stored in
the user's `config.toml` file (see [Configuration]({{< relref "configuration" >}})
for default paths) and tell Poetry where to **upload** packages.

```bash
poetry config repositories.internal https://pypi.internal.example.com/legacy/
```

{{% note %}}
The [Legacy Upload API](https://warehouse.pypa.io/api-reference/legacy.html#upload-api)
endpoint (`/legacy/`) is typically **different** from the Simple API endpoint
(`/simple/`). Verify the correct URL with your repository administrator.
{{% /note %}}

#### Configuring Credentials

Credentials are configured per-repository and stored in `auth.toml` or the system
keyring:

```bash
# Using a PyPI-style token (recommended)
poetry config pypi-token.internal <your-token>

# Using HTTP basic authentication
poetry config http-basic.internal <username> <password>
```

{{% warning %}}
If you use different credentials for installing (package source) and publishing
(publishable repository), use **different names** for the two configurations:

```bash
# Source for installing
poetry source add --priority=primary internal-src https://pypi.internal.example.com/simple/
poetry config http-basic.internal-src <read-username> <read-password>

# Repository for publishing
poetry config repositories.internal-pub https://pypi.internal.example.com/legacy/
poetry config http-basic.internal-pub <write-username> <write-password>
```
{{% /warning %}}

#### Using Environment Variables

In CI/CD pipelines, use environment variables instead of config files. All settings
can be prefixed with `POETRY_` and use uppercase with underscores:

```bash
# Publishable repository URL
export POETRY_REPOSITORIES_INTERNAL_PUB_URL=https://pypi.internal.example.com/legacy/

# Credentials
export POETRY_PYPI_TOKEN_INTERNAL_PUB=<your-token>
# or
export POETRY_HTTP_BASIC_INTERNAL_PUB_USERNAME=<username>
export POETRY_HTTP_BASIC_INTERNAL_PUB_PASSWORD=<password>
```

### 1.3 Project-Level vs. Global Configuration Comparison

| Aspect                     | `pyproject.toml` (Package Source)             | `config.toml` (Publishable Repository)          |
|----------------------------|-----------------------------------------------|-------------------------------------------------|
| **Purpose**                | Discover and install dependencies             | Upload built packages                           |
| **Scope**                  | Project-local (committed to VCS)              | User-global (per-machine)                       |
| **File location**          | `./pyproject.toml`                            | `~/.config/pypoetry/config.toml`                |
| **Config command**         | `poetry source add`                           | `poetry config repositories.<name> <url>`       |
| **Credential command**     | `poetry config http-basic.<name>`             | `poetry config http-basic.<name>`               |
| **API used**               | Simple API (PEP 503) — `/simple/`             | Legacy Upload API — `/legacy/`                  |
| **Env var prefix**         | N/A (set via `pyproject.toml`)                | `POETRY_REPOSITORIES_<NAME>_URL`                |
| **Typical URL suffix**     | `/simple/`                                    | `/legacy/`                                      |
| **Shared across team?**    | Yes (in VCS)                                  | No (per-developer or CI)                        |

#### Complete Enterprise Configuration Example

A typical enterprise project uses **both** configurations together. The package
source provides dependencies; the publishable repository receives uploads.

```toml
# pyproject.toml — project-level package source
[project]
name = "my-enterprise-lib"
version = "1.2.0"
description = "Internal shared library"
requires-python = ">=3.10"
dependencies = [
    "httpx (>=0.28.0,<0.29.0)",
]

[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"

[[tool.poetry.source]]
name = "internal"
url = "https://pypi.internal.example.com/simple/"
priority = "primary"

[tool.poetry]
requires-poetry = ">=2.0"

[tool.poetry.dependencies]
my-other-internal-lib = { version = "^1.0", source = "internal" }
```

```bash
# Global publishable repository (run once per developer / CI runner)
poetry config repositories.internal-pub https://pypi.internal.example.com/legacy/
poetry config http-basic.internal-pub <username> <password>
```

```bash
# Build and publish
poetry publish --build --repository internal-pub
```

---

## 2. Versioning Standards

### 2.1 PEP 440 and Semantic Versioning

Poetry requires all version strings to comply with
[PEP 440](https://peps.python.org/pep-0440/). While Poetry does not enforce a
specific release convention, it supports
[semantic versioning](https://semver.org/) within the scope of PEP 440.

**Recommended enterprise versioning policy:**

| Component      | When to increment                           | Example         |
|----------------|---------------------------------------------|-----------------|
| **Major**      | Breaking API changes                        | `1.0.0` → `2.0.0` |
| **Minor**      | New features, backward-compatible           | `1.0.0` → `1.1.0` |
| **Patch**      | Bug fixes, backward-compatible              | `1.0.0` → `1.0.1` |
| **Pre-release**| Alpha/beta/RC before a stable release       | `1.0.0a0`, `1.0.0b1`, `1.0.0rc1` |

{{% note %}}
PEP 440 pre-release identifiers differ from semver: use `a` (alpha), `b` (beta),
and `rc` (release candidate) suffixes. For example, `1.0.0-hotfix.1` is **not**
valid — use `1.0.0.post1` for post-releases instead.
{{% /note %}}

### 2.2 Using the `poetry version` Command

The [`version`]({{< relref "cli#version" >}}) command reads and bumps the version
in `pyproject.toml`, updating both `[project].version` and `[tool.poetry].version`
(if present).

```bash
# Display current version
poetry version

# Bump by rule
poetry version patch      # 1.2.0 → 1.2.1
poetry version minor      # 1.2.1 → 1.3.0
poetry version major      # 1.3.0 → 2.0.0

# Pre-release bumps
poetry version prepatch       # 1.2.0 → 1.2.1a0
poetry version prerelease     # 1.2.1a0 → 1.2.1a1

# Advance pre-release phase
poetry version prerelease --next-phase  # 1.2.1a1 → 1.2.1b0
poetry version prerelease --next-phase  # 1.2.1b0 → 1.2.1rc0
poetry version prerelease --next-phase  # 1.2.1rc0 → 1.2.1

# Set an explicit version
poetry version 3.0.0
```

**Pre-publish version bump script:**

```bash
#!/bin/bash
set -euo pipefail

# Bump the version based on release type
RELEASE_TYPE="${1:-patch}"
poetry version "$RELEASE_TYPE"

# Capture the new version for tagging
NEW_VERSION=$(poetry version --short)

# Commit and tag
git add pyproject.toml
git commit -m "chore: bump version to ${NEW_VERSION}"
git tag "v${NEW_VERSION}"
git push origin main --tags
```

### 2.3 Using the `poetry-dynamic-versioning` Plugin

[poetry-dynamic-versioning](https://github.com/mtkennerly/poetry-dynamic-versioning)
is a third-party plugin that sets the package version automatically from **Git
tags** using [dunamai](https://github.com/mtkennerly/dunamai). This eliminates
manual version bumps and keeps your version numbers tightly coupled to your
release tags.

#### Installation

Install the plugin into Poetry's own environment:

```bash
poetry self add poetry-dynamic-versioning[plugin]
```

Or declare it as a project-level required plugin in `pyproject.toml`:

```toml
[tool.poetry.requires-plugins]
poetry-dynamic-versioning = ">=1.0.0"
```

#### Configuration

Add the following to your `pyproject.toml`:

```toml
[project]
name = "my-enterprise-lib"
dynamic = ["version"]
description = "Internal shared library"
requires-python = ">=3.10"
dependencies = [
    "httpx (>=0.28.0,<0.29.0)",
]

[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"

[tool.poetry]
# Base version used when no git tags are found
version = "0.0.0"

[tool.poetry.requires-plugins]
poetry-dynamic-versioning = ">=1.0.0"

[tool.poetry-dynamic-versioning]
enable = true
vcs = "git"
style = "pep440"
# Format: X.Y.Z for stable tags, X.Y.Z.devN+HASH for untagged commits
format-jinja = """
    {%- if distance == 0 -%}
        {{ base }}
    {%- else -%}
        {{ base }}.dev{{ distance }}+{{ commit }}
    {%- endif -%}
"""
```

{{% note %}}
When using `dynamic = ["version"]` in `[project]`, Poetry reads the base version
from `[tool.poetry].version`. The plugin overrides this at build time with the
version derived from Git tags.
{{% /note %}}

#### Tagging Workflow

```bash
# Create a stable release tag
git tag v1.2.0
git push origin v1.2.0

# Build — the plugin reads the tag and sets version to 1.2.0
poetry build

# Build from an untagged commit (3 commits after v1.2.0)
# → version becomes 1.2.0.dev3+abc1234
poetry build
```

{{% warning %}}
The `poetry-dynamic-versioning` plugin is a **third-party** package and is not
maintained by the Poetry team. Verify compatibility with your Poetry version
before adopting it in production pipelines.
{{% /warning %}}

---

## 3. Pre-Publish Testing and Validation

Before publishing to any private PyPI, run the following validation pipeline
to catch metadata errors, build failures, and packaging issues early.

### 3.1 Validate `pyproject.toml`

Use [`poetry check`]({{< relref "cli#check" >}}) to verify the project
configuration is valid:

```bash
poetry check
```

This validates `pyproject.toml` against Poetry's schema and reports any
structural or semantic issues (missing fields, invalid source references, etc.).

### 3.2 Build the Package

Build both distribution formats (sdist and wheel):

```bash
# Clean previous build artifacts first
poetry build --clean
```

This produces two files under the `dist/` directory:

```
dist/
├── my_enterprise_lib-1.2.0.tar.gz      # sdist (source distribution)
└── my_enterprise_lib-1.2.0-py3-none-any.whl  # wheel (built distribution)
```

{{% note %}}
Use `--clean` to remove stale artifacts from previous builds. The
[`publish`]({{< relref "cli#publish" >}}) command uploads only artifacts matching
the **latest version** found in the `dist/` directory, but stale files can cause
confusion.
{{% /note %}}

To build a single format for faster iteration:

```bash
poetry build --format wheel   # wheel only
poetry build --format sdist   # sdist only
```

### 3.3 Validate with `twine check`

[Twine](https://twine.readthedocs.io/) is the canonical PyPI tool for validating
package metadata and rendering. Install and run it against your built artifacts:

```bash
# Install twine (if not already available)
pip install twine

# Validate metadata and long description rendering
twine check dist/*
```

`twine check` verifies:

- Package metadata compliance with [core metadata specification](https://packaging.python.org/en/latest/specifications/core-metadata/)
- Long description renders correctly on PyPI-style index pages
- Required fields (`name`, `version`, `summary`) are present
- Wheel and sdist contents are structurally valid

Expected output for a healthy package:

```
Checking dist/my_enterprise_lib-1.2.0-py3-none-any.whl: PASSED
Checking dist/my_enterprise_lib-1.2.0.tar.gz: PASSED
```

### 3.4 Dry-Run Publish

Use the `--dry-run` flag to simulate the publish without actually uploading:

```bash
poetry publish --build --repository internal-pub --dry-run
```

This performs all preparation steps (metadata extraction, hash computation,
authentication check) but skips the actual upload. It is useful for verifying
credentials and repository connectivity.

### 3.5 Local Installation Test

Verify the built package installs and imports correctly:

```bash
# Create a temporary virtual environment for testing
python -m venv /tmp/test-install
source /tmp/test-install/bin/activate

# Install the wheel directly
pip install dist/my_enterprise_lib-1.2.0-py3-none-any.whl

# Verify import and basic functionality
python -c "import my_enterprise_lib; print(my_enterprise_lib.__version__)"

# Clean up
deactivate
rm -rf /tmp/test-install
```

### 3.6 Complete Pre-Publish Checklist

The following script combines all steps into a single validation pipeline,
suitable for use in CI/CD:

```bash
#!/bin/bash
set -euo pipefail

echo "=== Step 1: Validate pyproject.toml ==="
poetry check

echo "=== Step 2: Build package ==="
poetry build --clean

echo "=== Step 3: Twine metadata check ==="
pip install twine
twine check dist/*

echo "=== Step 4: Dry-run publish ==="
poetry publish --repository internal-pub --dry-run

echo "=== Step 5: Local install test ==="
WHEEL=$(ls dist/*.whl | head -1)
python -m venv /tmp/test-install
/tmp/test-install/bin/pip install "$WHEEL"
/tmp/test-install/bin/python -c "import my_enterprise_lib; print('OK:', my_enterprise_lib.__version__)"
rm -rf /tmp/test-install

echo "=== All checks passed ==="
```

---

## 4. Rollback Published Versions

Once a package version is published to a private PyPI, rollback strategy
depends on the repository server software in use.

### 4.1 Yank a Version (Recommended First Step)

[Yanking](https://peps.python.org/pep-0592/) marks a version as "withdrawn" so
that package managers will not install it by default, but it remains available
for projects that pin to the exact version.

```bash
# Using Poetry (requires the private index to support PEP 592)
poetry publish --repository internal-pub  # re-upload if needed

# Using twine (if the server supports the yank API)
twine yank --repository-url https://pypi.internal.example.com/legacy/ \
    my-enterprise-lib==1.2.0
```

{{% note %}}
Not all private PyPI servers support PEP 592 yanking. Check your server's
documentation. Servers that support yanking include:
- **GitLab Package Registry** (GitLab 15.0+)
- **devpi** (with `devpi yank` command)
- **Nexus Repository** (via the REST API or UI)
{{% /note %}}

### 4.2 Delete a Version

If yanking is insufficient or not supported, delete the version entirely using
your server's API or admin interface.

#### Nexus Repository

```bash
# Delete a specific asset via the Nexus REST API
curl -u <username>:<password> \
    -X DELETE \
    "https://nexus.example.com/service/rest/v1/assets/<asset-id>"

# Or delete all assets for a specific version
curl -u <username>:<password> \
    -X DELETE \
    "https://nexus.example.com/service/rest/v1/components/<component-id>"
```

#### JFrog Artifactory

```bash
# Delete a specific version directory
curl -u <username>:<password> \
    -X DELETE \
    "https://artifactory.example.com/api/pypi/internal-pypi/my-enterprise-lib/1.2.0/"
```

#### GitLab Package Registry

```bash
# Using the GitLab API
curl --header "PRIVATE-TOKEN: <your-token>" \
    -X DELETE \
    "https://gitlab.example.com/api/v4/projects/<project-id>/packages/<package-id>"
```

#### pypiserver

```bash
# pypiserver stores packages as flat files — delete them directly
rm /path/to/packages/my_enterprise_lib-1.2.0*
```

### 4.3 Re-Publish After Fix

After rolling back, fix the issue and publish a new version:

```bash
# Bump to the next patch version
poetry version patch   # 1.2.0 → 1.2.1

# Rebuild and re-publish
poetry build --clean
poetry publish --repository internal-pub
```

{{% warning %}}
**Never re-publish the same version number** after deleting it. Most package
managers (including `pip`) cache downloaded packages and may not pick up the
replaced artifact. Always increment the version number when re-publishing.
{{% /warning %}}

### 4.4 Rollback Decision Matrix

| Scenario                            | Action                                     |
|-------------------------------------|--------------------------------------------|
| Bug found, new version available    | Yank old version, publish new version       |
| Metadata error, same code           | Delete version, fix metadata, bump & republish |
| Security vulnerability              | Yank immediately, publish patched version   |
| Server does not support yank/delete | Publish a new version with the fix          |
| Need to fully remove all traces     | Delete via server API, bump version         |

---

## 5. CI/CD Integration Best Practices

### 5.1 Complete GitHub Actions Example

```yaml
name: Publish to Private PyPI

on:
  push:
    tags:
      - 'v*'

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # Required for poetry-dynamic-versioning

      - name: Install Poetry
        run: pipx install poetry

      - name: Set up Python
        run: poetry env use python3.12

      - name: Install dependencies
        run: poetry install --no-interaction

      - name: Validate and build
        run: |
          poetry check
          poetry build --clean

      - name: Metadata check
        run: |
          pip install twine
          twine check dist/*

      - name: Publish
        env:
          POETRY_REPOSITORIES_INTERNAL_PUB_URL: ${{ vars.PRIVATE_PYPI_URL }}
          POETRY_PYPI_TOKEN_INTERNAL_PUB: ${{ secrets.PRIVATE_PYPI_TOKEN }}
        run: |
          poetry publish --repository internal-pub
```

### 5.2 Credential Security

{{% warning %}}
**Never commit credentials** to version control. Use one of these approaches
in CI/CD pipelines:
{{% /warning %}}

| Method                    | Scope       | Recommended for              |
|---------------------------|-------------|------------------------------|
| Environment variables     | Per-job     | All CI platforms             |
| CI/CD secrets store       | Per-project | GitHub Actions, GitLab CI    |
| OIDC token exchange       | Per-job     | Modern cloud-native setups   |
| Keyring backend           | Per-runner  | Long-lived CI agents         |

### 5.3 Custom CA Certificates

If your private PyPI uses a self-signed or internal CA certificate, configure
Poetry to trust it:

```bash
# Point to the CA bundle
poetry config certificates.internal-pub.cert /path/to/internal-ca.pem

# For mutual TLS, also provide a client certificate
poetry config certificates.internal-pub.client-cert /path/to/client.pem
```

In CI/CD, inject the certificate via a secret and set the path before publishing.
