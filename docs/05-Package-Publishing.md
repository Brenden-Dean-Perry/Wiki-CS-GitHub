[← Git and GitHub Guide](../README.md) | [Previous: GitHub Pages](04-GitHub-Pages.md) | [Next: Publishing a NuGet Package to GitHub →](06-Publishing-a-NuGet-Package.md)

# Package Development and Publishing

A **package** is reusable code bundled with a name and version, so other projects can install it instead of copying files. This page covers how to deliver one through GitHub. Read the overview, then go to your language:

- [C#](#c-github-packages-nuget)
- [JavaScript and TypeScript](#javascript-and-typescript-github-packages-npm)
- [C and C++](#c-and-c-repo-or-binary-release)
- [Python](#python-repo-or-wheel-release)
- [Go](#go-repo-delivery-only)
- [Rust](#rust-repo-delivery-only)
- [Quick reference: where the token goes](#quick-reference-where-the-token-goes)

## Overview: three delivery paths

Every package on GitHub reaches consumers by one of three paths, and the language decides which are available.

1. **GitHub Packages (native registry).** You publish a versioned package to GitHub’s own **registry** (a server that stores packages) for that ecosystem; consumers install with their normal package manager. Only npm, NuGet, Maven/Gradle, RubyGems and containers are supported.
2. **Repo delivery.** The package manager pulls source straight from the git repository, pinned to a tag or commit.
3. **Binary release delivery.** You attach a built artifact (wheel, tarball, prebuilt library) to a GitHub Release and consumers download it by URL.

| Language | 1. GitHub Packages | 2. Repo delivery | 3. Release binary |
| --- | --- | --- | --- |
| C# (.NET) | Yes, NuGet | Possible (submodule, project reference) | Possible (`.nupkg` as a local feed) |
| JS / TS | Yes, npm | Yes, `github:owner/repo#tag` | Yes, tarball URL |
| C / C++ | No | Yes, CMake FetchContent, submodule | Yes, CMake FetchContent URL |
| Python | No | Yes, `pip install git+https://…` | Yes, wheel URL |
| Go | No | Yes, the only path | No |
| Rust | No | Yes, the only path (git dependency) | No, Cargo has no URL dependencies |

The “Yes” cells in column 1 are the standard workflow for that ecosystem. Everything else is a convention you document for consumers.

Authentication is the shared cost. Installing from GitHub Packages (even a public npm or NuGet package) or from a private repo needs a token: a classic **personal access token** (PAT), which acts as a password with limited permissions, with `read:packages` (and `repo` for private source). Fine-grained tokens do not work with GitHub Packages. Inside GitHub Actions, use the built-in `GITHUB_TOKEN` with `packages: write` to publish. The publish workflows in this guide run on GitHub Actions; see [GitHub Actions](03-GitHub-Actions.md) for how workflow files work.

### Creating a release from the GitHub website

You can create a release by hand on github.com, with no CI workflow. This is the easiest start for new developers: build locally, upload the files, and move to an Actions workflow once the process is routine.

1. Open the repository and select **Releases** in the right sidebar, then **Draft a new release**.
2. Under **Choose a tag**, type a new tag such as `v1.2.3`; GitHub creates it on the target branch when you publish.
3. Add a title, and select **Generate release notes** to list merged pull requests automatically.
4. Drag your built files (wheel, `.tgz`, `.nupkg`, prebuilt `.tar.gz`) into **Attach binaries by dropping them here**.
5. Select **Publish release**. Use **Set as a pre-release** for betas.

Each uploaded file is then downloadable at `https://github.com/OWNER/REPO/releases/download/v1.2.3/<file name>`, the URL the consumer examples in this wiki use. GitHub also attaches the source code as `.zip` and `.tar.gz` automatically.

The tag created here is also all that Go, Rust and CMake `GIT_TAG` consumers need, so a website release doubles as repo delivery.

The same release from the command line, with the GitHub CLI:

```bash
gh release create v1.2.3 dist/* --title "v1.2.3" --generate-notes
```

The trade-off: hand-built files depend on your machine, and you must build each platform yourself. The Actions workflows in the language sections build them reproducibly on every tag.

For more on tags, release notes and editing a published release, see [GitHub Releases](02-GitHub-Releases.md).

## C#: GitHub Packages (NuGet)

C# uses path 1. Publish a `.nupkg` to `https://nuget.pkg.github.com/OWNER/index.json` and consume it through a `nuget.config` that carries the token. For a screenshot walkthrough of creating the token and adding the source in Visual Studio, see [Publishing a NuGet Package to GitHub](06-Publishing-a-NuGet-Package.md).

### 1. Package metadata

Set these in the library’s `.csproj`. `RepositoryUrl` links the package to its repo on GitHub.

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <PackageId>Acme.Widgets</PackageId>
  <Version>1.2.3</Version>
  <Authors>Acme</Authors>
  <Description>Widget helpers</Description>
  <RepositoryUrl>https://github.com/OWNER/widgets</RepositoryUrl>
</PropertyGroup>
```

### 2. Publish from GitHub Actions on a version tag

```yaml
name: publish-nuget
on:
  push:
    tags: ['v*']
permissions:
  contents: read
  packages: write
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'
          source-url: https://nuget.pkg.github.com/${{ github.repository_owner }}/index.json
        env:
          NUGET_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - run: dotnet pack -c Release -p:Version=${GITHUB_REF_NAME#v}
      - run: dotnet nuget push "**/bin/Release/*.nupkg" --skip-duplicate
```

Manual publish from a workstation: `dotnet nuget push bin/Release/Acme.Widgets.1.2.3.nupkg --source github --api-key $GITHUB_PAT` (a classic PAT with `write:packages`).

### 3. Consume: `nuget.config` with the token

Place this next to the solution. The token comes from an environment variable, so the file is safe to commit.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="github" value="https://nuget.pkg.github.com/OWNER/index.json" />
  </packageSources>
  <packageSourceCredentials>
    <github>
      <add key="Username" value="YOUR_GITHUB_USERNAME" />
      <add key="ClearTextPassword" value="%GITHUB_TOKEN%" />
    </github>
  </packageSourceCredentials>
</configuration>
```

Then `dotnet add package Acme.Widgets --version 1.2.3`. The token needs `read:packages`. Never commit a literal token.

## JavaScript and TypeScript: GitHub Packages (npm)

JS and TS follow the same path as C#. Only the config file changes: `.npmrc` replaces `nuget.config`, and the token goes in an `_authToken` line instead of an XML credentials block.

### 1. Package metadata

The package name must be scoped to the owner of the repo (`@owner/name`, lowercase).

```json
{
  "name": "@owner/widgets",
  "version": "1.2.3",
  "repository": "github:owner/widgets",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "files": ["dist"],
  "publishConfig": { "registry": "https://npm.pkg.github.com" },
  "scripts": { "build": "tsc", "prepublishOnly": "npm run build" }
}
```

Plain JS packages skip the `types`, `build` and `prepublishOnly` lines.

### 2. Publish from GitHub Actions on a version tag

```yaml
name: publish-npm
on:
  push:
    tags: ['v*']
permissions:
  contents: read
  packages: write
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: '22'
          registry-url: 'https://npm.pkg.github.com'
      - run: npm ci
        env:
          NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### 3. Consume: `.npmrc` with the token

Put this in the consuming project (or `~/.npmrc` for all projects). The scope line routes only `@owner` packages to GitHub; everything else still comes from npmjs.

```ini
@owner:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

Then `npm install @owner/widgets`. The token needs `read:packages`. Because it comes from an environment variable, the file is safe to commit.

### Alternative paths

**Repo delivery.** npm installs straight from git, pinned to a tag. No registry or token config is needed for public repos; private repos need git credentials or SSH.

```json
{ "dependencies": { "@owner/widgets": "github:owner/widgets#v1.2.3" } }
```

npm runs the `prepare` script after a git install, so a TypeScript package must build in `prepare`, not only in `prepublishOnly`.

**Release tarball.** Run `npm pack`, attach the `.tgz` to a GitHub Release, and consumers install by URL: `npm install https://github.com/owner/widgets/releases/download/v1.2.3/owner-widgets-1.2.3.tgz`. This works without auth for public repos only.

## C and C++: repo or binary release

GitHub Packages has no C/C++ registry, so you choose between path 2 (consumers build from source) and path 3 (consumers download a prebuilt library). Both are consumed through CMake.

### Path 2: repo delivery

Expose a namespaced target and install rules in the library’s `CMakeLists.txt`:

```cmake
add_library(widgets src/widgets.cpp)
add_library(widgets::widgets ALIAS widgets)
target_include_directories(widgets PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
```

Tag a release (`git tag v1.2.3 && git push --tags`). Consumers pin that tag with FetchContent:

```cmake
include(FetchContent)
FetchContent_Declare(widgets
  GIT_REPOSITORY https://github.com/OWNER/widgets.git
  GIT_TAG v1.2.3)
FetchContent_MakeAvailable(widgets)
target_link_libraries(app PRIVATE widgets::widgets)
```

A git submodule (`git submodule add https://github.com/OWNER/widgets.git extern/widgets` plus `add_subdirectory(extern/widgets)`) gives the same result with the version pinned by the submodule commit. Private repos need git credentials on the consumer’s machine or CI runner.

### Path 3: binary release delivery

Build per platform in CI and attach archives to a GitHub Release:

New to this? Build the archive locally and upload it through the website instead (see [Creating a release from the GitHub website](#creating-a-release-from-the-github-website)); adopt the workflow below later.

```yaml
name: release-binaries
on:
  push:
    tags: ['v*']
permissions:
  contents: write
jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - run: cmake -B build -DCMAKE_BUILD_TYPE=Release
      - run: cmake --build build --config Release
      - run: cmake --install build --config Release --prefix stage
      - run: cmake -E tar czf widgets-${{ github.ref_name }}-${{ runner.os }}.tar.gz stage
      - uses: softprops/action-gh-release@v3
        with:
          files: widgets-*.tar.gz
```

Consumers download the archive for their platform, verify its hash, and use `find_package`:

```cmake
include(FetchContent)
FetchContent_Declare(widgets_bin
  URL https://github.com/OWNER/widgets/releases/download/v1.2.3/widgets-v1.2.3-Linux.tar.gz
  URL_HASH SHA256=<sha256 of the archive>)
FetchContent_MakeAvailable(widgets_bin)
list(APPEND CMAKE_PREFIX_PATH "${widgets_bin_SOURCE_DIR}/stage")
find_package(widgets CONFIG REQUIRED)
target_link_libraries(app PRIVATE widgets::widgets)
```

This needs `install(EXPORT …)` rules and a generated `widgetsConfig.cmake` in the library so `find_package` can resolve the target. Plain URL downloads work for public repos only; for private release assets use `gh release download` in the build script.

Choose path 2 for small libraries and fast iteration; choose path 3 when builds are slow or need toolchains the consumer lacks.

## Python: repo or wheel release

GitHub Packages has no PyPI registry, so Python uses path 2 or path 3. Both need a standard `pyproject.toml`.

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "acme-widgets"
version = "1.2.3"
requires-python = ">=3.10"
```

### Path 2: repo delivery

Tag the release, then consumers install from git. In `requirements.txt` or on the command line:

```bash
pip install "acme-widgets @ git+https://github.com/OWNER/widgets.git@v1.2.3"
```

Private repos: use `git+https://${GITHUB_TOKEN}@github.com/OWNER/widgets.git@v1.2.3` in CI, or `git+ssh://git@github.com/OWNER/widgets.git@v1.2.3` with an SSH key. pip builds the package on the consumer’s machine.

### Path 3: wheel attached to a release

New to this? Run `python -m build` locally and drag the file from `dist/` into a release on the website (see [Creating a release from the GitHub website](#creating-a-release-from-the-github-website)). The workflow below automates the same steps.

```yaml
name: release-wheel
on:
  push:
    tags: ['v*']
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: '3.12'
      - run: python -m pip install build
      - run: python -m build
      - uses: softprops/action-gh-release@v3
        with:
          files: dist/*
```

Consumers install the prebuilt wheel by URL, with no build step:

```bash
pip install https://github.com/OWNER/widgets/releases/download/v1.2.3/acme_widgets-1.2.3-py3-none-any.whl
```

Pure-Python packages need one wheel. Packages with compiled extensions need one wheel per platform and Python version (use `cibuildwheel`). Release URLs work without auth for public repos only.

## Go: repo delivery only

Go modules are fetched from the repository itself, and the git tag is the version. There is no publish step beyond pushing a tag.

### Publish

Name the module after the repo path in `go.mod`, then push a semver tag with a leading `v`:

```bash
# go.mod starts with: module github.com/OWNER/widgets
git tag v1.2.3
git push origin v1.2.3
```

Modules at major version 2 or higher must put the version in the path (`module github.com/OWNER/widgets/v2`).

### Consume

```bash
go get github.com/OWNER/widgets@v1.2.3
```

### Private repos

Tell Go to skip the public proxy and checksum database for your modules, and give git a token:

```bash
go env -w GOPRIVATE=github.com/OWNER/*
git config --global url."https://${GITHUB_USER}:${GITHUB_TOKEN}@github.com/".insteadOf "https://github.com/"
```

In CI, write the same `insteadOf` rule using the job’s token. The token needs `repo` scope (read access to the private repo).

A tag is effectively permanent: the public proxy caches it, so fix mistakes by publishing a new version, not by moving the tag.

## Rust: repo delivery only

Cargo has no GitHub registry and no dependency form that takes a download URL. The only way to depend on a GitHub-hosted crate is a git dependency, pinned to a tag, branch or commit.

### Publish

Set normal metadata in `Cargo.toml` and push a tag. There is no upload step.

```toml
[package]
name = "widgets"
version = "1.2.3"
edition = "2021"
```

```bash
git tag v1.2.3 && git push origin v1.2.3
```

### Consume

```toml
[dependencies]
widgets = { git = "https://github.com/OWNER/widgets", tag = "v1.2.3" }
```

Use `rev = "<commit sha>"` for an exact commit, which is the most reproducible. `Cargo.lock` records the resolved commit either way. For a crate inside a workspace, Cargo finds it by package name within the repo.

### Private repos

Cargo shells out to git only when told to. Add this to `~/.cargo/config.toml` (or set the environment variable `CARGO_NET_GIT_FETCH_WITH_CLI=true`), then give git a token or SSH key:

```toml
[net]
git-fetch-with-cli = true
```

```bash
git config --global url."https://${GITHUB_USER}:${GITHUB_TOKEN}@github.com/".insteadOf "https://github.com/"
```

Or use an SSH URL in the dependency: `git = "ssh://git@github.com/OWNER/widgets.git"`.

What does not work: `url = "https://…/widgets.tar.gz"` dependencies and release-asset downloads. Cargo accepts only registry, git and path sources, so binary release delivery is not available for Rust crates.

## Quick reference: where the token goes

| Language | Path | Auth config | Token scope for consumers |
| --- | --- | --- | --- |
| C# | GitHub Packages | `nuget.config`, `packageSourceCredentials` | `read:packages` |
| JS / TS | GitHub Packages | `.npmrc`, `_authToken` line | `read:packages` |
| C / C++ | Repo or release | git credentials; none for public release URLs | `repo` (private source only) |
| Python | Repo or release | token or SSH key in the `git+` URL | `repo` (private source only) |
| Go | Repo | `GOPRIVATE` plus git `insteadOf` rule | `repo` (private source only) |
| Rust | Repo | `net.git-fetch-with-cli` plus git credentials | `repo` (private source only) |

Gotchas that apply across languages:

- Publishing from Actions uses `GITHUB_TOKEN` and needs `permissions: packages: write` (or `contents: write` for release uploads).
- Consuming from outside Actions needs a classic personal access token. Fine-grained tokens are not accepted by GitHub Packages.
- Keep tokens in environment variables or secrets. Config files that reference `${GITHUB_TOKEN}` or `%GITHUB_TOKEN%` are safe to commit.
- Package names for npm must be scoped to the lowercase owner; NuGet and npm packages linked to a repo show up on its page and inherit its access permissions, but not its visibility. A new package is private until you change that in the package’s settings.
- Version by tag everywhere (`v1.2.3`). For Go, Rust git dependencies and CMake `GIT_TAG`, the tag is the version, so never move a published tag.
