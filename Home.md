# yspm Wiki

## `Home.md`

# yspm

**A small Linux package manager written in Go.**

**Current version:** `v0.1.0`
**Release:** First release
**Platform:** Linux x86_64

`yspm` is a small, stable-release package manager designed to provide a simple and understandable package-management workflow.

```text
yspm update
yspm search firefox
yspm info firefox
yspm install firefox
yspm list
yspm upgrade
yspm remove firefox
```

## Goals

yspm focuses on:

* A small and predictable CLI
* Stable numbered repository releases
* Package metadata and dependency handling
* SHA-256 package verification
* Local package caching
* Safe installation and removal
* A simple Go codebase

## Documentation

* [[Installation]]
* [[Commands]]
* [[Package Format]]
* [[Repository]]
* [[Architecture]]
* [[Security]]
* [[Release Model]]
* [[Development]]

## Project status

`v0.1.0` is the first release of yspm.

The first release intentionally keeps the feature set small. Repository administration and package-building tools are not part of the yspm client.

---

## `Installation.md`

# Installation

## Requirements

* Linux
* x86_64
* Go 1.23 or newer when building from source

## Build from source

Clone the repository and build the executable:

```bash
git clone <repository>
cd yspm
go build -o yspm ./cmd/yspm
```

Run:

```bash
./yspm --help
```

## User-local installation

Install the executable into the user's local binary directory:

```bash
mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
```

Make sure `~/.local/bin` is included in `PATH`.

Check:

```bash
echo $PATH
```

## First use

Refresh repository metadata:

```bash
yspm update
```

Search for a package:

```bash
yspm search firefox
```

Inspect it:

```bash
yspm info firefox
```

Install it:

```bash
yspm install firefox
```

## Local repository testing

For development and testing, a repository index can be selected with:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

Then:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
```

---

## `Commands.md`

# Commands

## `update`

Refresh repository metadata for the currently selected stable release.

```bash
yspm update
```

`update` does not install or upgrade packages.

## `search`

Search package names and descriptions.

```bash
yspm search firefox
yspm search browser
yspm search editor
```

## `info`

Display package metadata:

```bash
yspm info firefox
```

Information may include:

* Name
* Version
* Description
* Architecture
* Package type
* License
* Dependencies
* Size
* SHA-256 checksum

## `install`

Install a package and its dependencies.

```bash
yspm install ripgrep
```

If a package depends on other packages, yspm resolves and installs those dependencies first.

Example:

```bash
yspm install devkit
```

may install:

```text
ripgrep
fzf
bat
eza
devkit
```

## `list`

List installed packages:

```bash
yspm list
```

## `upgrade`

Upgrade installed packages within the currently selected stable release:

```bash
yspm upgrade
```

`upgrade` does not silently move the system to another repository release.

## `remove`

Remove an installed package:

```bash
yspm remove ripgrep
```

yspm prevents removal when another installed package still depends on the requested package.

---

## `Package-Format.md`

# Package Format

yspm separates package metadata from package contents.

## Package metadata

A package entry can contain:

```json
{
  "name": "ripgrep",
  "version": "15.2.0",
  "description": "Line-oriented search tool",
  "os": "linux",
  "architecture": "x86_64",
  "license": "MIT OR Unlicense",
  "size": 1234567,
  "url": "packages/ripgrep/ripgrep-15.2.0.tar.gz",
  "sha256": "64-character-hex-string",
  "dependencies": []
}
```

## Package types

### `binary`

Command-line software distributed as an archive.

Examples include:

```text
ripgrep
fzf
fd
bat
zoxide
lazygit
delta
eza
```

### `app`

Graphical applications distributed using their upstream archive.

Examples include:

```text
Firefox
Brave
Visual Studio Code
```

### `appimage`

Applications distributed as a single AppImage file.

Example:

```text
Obsidian
```

### `meta`

A package containing no application files. It only declares dependencies.

Example:

```json
{
  "name": "devkit",
  "version": "1.0.0",
  "kind": "meta",
  "dependencies": [
    "ripgrep",
    "fzf",
    "bat",
    "eza"
  ]
}
```

## Versions

Package versions are explicit.

For example:

```text
ripgrep 15.2.0
ripgrep 15.2.1
ripgrep 15.3.0
```

The repository maintainer determines which versions are included in a stable release.

---

## `Repository.md`

# Repository

## Repository layout

yspm uses numbered stable releases:

```text
repo/
└── releases/
    ├── 1/
    │   └── index.json
    └── 2/
        └── index.json
```

`v0.1.0` uses repository release `1`.

## `index.json`

The repository index contains the package catalog for a release.

It provides enough metadata for commands such as:

```bash
yspm search firefox
yspm info firefox
```

without downloading the actual package first.

## Stable release pinning

An installed system is associated with one numbered repository release.

For example:

```text
Release 1
```

Running:

```bash
yspm update
```

refreshes metadata for Release 1.

Running:

```bash
yspm upgrade
```

updates packages available inside Release 1.

The system does not silently jump from:

```text
Release 1 → Release 2
```

A future release upgrade will be an explicit operation.

## External upstream packages

Large applications can point directly to official upstream download locations instead of storing their binaries in the yspm repository.

This keeps the repository smaller while allowing yspm to manage the package metadata and verification process.

---

## `Release-Model.md`

# Release Model

## Stable releases

yspm follows a **stable-release model** rather than a rolling-release model.

Repository releases are numbered:

```text
Release 1
Release 2
Release 3
```

A system remains attached to the selected release until an explicit release upgrade is performed.

## Package updates

Packages can receive updates while remaining inside the same stable release.

For example:

```text
Release 1

ripgrep 15.2.0
     ↓
ripgrep 15.2.1
     ↓
ripgrep 15.3.0
```

The repository maintainer controls which versions enter the stable release.

## `update` and `upgrade`

### `update`

Refreshes repository metadata:

```bash
yspm update
```

### `upgrade`

Updates installed packages:

```bash
yspm upgrade
```

Neither command changes the selected stable release.

## Future releases

A future version of yspm may provide an explicit release transition such as:

```bash
yspm release upgrade 2
```

The exact interface is intentionally not part of `v0.1.0`.

---

## `Security.md`

# Security

Package managers execute software downloaded from external sources, so package integrity is a core requirement.

## SHA-256 verification

Every installable non-meta package is expected to provide a SHA-256 checksum.

The installation process is conceptually:

```text
download
   ↓
calculate SHA-256
   ↓
compare with repository metadata
   ↓
match?
 ┌─┴───────────────┐
yes                no
 ↓                  ↓
continue           reject
```

A checksum mismatch causes installation to stop.

## Cache verification

Packages stored in the local cache are not automatically trusted.

Before a cached package is reused, yspm can verify its SHA-256 against the repository metadata.

## Archive safety

Package archives must not be able to write files outside their intended installation directory.

Paths such as:

```text
../../etc/passwd
```

are rejected during extraction.

## Stable-release protection

The stable repository release acts as an additional boundary.

`upgrade` only considers packages from the currently selected release.

## Security limitations of v0.1

The first release does not yet implement:

* Repository signing
* Package signatures
* TUF-style metadata
* Transparency logs
* Sandboxed package installation

SHA-256 provides file-integrity verification. It does not prove the identity of the publisher by itself.

These are possible areas for future releases.

---

## `Architecture.md`

# Architecture

yspm is divided into small internal components.

```text
cmd/yspm
    |
    v
manager
    |
    +---- repo
    |
    +---- store
    |
    +---- config
    |
    +---- model
```

## CLI

The executable entry point lives in:

```text
cmd/yspm
```

It handles user-facing command dispatch.

## Manager

The manager layer coordinates package-management operations:

* Search
* Install
* Remove
* Upgrade
* List
* Package information

## Repository

The repository layer handles:

* Loading package metadata
* Refreshing repository data
* Looking up packages
* Selecting the stable repository release

## Store

The store layer manages local state.

Typical paths:

```text
~/.cache/yspm/
~/.local/share/yspm/
~/.local/bin/
```

## Model

The model layer defines package metadata and related structures.

Keeping models separate from command handling makes the code easier to test and maintain.

## Installation flow

A simplified installation flow is:

```text
package request
      ↓
repository lookup
      ↓
dependency resolution
      ↓
cache / download
      ↓
SHA-256 verification
      ↓
temporary extraction
      ↓
installation
      ↓
database update
```

The design intentionally separates these stages so a failed download or integrity check does not immediately become an installed package.

---

## `Development.md`

# Development

## Source tree

The current project is organized approximately as:

```text
yspm/
├── cmd/
│   └── yspm/
│       └── main.go
├── internal/
│   ├── config/
│   ├── manager/
│   ├── model/
│   ├── repo/
│   └── store/
├── repo/
│   └── releases/
│       └── 1/
│           └── index.json
├── go.mod
├── README.md
└── .gitignore
```

## Build

```bash
go build -o yspm ./cmd/yspm
```

## Tests

Run the complete test suite:

```bash
go test ./...
```

## Static analysis

```bash
go vet ./...
```

## Local repository

Use a local repository index while developing:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

## Development principles

The project favors:

* Small components
* Clear errors
* Standard-library solutions where practical
* Explicit security checks
* Tests around package-management behavior
* Minimal unnecessary complexity

The goal is not to reproduce the full complexity of a distribution package manager.

The goal is to build a small package manager that is understandable, usable, and extensible.

## References

The project was informed by studying package-management concepts, documentation, and source code from established projects, including:

* Go documentation
* Debian APT documentation and source
* Fedora Packaging Guidelines
* DNF source
* Arch Linux pacman documentation

These references are used for learning and architectural inspiration.

yspm is an independent implementation and does not copy their source code.
