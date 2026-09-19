<html><head></head><body><h1>yspm</h1><p><strong>A small Linux package manager written in Go.</strong></p><p><strong>Current version:</strong> <code inline="">v0.2.0</code><br><strong>Release:</strong> Second release<br><strong>Platform:</strong> Linux x86_64<br><strong>License:</strong> GNU GPL v3.0</p><p><img src="https://fedorabr.org/uploads/editor/0j/mla8q3p1r6hd.jpg" alt="Fedora package management"></p><p><em>Real Fedora DNF package-management output used as contextual imagery. This is not a yspm screenshot.</em></p><hr><h2>Table of Contents</h2><ul><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#goals">Goals</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#project-status">Project Status</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#installation">Installation</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#first-use">First Use</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#commands">Commands</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#package-format">Package Format</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#package-types">Package Types</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#versions">Versions</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#dependencies">Dependencies</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#repository">Repository</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#stable-release-model">Stable Release Model</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#external-upstream-packages">External Upstream Packages</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#security">Security</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#security-limitations">Security Limitations</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#architecture">Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#transaction-flow">Transaction Flow</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#background-transactions">Background Transactions</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#local-repository-testing">Local Repository Testing</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#development">Development</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#troubleshooting">Troubleshooting</a></p></li><li><p><a href="https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#references">References</a></p></li></ul><hr><h1>Goals</h1><p>yspm is designed around a few practical goals:</p><ul><li><p>A small and predictable CLI</p></li><li><p>Dependency-aware package installation</p></li><li><p>Multi-package transactions</p></li><li><p>Stable numbered repository releases</p></li><li><p>Version constraints</p></li><li><p>Package conflict detection</p></li><li><p>File ownership tracking</p></li><li><p>SHA-256 verification</p></li><li><p>Local package caching</p></li><li><p>Safe staging and rollback</p></li><li><p>Explicit and automatic package tracking</p></li><li><p>Background package operations</p></li><li><p>A simple Go codebase</p></li><li><p>Clear separation between repository metadata and installed package state</p></li></ul><p>The goal is not to reproduce every feature of a mature distribution package manager immediately.</p><p>The goal is to build a package manager that is understandable, usable, and extensible enough to become a foundation for a future Linux distribution.</p><hr><h1>Project Status</h1><p><code inline="">v0.2.0</code> is the second release of yspm.</p><p>The first release established the basic repository and package-management workflow.</p><p><code inline="">v0.2.0</code> expands that foundation with:</p><ul><li><p>Dependency resolution</p></li><li><p>Version constraints</p></li><li><p>Alternative dependencies</p></li><li><p>Multi-package transactions</p></li><li><p>Parallel downloads</p></li><li><p>Package caching</p></li><li><p>SHA-256 verification</p></li><li><p>Transaction locking</p></li><li><p>Staging</p></li><li><p>Rollback handling</p></li><li><p>File ownership tracking</p></li><li><p>Conflict detection</p></li><li><p>Explicit/automatic installation tracking</p></li><li><p><code inline="">autoremove</code></p></li><li><p>Dependency inspection</p></li><li><p>Background transactions</p></li><li><p>Transaction history</p></li><li><p>Upgrade detection</p></li><li><p>Stable-release protection</p></li><li><p>Local consistency checks</p></li><li><p>Optional Ed25519 repository signature verification</p></li><li><p>Executable integration</p></li><li><p>Desktop application integration</p></li></ul><p>Repository administration and package building remain separate concerns.</p><hr><h1>Installation</h1><h2>Requirements</h2><ul><li><p>Linux</p></li><li><p>x86_64</p></li><li><p>Go 1.23 or newer when building from source</p></li></ul><h2>Build from Source</h2><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/Yassine-Jemi01/yspm.git
cd yspm
</code></pre><p>Build:</p><pre><code class="language-bash">go build -o yspm ./cmd/yspm
</code></pre><p>Run:</p><pre><code class="language-bash">./yspm --help
</code></pre><h2>User-Local Installation</h2><p>Install the executable:</p><pre><code class="language-bash">mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
</code></pre><p>Make sure <code inline="">~/.local/bin</code> is in <code inline="">PATH</code>.</p><p>Check:</p><pre><code class="language-bash">echo "$PATH"
</code></pre><p>Then:</p><pre><code class="language-bash">yspm --help
</code></pre><hr><h1>First Use</h1><p>Refresh repository metadata:</p><pre><code class="language-bash">yspm update
</code></pre><p>Search for packages:</p><pre><code class="language-bash">yspm search firefox
</code></pre><p>Inspect a package:</p><pre><code class="language-bash">yspm info firefox
</code></pre><p>Install a package:</p><pre><code class="language-bash">yspm install firefox
</code></pre><p>Install several packages together:</p><pre><code class="language-bash">yspm install firefox brave git vscode
</code></pre><p>List installed packages:</p><pre><code class="language-bash">yspm list
</code></pre><p>Check available upgrades:</p><pre><code class="language-bash">yspm list --upgradable
</code></pre><p>Upgrade packages:</p><pre><code class="language-bash">yspm upgrade
</code></pre><p>Remove a package:</p><pre><code class="language-bash">yspm remove firefox
</code></pre><hr><h1>Commands</h1><h2><code inline="">update</code></h2><p>Refresh repository metadata:</p><pre><code class="language-bash">yspm update
</code></pre><p><code inline="">update</code> refreshes the currently selected stable repository.</p><p>It does not install or upgrade packages by itself.</p><hr><h2><code inline="">search</code></h2><p>Search package names and descriptions:</p><pre><code class="language-bash">yspm search firefox
yspm search browser
yspm search editor
</code></pre><p>The search operates on repository metadata.</p><hr><h2><code inline="">info</code></h2><p>Display package metadata:</p><pre><code class="language-bash">yspm info firefox
</code></pre><p>Information can include:</p><ul><li><p>Name</p></li><li><p>Version</p></li><li><p>Revision</p></li><li><p>Description</p></li><li><p>Architecture</p></li><li><p>Package type</p></li><li><p>License</p></li><li><p>Dependencies</p></li><li><p>Recommends</p></li><li><p>Suggests</p></li><li><p>Conflicts</p></li><li><p>Provides</p></li><li><p>Replaces</p></li><li><p>Size</p></li><li><p>SHA-256 checksum</p></li><li><p>Homepage</p></li><li><p>Download URL</p></li></ul><hr><h2><code inline="">install</code></h2><p>Install one or more packages:</p><pre><code class="language-bash">yspm install firefox
</code></pre><p>Multiple packages can be resolved as one transaction:</p><pre><code class="language-bash">yspm install firefox brave git vscode
</code></pre><p>The general installation process is:</p><pre><code class="language-text">repository lookup
        ↓
dependency resolution
        ↓
transaction plan
        ↓
parallel downloads
        ↓
SHA-256 verification
        ↓
staging
        ↓
conflict validation
        ↓
commit
        ↓
database update
</code></pre><hr><h2><code inline="">remove</code></h2><p>Remove installed packages:</p><pre><code class="language-bash">yspm remove firefox
</code></pre><p>Multiple packages can be specified:</p><pre><code class="language-bash">yspm remove firefox brave
</code></pre><p>yspm checks installed dependencies before removal so a package cannot be removed while another installed package still requires it.</p><hr><h2><code inline="">autoremove</code></h2><p>Remove automatically installed packages that are no longer required:</p><pre><code class="language-bash">yspm autoremove
</code></pre><p>Packages explicitly requested by the user are protected from automatic removal.</p><hr><h2><code inline="">list</code></h2><p>List installed packages:</p><pre><code class="language-bash">yspm list
</code></pre><p>Show only packages with available upgrades:</p><pre><code class="language-bash">yspm list --upgradable
</code></pre><p>Show explicitly installed packages:</p><pre><code class="language-bash">yspm list --explicit
</code></pre><hr><h2><code inline="">depends</code></h2><p>Show the dependency tree:</p><pre><code class="language-bash">yspm depends firefox
</code></pre><hr><h2><code inline="">why</code></h2><p>Explain why an installed package is required:</p><pre><code class="language-bash">yspm why ripgrep
</code></pre><p>This is especially useful for automatically installed dependencies.</p><hr><h2><code inline="">explain</code></h2><p>Explain dependency metadata and resolution:</p><pre><code class="language-bash">yspm explain firefox
</code></pre><hr><h2><code inline="">upgrade</code></h2><p>Upgrade packages within the current stable repository release:</p><pre><code class="language-bash">yspm upgrade
</code></pre><p>The operation does not silently switch the system to another repository release.</p><hr><h2><code inline="">clean</code></h2><p>Remove cached package archives:</p><pre><code class="language-bash">yspm clean
</code></pre><hr><h2><code inline="">check</code></h2><p>Check installed package state:</p><pre><code class="language-bash">yspm check
</code></pre><p>The check can detect missing installation directories, missing owned files, and missing executable links.</p><hr><h2><code inline="">history</code></h2><p>Show transaction history:</p><pre><code class="language-bash">yspm history
</code></pre><hr><h2><code inline="">transaction</code></h2><p>Inspect a transaction by ID:</p><pre><code class="language-bash">yspm transaction &lt;id&gt;
</code></pre><hr><h2><code inline="">release</code></h2><p>Show the selected stable repository release:</p><pre><code class="language-bash">yspm release
</code></pre><hr><h1>Package Format</h1><p>Repository metadata is separated from package contents.</p><p>The repository index provides the information required to search, inspect, resolve, download, and verify packages.</p><p>A package entry can contain fields such as:</p><pre><code class="language-json">{
  "name": "ripgrep",
  "version": "15.2.0",
  "revision": 1,
  "description": "Line-oriented search tool",
  "os": "linux",
  "architecture": "x86_64",
  "kind": "binary",
  "format": "tar.gz",
  "license": "MIT OR Unlicense",
  "size": 1234567,
  "url": "packages/ripgrep/ripgrep-15.2.0.tar.gz",
  "sha256": "64-character-hex-string",
  "dependencies": [],
  "recommends": [],
  "suggests": [],
  "conflicts": [],
  "provides": [],
  "replaces": [],
  "entry": "ripgrep",
  "command": "rg",
  "desktop": false,
  "homepage": "https://example.org"
}
</code></pre><h2>Metadata</h2><p>Supported package metadata includes:</p>
Field | Description
-- | --
name | Package name
version | Package version
revision | Repository/package revision
description | Package description
os | Target operating system
architecture | Target CPU architecture
kind | Package type
format | Archive format
license | Software license
maintainer | Package maintainer
size | Package size
url | Package download location
sha256 | Expected SHA-256 checksum
dependencies | Required dependencies
recommends | Recommended packages
suggests | Suggested packages
conflicts | Conflicting packages
provides | Virtual capabilities provided
replaces | Packages that may be replaced
entry | Executable entry
command | Command name
desktop | Whether desktop integration is used
desktop_name | Desktop application name
categories | Desktop categories
homepage | Project homepage

<hr><h1>Package Types</h1><h2><code inline="">binary</code></h2><p>Command-line software distributed as an archive.</p><p>Examples:</p><pre><code class="language-text">ripgrep
fzf
fd
bat
eza
curl
wget
</code></pre><hr><h2><code inline="">app</code></h2><p>Graphical applications distributed using an upstream archive.</p><p>Examples can include:</p><pre><code class="language-text">Firefox
Brave
Visual Studio Code
</code></pre><hr><h2><code inline="">appimage</code></h2><p>Applications distributed as a single AppImage:</p><pre><code class="language-text">Obsidian
</code></pre><hr><h2><code inline="">meta</code></h2><p>A meta package contains no application payload.</p><p>It only declares dependencies.</p><p>Example:</p><pre><code class="language-json">{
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
</code></pre><p>Meta packages can be used to define useful groups of software.</p><hr><h2><code inline="">system</code></h2><p><code inline="">system</code> is reserved for future native distribution packages.</p><p>The long-term purpose is to allow yspm to manage packages built against the distribution's own shared libraries and stable ABI.</p><hr><h1>Versions</h1><p>Package versions are explicit.</p><p>Example:</p><pre><code class="language-text">ripgrep 15.2.0
ripgrep 15.2.1
ripgrep 15.3.0
</code></pre><p>A package can also have a repository revision:</p><pre><code class="language-text">version: 1.2.3
revision: 2
</code></pre><p>This allows a distribution to rebuild or patch the same upstream version without pretending that the upstream project released a new version.</p><p>The repository maintainer controls which versions and revisions belong to each stable release.</p><hr><h1>Dependencies</h1><p>Dependencies are resolved before an installation transaction modifies package state.</p><p>Simple dependency:</p><pre><code class="language-text">ripgrep
</code></pre><p>Version constraints:</p><pre><code class="language-text">openssl&gt;=3.0
foo=1.2
lib&lt;2.0
foo&lt;=1.9
foo!=1.5
</code></pre><p>Alternative dependencies:</p><pre><code class="language-text">editor|editor-bin
</code></pre><p>Package relationships can also declare:</p><pre><code class="language-text">Conflicts
Provides
Replaces
Recommends
Suggests
</code></pre><p>The dependency graph is resolved recursively.</p><p>Example:</p><pre><code class="language-text">A
└── B
    └── C
</code></pre><p>Circular dependency graphs are rejected when they cannot be resolved safely.</p><p>Before installation, yspm attempts to produce a complete transaction plan rather than changing installed state package by package.</p><hr><h1>Repository</h1><p>yspm uses numbered stable repository releases.</p><p>The repository can be organized as:</p><pre><code class="language-text">repo/
└── releases/
    ├── 1/
    │   └── index.json
    └── 2/
        └── index.json
</code></pre><p>The current official repository uses <strong>release 1</strong>.</p><p>The yspm application version and repository release are separate concepts:</p><pre><code class="language-text">yspm application:   v0.2.0
repository release: 1
</code></pre><hr><h2><code inline="">index.json</code></h2><p>The repository index contains the package catalog for a release.</p><p>It provides metadata required for commands such as:</p><pre><code class="language-bash">yspm search firefox
yspm info firefox
</code></pre><p>without downloading package archives.</p><hr><h1>Stable Release Model</h1><p>yspm follows a <strong>stable-release model</strong> rather than a rolling-release model.</p><p>Repository releases are numbered:</p><pre><code class="language-text">Release 1
Release 2
Release 3
</code></pre><p>A system remains attached to its selected release.</p><p>For example:</p><pre><code class="language-text">Release 1
</code></pre><p>Running:</p><pre><code class="language-bash">yspm update
</code></pre><p>refreshes metadata for Release 1.</p><p>Running:</p><pre><code class="language-bash">yspm upgrade
</code></pre><p>updates packages available inside Release 1.</p><p>The system does not silently change:</p><pre><code class="language-text">Release 1 → Release 2
</code></pre><p>A future release migration can be introduced as an explicit operation.</p><hr><h2>Package Updates Inside a Release</h2><p>Packages can receive updates while remaining inside the same stable release.</p><p>Example:</p><pre><code class="language-text">Release 1

ripgrep 15.2.0
     ↓
ripgrep 15.2.1
     ↓
ripgrep 15.3.0
</code></pre><p>The repository maintainer decides which package versions and revisions enter the stable release.</p><hr><h1>External Upstream Packages</h1><p>Large applications can reference official upstream download locations rather than storing package archives directly inside the repository.</p><p>Example:</p><pre><code class="language-json">{
  "name": "example-app",
  "version": "1.0.0",
  "url": "https://example.org/releases/example.tar.gz"
}
</code></pre><p>This keeps repository metadata small while allowing yspm to manage:</p><ul><li><p>package identity</p></li><li><p>version information</p></li><li><p>dependency metadata</p></li><li><p>download locations</p></li><li><p>checksums</p></li><li><p>installation state</p></li></ul><p>External downloads are still expected to be verified against repository metadata.</p><hr><h1>Security</h1><p>Package managers handle software downloaded from external sources, so package integrity and transaction safety are important parts of yspm.</p><h2>SHA-256 Verification</h2><p>Every installable non-meta package is expected to provide a valid SHA-256 checksum.</p><p>The process is:</p><pre><code class="language-text">download
   ↓
calculate SHA-256
   ↓
compare against metadata
   ↓
match?
 ┌─┴────────────┐
yes             no
 ↓               ↓
continue        reject
</code></pre><p>A checksum mismatch stops the installation.</p><hr><h2>Cache Verification</h2><p>Cached package archives are not automatically trusted.</p><p>Before reuse, yspm can verify the cached archive against its expected checksum.</p><p>An invalid cached archive is discarded and downloaded again.</p><hr><h2>Archive Safety</h2><p>Archive paths are validated before files are extracted.</p><p>Paths attempting to escape the intended staging directory are rejected.</p><p>For example:</p><pre><code class="language-text">../../etc/passwd
</code></pre><p>must not be able to write outside the package's extraction area.</p><hr><h2>File Conflict Detection</h2><p>The package database tracks file ownership.</p><p>If one installed package owns a path and another package attempts to claim it without an explicit replacement relationship, the transaction is rejected.</p><hr><h2>Transaction Locking</h2><p>Only one transaction can modify package state at a time.</p><p>This prevents concurrent package operations from corrupting the local package database.</p><hr><h2>Repository Signatures</h2><p>yspm supports optional detached Ed25519 verification for repository metadata.</p><p>Configuration:</p><pre><code class="language-text">YSPM_REQUIRE_SIGNATURES=1
YSPM_REPOSITORY_SIGNATURE=&lt;signature URL or path&gt;
YSPM_REPOSITORY_PUBLIC_KEY=&lt;hex or base64 Ed25519 public key&gt;
</code></pre><p>SHA-256 verifies package content integrity.</p><p>Ed25519 signatures can additionally authenticate repository metadata when the trusted public key is known.</p><hr><h1>Security Limitations</h1><p><code inline="">v0.2.0</code> does not yet implement every feature expected from a production distribution repository.</p><p>Areas that remain future work include:</p><ul><li><p>Mandatory repository signatures by default</p></li><li><p>Per-package cryptographic signatures</p></li><li><p>TUF-style metadata</p></li><li><p>Transparency logs</p></li><li><p>Key rotation and revocation infrastructure</p></li><li><p>Reproducible-build verification</p></li><li><p>Sandboxed package installation</p></li><li><p>Full native system package handling</p></li></ul><p>SHA-256 alone does not prove the identity of the publisher.</p><p>The project documents these limitations explicitly rather than treating checksum verification as a complete trust model.</p><hr><h1>Architecture</h1><p>The current project is divided into small internal components:</p><pre><code class="language-text">cmd/yspm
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
</code></pre><h2>CLI</h2><p>The executable entry point is:</p><pre><code class="language-text">cmd/yspm/main.go
</code></pre><p>The CLI handles:</p><ul><li><p>command dispatch</p></li><li><p>arguments</p></li><li><p>command flags</p></li><li><p>user-facing output</p></li></ul><p>Package-management logic is delegated to the manager.</p><hr><h2>Manager</h2><p>The manager coordinates:</p><ul><li><p>repository access</p></li><li><p>dependency resolution</p></li><li><p>installs</p></li><li><p>removals</p></li><li><p>upgrades</p></li><li><p>package searches</p></li><li><p>package information</p></li><li><p>transactions</p></li><li><p>background operations</p></li></ul><hr><h2>Repository</h2><p>The repository layer handles:</p><ul><li><p>repository index loading</p></li><li><p>metadata caching</p></li><li><p>package lookup support</p></li><li><p>downloads</p></li><li><p>SHA-256 verification</p></li><li><p>archive extraction</p></li><li><p>executable discovery</p></li><li><p>archive path safety</p></li><li><p>stable repository validation</p></li></ul><p>Current repository code lives under:</p><pre><code class="language-text">internal/repo/
</code></pre><hr><h2>Store</h2><p>The store manages local package state.</p><p>It records information such as:</p><pre><code class="language-text">stable release
installed packages
versions
revisions
dependencies
install reason
owned files
checksums
installation timestamps
transaction history
</code></pre><p>The current database format is JSON so the state remains easy to inspect while the project is still small.</p><hr><h2>Config</h2><p>The configuration layer handles:</p><ul><li><p>repository selection</p></li><li><p>cache location</p></li><li><p>package database location</p></li><li><p>executable directory</p></li><li><p>desktop application directory</p></li><li><p>signature configuration</p></li></ul><p>Environment variables include:</p><pre><code class="language-text">YSPM_REPOSITORY
YSPM_DATA_DIR
YSPM_CACHE_DIR
YSPM_BIN_DIR
YSPM_APPLICATIONS_DIR
YSPM_REQUIRE_SIGNATURES
YSPM_REPOSITORY_SIGNATURE
YSPM_REPOSITORY_PUBLIC_KEY
</code></pre><hr><h2>Model</h2><p>The model package defines structures representing:</p><ul><li><p>packages</p></li><li><p>dependencies</p></li><li><p>repository indexes</p></li><li><p>installed packages</p></li><li><p>transactions</p></li></ul><hr><h1>Transaction Flow</h1><p>A package-changing transaction follows this general process:</p><pre><code class="language-text">requested packages
        ↓
dependency resolution
        ↓
transaction plan
        ↓
parallel downloads
        ↓
SHA-256 verification
        ↓
temporary staging
        ↓
file/conflict validation
        ↓
commit
        ↓
database update
</code></pre><p>The key design principle is:</p><p><strong>resolve and validate before mutation.</strong></p><p>The transaction engine also uses a state lock to prevent simultaneous package database modifications.</p><p>If a commit or database update fails, rollback logic restores changes made during the transaction.</p><hr><h1>Background Transactions</h1><p>Long-running operations can run in the background:</p><pre><code class="language-bash">yspm install firefox vscode --background
</code></pre><p>or:</p><pre><code class="language-bash">yspm upgrade --background
</code></pre><p>The command creates a transaction ID:</p><pre><code class="language-text">Transaction 9c1a2b3c4d5e started in background.
</code></pre><p>Inspect it:</p><pre><code class="language-bash">yspm transaction 9c1a2b3c4d5e
</code></pre><p>View transaction history:</p><pre><code class="language-bash">yspm history
</code></pre><p>Background workers use the same transaction engine as foreground operations.</p><hr><h1>Installation Paths</h1><p>Default user-local paths include:</p><pre><code class="language-text">~/.cache/yspm/
~/.local/share/yspm/
~/.local/bin/
~/.local/share/applications/
</code></pre><p>The cache contains repository metadata and downloaded packages.</p><p>The data directory contains package state and transaction information.</p><p>Executable links can be placed under:</p><pre><code class="language-text">~/.local/bin/
</code></pre><p>GUI applications can receive desktop integration under:</p><pre><code class="language-text">~/.local/share/applications/
</code></pre><hr><h1>Local Repository Testing</h1><p>For development, use a local repository index:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
</code></pre><p>Search it:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
</code></pre><p>Dedicated state directories can also be used to isolate tests:</p><pre><code class="language-text">YSPM_DATA_DIR
YSPM_CACHE_DIR
YSPM_BIN_DIR
YSPM_APPLICATIONS_DIR
</code></pre><p>This makes it possible to test yspm without modifying the normal host package state.</p><hr><h1>Development</h1><h2>Source Tree</h2><p>The current source tree is approximately:</p><pre><code class="language-text">yspm/
├── cmd/
│   └── yspm/
│       └── main.go
├── internal/
│   ├── config/
│   ├── manager/
│   │   ├── manager.go
│   │   ├── version.go
│   │   └── version_test.go
│   ├── model/
│   ├── repo/
│   │   ├── release.go
│   │   ├── repo.go
│   │   └── repo_test.go
│   └── store/
├── repo/
│   └── releases/
│       └── 1/
│           └── index.json
├── docs/
│   ├── ARCHITECTURE.md
│   └── WIKI.md
├── go.mod
├── README.md
└── LICENSE
</code></pre><hr><h2>Build</h2><pre><code class="language-bash">go build -o yspm ./cmd/yspm
</code></pre><hr><h2>Tests</h2><p>Run the test suite:</p><pre><code class="language-bash">go test ./...
</code></pre><hr><h2>Static Analysis</h2><p>Run:</p><pre><code class="language-bash">go vet ./...
</code></pre><hr><h2>Development Principles</h2><p>The project favors:</p><ul><li><p>Small components</p></li><li><p>Clear errors</p></li><li><p>Standard-library solutions where practical</p></li><li><p>Explicit security checks</p></li><li><p>Tests around package-management behavior</p></li><li><p>Predictable behavior</p></li><li><p>Minimal unnecessary complexity</p></li><li><p>Separation of concerns</p></li></ul><hr><h1>Troubleshooting</h1><h2><code inline="">yspm: command not found</code></h2><p>Make sure the executable is installed in a directory included in <code inline="">PATH</code>.</p><p>For a user-local installation:</p><pre><code class="language-bash">mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
</code></pre><p>Then check:</p><pre><code class="language-bash">echo "$PATH"
</code></pre><hr><h2>Package Not Found</h2><p>Refresh repository metadata:</p><pre><code class="language-bash">yspm update
</code></pre><p>Then search:</p><pre><code class="language-bash">yspm search &lt;package&gt;
</code></pre><p>The package may not exist in the currently selected repository release.</p><hr><h2>Repository Update Fails</h2><p>Check that the repository URL or local index is reachable.</p><p>For local development:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
</code></pre><hr><h2>SHA-256 Checksum Mismatch</h2><p>A checksum mismatch means the downloaded or cached package does not match repository metadata.</p><p>Do not bypass the verification.</p><p>Download the package again and verify that repository metadata is correct.</p><hr><h2>Dependency Resolution Fails</h2><p>Inspect the package:</p><pre><code class="language-bash">yspm explain &lt;package&gt;
</code></pre><p>Inspect dependencies:</p><pre><code class="language-bash">yspm depends &lt;package&gt;
</code></pre><p>Possible causes include:</p><ul><li><p>missing dependency</p></li><li><p>unsatisfied version constraint</p></li><li><p>dependency conflict</p></li><li><p>unsupported architecture</p></li><li><p>unsupported operating system</p></li></ul><hr><h2>Package Cannot Be Removed</h2><p>yspm may prevent removal because another installed package depends on it.</p><p>Check:</p><pre><code class="language-bash">yspm why &lt;package&gt;
</code></pre><hr><h2>Transaction Already Running</h2><p>If another transaction holds the package-state lock, wait for it to finish before starting another package-changing operation.</p><p>For a background operation:</p><pre><code class="language-bash">yspm history
</code></pre><p>and:</p><pre><code class="language-bash">yspm transaction &lt;id&gt;
</code></pre><hr><h1>References</h1><p>The project was informed by studying package-management concepts, documentation, and source code from established projects.</p><h3>Go</h3><ul><li><p><a href="https://go.dev/doc/">Go Documentation</a></p></li></ul><h3>Debian</h3><ul><li><p><a href="https://www.debian.org/doc/manuals/debian-reference/ch02">Debian Reference — Package Management</a></p></li><li><p><a href="https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html">Debian Package Basics</a></p></li><li><p><a href="https://wiki.debian.org/DependencyHell">Debian Dependency Hell</a></p></li></ul><h3>Fedora</h3><ul><li><p><a href="https://docs.fedoraproject.org/en-US/packaging-guidelines/">Fedora Packaging Guidelines</a></p></li></ul><h3>DNF</h3><ul><li><p><a href="https://github.com/rpm-software-management/dnf5">DNF5 source</a></p></li></ul><h3>Pacman</h3><ul><li><p><a href="https://man.archlinux.org/man/pacman.8">Pacman manual</a></p></li></ul><p>These references are used for learning and architectural inspiration.</p><p>yspm is an independent implementation and does not copy their source code.</p><hr><h1>Image Sources</h1><p>The images used on this page are real third-party assets:</p><ul><li><p><a href="https://commons.wikimedia.org/wiki/File:Go_Logo_Blue.svg">Go Logo — Wikimedia Commons</a></p></li><li><p><a href="https://commons.wikimedia.org/wiki/File:Tux.svg">Tux — Wikimedia Commons</a></p></li><li><p><a href="https://fedorabr.org/discussion/496/tutorial-atualizando-o-fedora-38-e-39-para-o-fedora-40">Fedora DNF example — Fedora Brasil</a></p></li></ul><p>The project does not claim ownership of these third-party images or trademarks.</p><hr><h1>License</h1><p>yspm is distributed under the <strong>GNU General Public License v3.0</strong>.</p><p>See the repository <code inline="">LICENSE</code> file for the complete license text.</p><hr><h1>Final Note</h1><p><code inline="">yspm</code> is intentionally small.</p><p>The project focuses on:</p><pre><code class="language-text">dependency handling
      +
safe transactions
      +
package state
      +
stable releases
      +
package integrity
</code></pre><p>The architecture is designed to grow toward a real distribution package manager without introducing complexity unless that complexity provides a clear package-management benefit.</p></body></html># yspm

<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Go_Logo_Blue.svg" alt="Go" width="220">

<img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" alt="Tux" width="180">

**A small Linux package manager written in Go.**

</div>

**Current version:** `v0.2.0`
**Release:** Second release
**Platform:** Linux x86_64
**License:** GNU GPL v3.0

![Fedora package management](https://fedorabr.org/uploads/editor/0j/mla8q3p1r6hd.jpg)

*Real Fedora DNF package-management output used as contextual imagery. This is not a yspm screenshot.*

---

## Table of Contents

* [[Goals](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#goals)](#goals)
* [[Project Status](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#project-status)](#project-status)
* [[Installation](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#installation)](#installation)
* [[First Use](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#first-use)](#first-use)
* [[Commands](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#commands)](#commands)
* [[Package Format](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#package-format)](#package-format)
* [[Package Types](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#package-types)](#package-types)
* [[Versions](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#versions)](#versions)
* [[Dependencies](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#dependencies)](#dependencies)
* [[Repository](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#repository)](#repository)
* [[Stable Release Model](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#stable-release-model)](#stable-release-model)
* [[External Upstream Packages](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#external-upstream-packages)](#external-upstream-packages)
* [[Security](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#security)](#security)
* [[Security Limitations](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#security-limitations)](#security-limitations)
* [[Architecture](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#architecture)](#architecture)
* [[Transaction Flow](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#transaction-flow)](#transaction-flow)
* [[Background Transactions](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#background-transactions)](#background-transactions)
* [[Local Repository Testing](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#local-repository-testing)](#local-repository-testing)
* [[Development](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#development)](#development)
* [[Troubleshooting](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#troubleshooting)](#troubleshooting)
* [[References](https://chatgpt.com/c/6aad7668-46e8-83ea-a230-563e5543a0ef#references)](#references)

---

# Goals

yspm is designed around a few practical goals:

* A small and predictable CLI
* Dependency-aware package installation
* Multi-package transactions
* Stable numbered repository releases
* Version constraints
* Package conflict detection
* File ownership tracking
* SHA-256 verification
* Local package caching
* Safe staging and rollback
* Explicit and automatic package tracking
* Background package operations
* A simple Go codebase
* Clear separation between repository metadata and installed package state

The goal is not to reproduce every feature of a mature distribution package manager immediately.

The goal is to build a package manager that is understandable, usable, and extensible enough to become a foundation for a future Linux distribution.

---

# Project Status

`v0.2.0` is the second release of yspm.

The first release established the basic repository and package-management workflow.

`v0.2.0` expands that foundation with:

* Dependency resolution
* Version constraints
* Alternative dependencies
* Multi-package transactions
* Parallel downloads
* Package caching
* SHA-256 verification
* Transaction locking
* Staging
* Rollback handling
* File ownership tracking
* Conflict detection
* Explicit/automatic installation tracking
* `autoremove`
* Dependency inspection
* Background transactions
* Transaction history
* Upgrade detection
* Stable-release protection
* Local consistency checks
* Optional Ed25519 repository signature verification
* Executable integration
* Desktop application integration

Repository administration and package building remain separate concerns.

---

# Installation

## Requirements

* Linux
* x86_64
* Go 1.23 or newer when building from source

## Build from Source

Clone the repository:

```bash
git clone https://github.com/Yassine-Jemi01/yspm.git
cd yspm
```

Build:

```bash
go build -o yspm ./cmd/yspm
```

Run:

```bash
./yspm --help
```

## User-Local Installation

Install the executable:

```bash
mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
```

Make sure `~/.local/bin` is in `PATH`.

Check:

```bash
echo "$PATH"
```

Then:

```bash
yspm --help
```

---

# First Use

Refresh repository metadata:

```bash
yspm update
```

Search for packages:

```bash
yspm search firefox
```

Inspect a package:

```bash
yspm info firefox
```

Install a package:

```bash
yspm install firefox
```

Install several packages together:

```bash
yspm install firefox brave git vscode
```

List installed packages:

```bash
yspm list
```

Check available upgrades:

```bash
yspm list --upgradable
```

Upgrade packages:

```bash
yspm upgrade
```

Remove a package:

```bash
yspm remove firefox
```

---

# Commands

## `update`

Refresh repository metadata:

```bash
yspm update
```

`update` refreshes the currently selected stable repository.

It does not install or upgrade packages by itself.

---

## `search`

Search package names and descriptions:

```bash
yspm search firefox
yspm search browser
yspm search editor
```

The search operates on repository metadata.

---

## `info`

Display package metadata:

```bash
yspm info firefox
```

Information can include:

* Name
* Version
* Revision
* Description
* Architecture
* Package type
* License
* Dependencies
* Recommends
* Suggests
* Conflicts
* Provides
* Replaces
* Size
* SHA-256 checksum
* Homepage
* Download URL

---

## `install`

Install one or more packages:

```bash
yspm install firefox
```

Multiple packages can be resolved as one transaction:

```bash
yspm install firefox brave git vscode
```

The general installation process is:

```text
repository lookup
        ↓
dependency resolution
        ↓
transaction plan
        ↓
parallel downloads
        ↓
SHA-256 verification
        ↓
staging
        ↓
conflict validation
        ↓
commit
        ↓
database update
```

---

## `remove`

Remove installed packages:

```bash
yspm remove firefox
```

Multiple packages can be specified:

```bash
yspm remove firefox brave
```

yspm checks installed dependencies before removal so a package cannot be removed while another installed package still requires it.

---

## `autoremove`

Remove automatically installed packages that are no longer required:

```bash
yspm autoremove
```

Packages explicitly requested by the user are protected from automatic removal.

---

## `list`

List installed packages:

```bash
yspm list
```

Show only packages with available upgrades:

```bash
yspm list --upgradable
```

Show explicitly installed packages:

```bash
yspm list --explicit
```

---

## `depends`

Show the dependency tree:

```bash
yspm depends firefox
```

---

## `why`

Explain why an installed package is required:

```bash
yspm why ripgrep
```

This is especially useful for automatically installed dependencies.

---

## `explain`

Explain dependency metadata and resolution:

```bash
yspm explain firefox
```

---

## `upgrade`

Upgrade packages within the current stable repository release:

```bash
yspm upgrade
```

The operation does not silently switch the system to another repository release.

---

## `clean`

Remove cached package archives:

```bash
yspm clean
```

---

## `check`

Check installed package state:

```bash
yspm check
```

The check can detect missing installation directories, missing owned files, and missing executable links.

---

## `history`

Show transaction history:

```bash
yspm history
```

---

## `transaction`

Inspect a transaction by ID:

```bash
yspm transaction <id>
```

---

## `release`

Show the selected stable repository release:

```bash
yspm release
```

---

# Package Format

Repository metadata is separated from package contents.

The repository index provides the information required to search, inspect, resolve, download, and verify packages.

A package entry can contain fields such as:

```json
{
  "name": "ripgrep",
  "version": "15.2.0",
  "revision": 1,
  "description": "Line-oriented search tool",
  "os": "linux",
  "architecture": "x86_64",
  "kind": "binary",
  "format": "tar.gz",
  "license": "MIT OR Unlicense",
  "size": 1234567,
  "url": "packages/ripgrep/ripgrep-15.2.0.tar.gz",
  "sha256": "64-character-hex-string",
  "dependencies": [],
  "recommends": [],
  "suggests": [],
  "conflicts": [],
  "provides": [],
  "replaces": [],
  "entry": "ripgrep",
  "command": "rg",
  "desktop": false,
  "homepage": "https://example.org"
}
```

## Metadata

Supported package metadata includes:

| Field          | Description                         |
| -------------- | ----------------------------------- |
| `name`         | Package name                        |
| `version`      | Package version                     |
| `revision`     | Repository/package revision         |
| `description`  | Package description                 |
| `os`           | Target operating system             |
| `architecture` | Target CPU architecture             |
| `kind`         | Package type                        |
| `format`       | Archive format                      |
| `license`      | Software license                    |
| `maintainer`   | Package maintainer                  |
| `size`         | Package size                        |
| `url`          | Package download location           |
| `sha256`       | Expected SHA-256 checksum           |
| `dependencies` | Required dependencies               |
| `recommends`   | Recommended packages                |
| `suggests`     | Suggested packages                  |
| `conflicts`    | Conflicting packages                |
| `provides`     | Virtual capabilities provided       |
| `replaces`     | Packages that may be replaced       |
| `entry`        | Executable entry                    |
| `command`      | Command name                        |
| `desktop`      | Whether desktop integration is used |
| `desktop_name` | Desktop application name            |
| `categories`   | Desktop categories                  |
| `homepage`     | Project homepage                    |

---

# Package Types

## `binary`

Command-line software distributed as an archive.

Examples:

```text
ripgrep
fzf
fd
bat
eza
curl
wget
```

---

## `app`

Graphical applications distributed using an upstream archive.

Examples can include:

```text
Firefox
Brave
Visual Studio Code
```

---

## `appimage`

Applications distributed as a single AppImage:

```text
Obsidian
```

---

## `meta`

A meta package contains no application payload.

It only declares dependencies.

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

Meta packages can be used to define useful groups of software.

---

## `system`

`system` is reserved for future native distribution packages.

The long-term purpose is to allow yspm to manage packages built against the distribution's own shared libraries and stable ABI.

---

# Versions

Package versions are explicit.

Example:

```text
ripgrep 15.2.0
ripgrep 15.2.1
ripgrep 15.3.0
```

A package can also have a repository revision:

```text
version: 1.2.3
revision: 2
```

This allows a distribution to rebuild or patch the same upstream version without pretending that the upstream project released a new version.

The repository maintainer controls which versions and revisions belong to each stable release.

---

# Dependencies

Dependencies are resolved before an installation transaction modifies package state.

Simple dependency:

```text
ripgrep
```

Version constraints:

```text
openssl>=3.0
foo=1.2
lib<2.0
foo<=1.9
foo!=1.5
```

Alternative dependencies:

```text
editor|editor-bin
```

Package relationships can also declare:

```text
Conflicts
Provides
Replaces
Recommends
Suggests
```

The dependency graph is resolved recursively.

Example:

```text
A
└── B
    └── C
```

Circular dependency graphs are rejected when they cannot be resolved safely.

Before installation, yspm attempts to produce a complete transaction plan rather than changing installed state package by package.

---

# Repository

yspm uses numbered stable repository releases.

The repository can be organized as:

```text
repo/
└── releases/
    ├── 1/
    │   └── index.json
    └── 2/
        └── index.json
```

The current official repository uses **release 1**.

The yspm application version and repository release are separate concepts:

```text
yspm application:   v0.2.0
repository release: 1
```

---

## `index.json`

The repository index contains the package catalog for a release.

It provides metadata required for commands such as:

```bash
yspm search firefox
yspm info firefox
```

without downloading package archives.

---

# Stable Release Model

yspm follows a **stable-release model** rather than a rolling-release model.

Repository releases are numbered:

```text
Release 1
Release 2
Release 3
```

A system remains attached to its selected release.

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

The system does not silently change:

```text
Release 1 → Release 2
```

A future release migration can be introduced as an explicit operation.

---

## Package Updates Inside a Release

Packages can receive updates while remaining inside the same stable release.

Example:

```text
Release 1

ripgrep 15.2.0
     ↓
ripgrep 15.2.1
     ↓
ripgrep 15.3.0
```

The repository maintainer decides which package versions and revisions enter the stable release.

---

# External Upstream Packages

Large applications can reference official upstream download locations rather than storing package archives directly inside the repository.

Example:

```json
{
  "name": "example-app",
  "version": "1.0.0",
  "url": "https://example.org/releases/example.tar.gz"
}
```

This keeps repository metadata small while allowing yspm to manage:

* package identity
* version information
* dependency metadata
* download locations
* checksums
* installation state

External downloads are still expected to be verified against repository metadata.

---

# Security

Package managers handle software downloaded from external sources, so package integrity and transaction safety are important parts of yspm.

## SHA-256 Verification

Every installable non-meta package is expected to provide a valid SHA-256 checksum.

The process is:

```text
download
   ↓
calculate SHA-256
   ↓
compare against metadata
   ↓
match?
 ┌─┴────────────┐
yes             no
 ↓               ↓
continue        reject
```

A checksum mismatch stops the installation.

---

## Cache Verification

Cached package archives are not automatically trusted.

Before reuse, yspm can verify the cached archive against its expected checksum.

An invalid cached archive is discarded and downloaded again.

---

## Archive Safety

Archive paths are validated before files are extracted.

Paths attempting to escape the intended staging directory are rejected.

For example:

```text
../../etc/passwd
```

must not be able to write outside the package's extraction area.

---

## File Conflict Detection

The package database tracks file ownership.

If one installed package owns a path and another package attempts to claim it without an explicit replacement relationship, the transaction is rejected.

---

## Transaction Locking

Only one transaction can modify package state at a time.

This prevents concurrent package operations from corrupting the local package database.

---

## Repository Signatures

yspm supports optional detached Ed25519 verification for repository metadata.

Configuration:

```text
YSPM_REQUIRE_SIGNATURES=1
YSPM_REPOSITORY_SIGNATURE=<signature URL or path>
YSPM_REPOSITORY_PUBLIC_KEY=<hex or base64 Ed25519 public key>
```

SHA-256 verifies package content integrity.

Ed25519 signatures can additionally authenticate repository metadata when the trusted public key is known.

---

# Security Limitations

`v0.2.0` does not yet implement every feature expected from a production distribution repository.

Areas that remain future work include:

* Mandatory repository signatures by default
* Per-package cryptographic signatures
* TUF-style metadata
* Transparency logs
* Key rotation and revocation infrastructure
* Reproducible-build verification
* Sandboxed package installation
* Full native system package handling

SHA-256 alone does not prove the identity of the publisher.

The project documents these limitations explicitly rather than treating checksum verification as a complete trust model.

---

# Architecture

The current project is divided into small internal components:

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

The executable entry point is:

```text
cmd/yspm/main.go
```

The CLI handles:

* command dispatch
* arguments
* command flags
* user-facing output

Package-management logic is delegated to the manager.

---

## Manager

The manager coordinates:

* repository access
* dependency resolution
* installs
* removals
* upgrades
* package searches
* package information
* transactions
* background operations

---

## Repository

The repository layer handles:

* repository index loading
* metadata caching
* package lookup support
* downloads
* SHA-256 verification
* archive extraction
* executable discovery
* archive path safety
* stable repository validation

Current repository code lives under:

```text
internal/repo/
```

---

## Store

The store manages local package state.

It records information such as:

```text
stable release
installed packages
versions
revisions
dependencies
install reason
owned files
checksums
installation timestamps
transaction history
```

The current database format is JSON so the state remains easy to inspect while the project is still small.

---

## Config

The configuration layer handles:

* repository selection
* cache location
* package database location
* executable directory
* desktop application directory
* signature configuration

Environment variables include:

```text
YSPM_REPOSITORY
YSPM_DATA_DIR
YSPM_CACHE_DIR
YSPM_BIN_DIR
YSPM_APPLICATIONS_DIR
YSPM_REQUIRE_SIGNATURES
YSPM_REPOSITORY_SIGNATURE
YSPM_REPOSITORY_PUBLIC_KEY
```

---

## Model

The model package defines structures representing:

* packages
* dependencies
* repository indexes
* installed packages
* transactions

---

# Transaction Flow

A package-changing transaction follows this general process:

```text
requested packages
        ↓
dependency resolution
        ↓
transaction plan
        ↓
parallel downloads
        ↓
SHA-256 verification
        ↓
temporary staging
        ↓
file/conflict validation
        ↓
commit
        ↓
database update
```

The key design principle is:

**resolve and validate before mutation.**

The transaction engine also uses a state lock to prevent simultaneous package database modifications.

If a commit or database update fails, rollback logic restores changes made during the transaction.

---

# Background Transactions

Long-running operations can run in the background:

```bash
yspm install firefox vscode --background
```

or:

```bash
yspm upgrade --background
```

The command creates a transaction ID:

```text
Transaction 9c1a2b3c4d5e started in background.
```

Inspect it:

```bash
yspm transaction 9c1a2b3c4d5e
```

View transaction history:

```bash
yspm history
```

Background workers use the same transaction engine as foreground operations.

---

# Installation Paths

Default user-local paths include:

```text
~/.cache/yspm/
~/.local/share/yspm/
~/.local/bin/
~/.local/share/applications/
```

The cache contains repository metadata and downloaded packages.

The data directory contains package state and transaction information.

Executable links can be placed under:

```text
~/.local/bin/
```

GUI applications can receive desktop integration under:

```text
~/.local/share/applications/
```

---

# Local Repository Testing

For development, use a local repository index:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

Search it:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
```

Dedicated state directories can also be used to isolate tests:

```text
YSPM_DATA_DIR
YSPM_CACHE_DIR
YSPM_BIN_DIR
YSPM_APPLICATIONS_DIR
```

This makes it possible to test yspm without modifying the normal host package state.

---

# Development

## Source Tree

The current source tree is approximately:

```text
yspm/
├── cmd/
│   └── yspm/
│       └── main.go
├── internal/
│   ├── config/
│   ├── manager/
│   │   ├── manager.go
│   │   ├── version.go
│   │   └── version_test.go
│   ├── model/
│   ├── repo/
│   │   ├── release.go
│   │   ├── repo.go
│   │   └── repo_test.go
│   └── store/
├── repo/
│   └── releases/
│       └── 1/
│           └── index.json
├── docs/
│   ├── ARCHITECTURE.md
│   └── WIKI.md
├── go.mod
├── README.md
└── LICENSE
```

---

## Build

```bash
go build -o yspm ./cmd/yspm
```

---

## Tests

Run the test suite:

```bash
go test ./...
```

---

## Static Analysis

Run:

```bash
go vet ./...
```

---

## Development Principles

The project favors:

* Small components
* Clear errors
* Standard-library solutions where practical
* Explicit security checks
* Tests around package-management behavior
* Predictable behavior
* Minimal unnecessary complexity
* Separation of concerns

---

# Troubleshooting

## `yspm: command not found`

Make sure the executable is installed in a directory included in `PATH`.

For a user-local installation:

```bash
mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
```

Then check:

```bash
echo "$PATH"
```

---

## Package Not Found

Refresh repository metadata:

```bash
yspm update
```

Then search:

```bash
yspm search <package>
```

The package may not exist in the currently selected repository release.

---

## Repository Update Fails

Check that the repository URL or local index is reachable.

For local development:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

---

## SHA-256 Checksum Mismatch

A checksum mismatch means the downloaded or cached package does not match repository metadata.

Do not bypass the verification.

Download the package again and verify that repository metadata is correct.

---

## Dependency Resolution Fails

Inspect the package:

```bash
yspm explain <package>
```

Inspect dependencies:

```bash
yspm depends <package>
```

Possible causes include:

* missing dependency
* unsatisfied version constraint
* dependency conflict
* unsupported architecture
* unsupported operating system

---

## Package Cannot Be Removed

yspm may prevent removal because another installed package depends on it.

Check:

```bash
yspm why <package>
```

---

## Transaction Already Running

If another transaction holds the package-state lock, wait for it to finish before starting another package-changing operation.

For a background operation:

```bash
yspm history
```

and:

```bash
yspm transaction <id>
```

---

# References

The project was informed by studying package-management concepts, documentation, and source code from established projects.

### Go

* [[Go Documentation](https://go.dev/doc/)](https://go.dev/doc/)

### Debian

* [[Debian Reference — Package Management](https://www.debian.org/doc/manuals/debian-reference/ch02)](https://www.debian.org/doc/manuals/debian-reference/ch02)
* [[Debian Package Basics](https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html)](https://www.debian.org/doc/manuals/debian-faq/pkg-basics.en.html)
* [[Debian Dependency Hell](https://wiki.debian.org/DependencyHell)](https://wiki.debian.org/DependencyHell)

### Fedora

* [[Fedora Packaging Guidelines](https://docs.fedoraproject.org/en-US/packaging-guidelines/)](https://docs.fedoraproject.org/en-US/packaging-guidelines/)

### DNF

* [[DNF5 source](https://github.com/rpm-software-management/dnf5)](https://github.com/rpm-software-management/dnf5)

### Pacman

* [[Pacman manual](https://man.archlinux.org/man/pacman.8)](https://man.archlinux.org/man/pacman.8)

These references are used for learning and architectural inspiration.

yspm is an independent implementation and does not copy their source code.

---

# Image Sources

The images used on this page are real third-party assets:

* [[Go Logo — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Go_Logo_Blue.svg)](https://commons.wikimedia.org/wiki/File:Go_Logo_Blue.svg)
* [[Tux — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tux.svg)](https://commons.wikimedia.org/wiki/File:Tux.svg)
* [[Fedora DNF example — Fedora Brasil](https://fedorabr.org/discussion/496/tutorial-atualizando-o-fedora-38-e-39-para-o-fedora-40)](https://fedorabr.org/discussion/496/tutorial-atualizando-o-fedora-38-e-39-para-o-fedora-40)

The project does not claim ownership of these third-party images or trademarks.

---

# License

yspm is distributed under the **GNU General Public License v3.0**.

See the repository `LICENSE` file for the complete license text.

---

# Final Note

`yspm` is intentionally small.

The project focuses on:

```text
dependency handling
      +
safe transactions
      +
package state
      +
stable releases
      +
package integrity
```

The architecture is designed to grow toward a real distribution package manager without introducing complexity unless that complexity provides a clear package-management benefit.