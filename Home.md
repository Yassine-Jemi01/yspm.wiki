# yspm Wiki

![Go](https://upload.wikimedia.org/wikipedia/commons/0/05/Go_Logo_Blue.svg)

![Tux](https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg)

## Overview

**yspm** is a Linux system package manager written in Go.

It is designed for stable-release Linux distributions and focuses on:

* dependency-aware package installation
* native system packages
* ABI-aware dependency resolution
* shared-library dependencies
* safe filesystem transactions
* package ownership tracking
* configuration file handling
* lifecycle hooks
* service integration
* repository metadata and signing
* stable release management
* vulnerability metadata
* multi-architecture package selection
* optional Btrfs system snapshots

yspm is intended to provide a simpler package-management model while still supporting real system packages and shared libraries.

---

## Current Status

The latest tagged application release is:

```text
v0.2.0
```

The `main` branch now contains the newer system-package-manager milestone.

This milestone is still development software and should not yet be considered a complete production replacement for mature Linux package managers.

---

# Commands

## Package management

```bash
yspm install <package>...
yspm remove <package>...
yspm autoremove
yspm search <query>
yspm info <package>
yspm list
yspm list --upgradable
yspm list --explicit
yspm depends <package>
yspm why <package>
yspm explain <package>
```

Install several packages in one transaction:

```bash
sudo yspm install firefox gcc vscode
```

Remove several packages:

```bash
sudo yspm remove firefox vscode
```

Remove automatically installed packages that are no longer required:

```bash
sudo yspm autoremove
```

---

## Repository and upgrades

Refresh repository metadata:

```bash
sudo yspm update
```

Upgrade packages inside the current stable release:

```bash
sudo yspm upgrade
```

Show the installed stable release:

```bash
yspm release
```

Move explicitly to another stable release:

```bash
sudo yspm release upgrade 2
```

The normal `upgrade` operation does not automatically switch release branches.

---

## System and user mode

System mode is the default.

```bash
sudo yspm install firefox
```

System packages use FHS-style locations relative to the selected root.

Typical locations include:

```text
/usr
/etc
/var
/usr/local/bin
/usr/share/applications
/var/lib/yspm
/var/cache/yspm
```

Per-user installation is explicit:

```bash
yspm install firefox --user
```

User mode keeps package state and files inside the user's home environment.

---

# Native Package Format

Native system packages use the:

```text
.yspkg
```

format.

A package is a gzip-compressed tar archive.

Example structure:

```text
hello-1.0.0-x86_64.yspkg
├── metadata.json
├── scripts/
│   ├── preinstall
│   ├── postinstall
│   ├── preremove
│   └── postremove
└── root/
    ├── usr/
    ├── etc/
    ├── var/
    └── ...
```

The `root/` directory represents the filesystem tree that will be installed relative to the selected system root.

---

## Building a Native Package

A native package can be built with:

```bash
yspm build \
  --root ./root \
  --output ./hello-1.0.0-x86_64.yspkg \
  --name hello \
  --version 1.0.0 \
  --description "Example package" \
  --abi yspm-abi-1 \
  --arch x86_64 \
  --license GPL-3.0
```

Optional lifecycle scripts can be supplied with:

```bash
--scripts ./scripts
```

The script directory may contain:

```text
preinstall
postinstall
preremove
postremove
```

---

# Installing Local Native Packages

A `.yspkg` package can be installed directly:

```bash
sudo yspm install ./hello-1.0.0-x86_64.yspkg
```

The package is processed through the normal dependency and transaction system.

---

# Package Metadata

Native packages can describe:

```text
name
version
revision
description
license
OS
architecture
ABI
dependencies
conflicts
provides
replaces
recommends
suggests
shared_provides
shared_requires
config_files
services
triggers
vulnerabilities
files
```

This allows yspm to treat a native package as a real system component instead of simply extracting an application archive.

---

# Dependency Resolution

yspm supports dependency expressions with version constraints.

Examples include:

```text
libfoo
libfoo >= 2.0
libfoo < 3.0
foo | bar
```

Dependencies can also use:

```text
provides
replaces
conflicts
recommends
suggests
```

The resolver calculates the package transaction before modifying installed state.

---

# Shared Libraries and ABI

Native packages can declare shared-library requirements:

```text
shared_requires:
  - libssl.so.3
```

and shared-library providers:

```text
shared_provides:
  - libssl.so.3
```

When available, `yspm build` can inspect ELF binaries using `readelf` and discover:

* `NEEDED` shared libraries
* `SONAME` providers

Shared-library requirements are resolved as part of dependency resolution.

This model is intended to allow packages to use system libraries instead of bundling private copies of every dependency.

---

## ABI Compatibility

Repositories can define a distribution ABI:

```text
yspm-abi-1
```

Native packages can declare the ABI they were built for.

A package whose ABI does not match the repository ABI is rejected.

This gives a stable release a defined compatibility boundary.

For example:

```text
Release 1
ABI: yspm-abi-1

Release 2
ABI: yspm-abi-2
```

A release migration can therefore change the system ABI explicitly rather than silently mixing incompatible packages.

---

# Package Ownership

Installed native packages maintain file ownership information.

This allows yspm to determine:

* which package owns a file
* which package owns a directory entry
* whether a file would conflict with another package
* which files should be removed during uninstall

Existing unowned files are protected from accidental replacement where appropriate.

---

# Configuration Files

Packages can declare configuration files:

```text
config_files:
  - /etc/example/example.conf
```

During an upgrade:

### Configuration unchanged by the user

The package can replace it with the new version.

### Configuration modified by the user

The existing configuration is preserved.

The new package version is stored as:

```text
example.conf.yspm-dist
```

During removal, modified configuration can also be preserved as:

```text
example.conf.yspm-save
```

This prevents package upgrades and removals from silently destroying local configuration.

---

# Lifecycle Hooks

Native packages may contain:

```text
preinstall
postinstall
preremove
postremove
```

Hooks receive:

```text
YSPM_ROOT
YSPM_PACKAGE
YSPM_VERSION
```

Hooks are trusted executable package code.

They should therefore only be accepted from trusted package sources.

---

# Services

Packages can declare service metadata.

Example:

```json
{
  "services": [
    {
      "name": "example.service",
      "enable": true,
      "start": true
    }
  ]
}
```

yspm includes integration paths for:

```text
systemd
OpenRC
runit
HardcoreLinux initctl
```

Service behavior is dependent on the init system available on the target operating system.

---

# Package Triggers

Native packages may request known system metadata refresh operations.

Supported triggers include:

```text
ldconfig
desktop-database
font-cache
icon-cache
```

Unknown triggers are rejected.

Examples:

* `ldconfig` for shared-library cache updates
* `desktop-database` for desktop-entry metadata
* `font-cache` for font metadata
* `icon-cache` for icon metadata

---

# Transactions

Package changes are executed as transactions.

The normal flow is:

```text
resolve
   ↓
download
   ↓
verify
   ↓
stage
   ↓
validate
   ↓
preinstall
   ↓
commit
   ↓
postinstall
   ↓
services
   ↓
triggers
   ↓
database
```

The transaction system is designed to reduce the chance of leaving the filesystem and package database in conflicting states.

---

## Transaction Safety

yspm tracks:

* package state
* file ownership
* manifests
* configuration hashes
* package ABI
* services
* lifecycle hooks
* transaction history

Transactions use a package-state lock so concurrent state-changing operations cannot modify the database at the same time.

If a filesystem commit fails, yspm attempts to roll back the changes made by that transaction.

---

# Background Transactions

Long-running operations can run in the background:

```bash
sudo yspm install firefox --background
```

Upgrade in the background:

```bash
sudo yspm upgrade --background
```

Transactions receive an ID.

Inspect a transaction with:

```bash
yspm transaction <id>
```

---

# Security

Packages use SHA-256 verification.

Package archives are verified before installation and cached files can be revalidated.

Repository metadata can also use detached Ed25519 signatures.

Require repository signatures:

```bash
YSPM_REQUIRE_SIGNATURES=1
```

Configure the detached signature:

```bash
YSPM_REPOSITORY_SIGNATURE=https://repo.example/index.json.sig
```

Configure the public key:

```bash
YSPM_REPOSITORY_PUBLIC_KEY=<public-key>
```

---

# Repository Management

A repository index can be generated from `.yspkg` packages.

Example:

```bash
yspm repo index \
  --dir ./packages \
  --output ./releases/1/index.json \
  --base-url https://repo.example/yspm/releases/1 \
  --release 1 \
  --abi yspm-abi-1
```

The repository can then be signed:

```bash
yspm keygen repo.pub repo.key
yspm repo sign index.json repo.key index.json.sig
```

A repository can be organized by stable release:

```text
repo/
└── releases/
    ├── 1/
    │   ├── index.json
    │   └── packages/
    └── 2/
        ├── index.json
        └── packages/
```

---

# Stable Release Model

yspm separates the application version from the distribution repository release.

For example:

```text
yspm application: v0.2.0
repository release: 1
ABI: yspm-abi-1
```

Normal upgrades stay inside the current release.

```bash
sudo yspm upgrade
```

Switching releases is explicit:

```bash
sudo yspm release upgrade 2
```

The target repository must provide compatible release metadata and ABI information.

This model is intended for stable-release distributions rather than an always-changing rolling repository.

---

# Multi-Architecture

Packages use normalized architecture names:

```text
x86_64
aarch64
i386
armv7
```

A target architecture can be selected with:

```bash
sudo yspm install package --arch aarch64
```

The default architecture is determined by the running environment unless another target is selected.

Foreign architectures can be configured with:

```text
YSPM_FOREIGN_ARCHS
```

This provides the foundation for multi-architecture repositories and package selection.

---

# Vulnerability Metadata

Package metadata can contain vulnerability records.

Example:

```json
{
  "id": "CVE-YYYY-NNNN",
  "severity": "high",
  "fixed_version": "2.0.0",
  "url": "https://example.org/advisory"
}
```

Run an audit with:

```bash
yspm audit
```

The audit compares installed package versions against the vulnerability metadata available from the configured repository.

It is metadata-driven and does not claim that the repository contains every vulnerability published upstream.

---

# System Snapshots

On Btrfs systems, yspm can create read-only system snapshots.

Create a snapshot:

```bash
sudo yspm snapshot create
```

List snapshots:

```bash
sudo yspm snapshot list
```

Restore a snapshot:

```bash
sudo yspm snapshot restore <id>
```

Automatic pre-transaction snapshots can be requested with:

```bash
sudo yspm install gcc --snapshot
```

or:

```bash
sudo yspm upgrade --snapshot
```

Live restoration of `/` is intentionally refused.

Restoring a root filesystem snapshot must be performed from a prepared rescue environment or another unmounted target.

---

# Environment Variables

yspm supports environment variables for custom roots and repositories.

```text
YSPM_ROOT
YSPM_REPOSITORY
YSPM_RELEASE_REPOSITORY_TEMPLATE
YSPM_DATA_DIR
YSPM_CACHE_DIR
YSPM_BIN_DIR
YSPM_APPLICATIONS_DIR
YSPM_REQUIRE_SIGNATURES
YSPM_REPOSITORY_SIGNATURE
YSPM_REPOSITORY_PUBLIC_KEY
YSPM_FOREIGN_ARCHS
YSPM_SNAPSHOT_ROOT
YSPM_SNAPSHOT_DIR
```

An alternate root is useful for chroot and testing environments:

```bash
YSPM_ROOT=/tmp/yspm-root
```

---

# Legacy Package Compatibility

The existing repository contains older package types such as:

```text
tar.gz
tar.xz
ZIP
AppImage
```

The current implementation keeps a legacy integration path while native `.yspkg` packages are introduced.

Native `.yspkg` packages are the intended format for real system-package integration.

---

# Maintenance Commands

Check package database consistency:

```bash
yspm check
```

Clean cached archives:

```bash
sudo yspm clean
```

Show transaction history:

```bash
yspm history
```

Inspect a transaction:

```bash
yspm transaction <id>
```

---

# Architecture

The project is organized around several core components:

```text
cmd/yspm
    ↓
manager
    ├── dependency resolution
    ├── transactions
    ├── package installation
    ├── package removal
    ├── services
    ├── snapshots
    └── local packages

repo
    ├── repository indexes
    ├── native package format
    └── repository metadata

store
    ├── installed package database
    ├── file ownership
    ├── transaction state
    └── snapshots

model
    └── package and metadata structures
```

See:

[[Architecture Documentation](https://chatgpt.com/c/ARCHITECTURE.md)](./ARCHITECTURE.md)

and:

[[Native System Packages](https://chatgpt.com/c/SYSTEM_PACKAGES.md)](./SYSTEM_PACKAGES.md)

---

# Development

Run the test suite:

```bash
go test ./...
```

Build the command:

```bash
go build ./cmd/yspm
```

The repository also includes GitHub Actions for automated Go tests and builds.

---

# Design Goals

The long-term design of yspm is based around:

```text
stable releases
        ↓
native packages
        ↓
shared libraries
        ↓
ABI compatibility
        ↓
safe transactions
        ↓
repository ecosystem
```

The goal is to support real operating-system packages without requiring every application to carry its own complete dependency stack.

---

# References

* [[Go Documentation](https://go.dev/doc/)](https://go.dev/doc/)
* [[Debian Reference — Package Management](https://www.debian.org/doc/manuals/debian-reference/ch02)](https://www.debian.org/doc/manuals/debian-reference/ch02)
* [[Debian Package Basics](https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html)](https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html)
* [[Debian Dependency Hell](https://wiki.debian.org/DependencyHell)](https://wiki.debian.org/DependencyHell)
* [[Fedora Packaging Guidelines](https://docs.fedoraproject.org/en-US/packaging-guidelines/)](https://docs.fedoraproject.org/en-US/packaging-guidelines/)
* [[DNF5](https://github.com/rpm-software-management/dnf5)](https://github.com/rpm-software-management/dnf5)

---

# Image Sources

* Go logo: [[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Go_Logo_Blue.svg)](https://commons.wikimedia.org/wiki/File:Go_Logo_Blue.svg)
* Tux: [[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tux.svg)](https://commons.wikimedia.org/wiki/File:Tux.svg)