<html><head></head><body><h1>yspm</h1><p><strong>A small Linux package manager written in Go.</strong></p><p><strong>Current version:</strong> <code inline="">v0.1.0</code><br><strong>Release:</strong> First release<br><strong>Platform:</strong> Linux x86_64</p><p><code inline="">yspm</code> is a small, stable-release package manager designed to provide a simple and understandable package-management workflow.</p><pre><code class="language-text">yspm update
yspm search firefox
yspm info firefox
yspm install firefox
yspm list
yspm upgrade
yspm remove firefox
</code></pre><hr><h2>Table of Contents</h2><ul><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#goals">Goals</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#project-status">Project Status</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#installation">Installation</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#first-use">First Use</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#commands">Commands</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#package-format">Package Format</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#package-types">Package Types</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#dependencies">Dependencies</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#repository">Repository</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#stable-release-model">Stable Release Model</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#external-upstream-packages">External Upstream Packages</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#security">Security</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#security-limitations">Security Limitations</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#architecture">Architecture</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#installation-flow">Installation Flow</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#local-repository-testing">Local Repository Testing</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#development">Development</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#troubleshooting">Troubleshooting</a></p></li><li><p><a href="https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#references">References</a></p></li></ul><hr><h1>Goals</h1><p>yspm focuses on:</p><ul><li><p>A small and predictable CLI</p></li><li><p>Stable numbered repository releases</p></li><li><p>Package metadata and dependency handling</p></li><li><p>SHA-256 package verification</p></li><li><p>Local package caching</p></li><li><p>Safe installation and removal</p></li><li><p>A simple Go codebase</p></li><li><p>Clear separation between package metadata and package contents</p></li><li><p>Explicit and predictable package upgrades</p></li></ul><p>The goal is not to reproduce the full complexity of a distribution package manager.</p><p>The goal is to build a small package manager that is understandable, usable, and extensible.</p><hr><h1>Project Status</h1><p><code inline="">v0.1.0</code> is the first release of yspm.</p><p>The first release intentionally keeps the feature set small.</p><p>The yspm client currently focuses on consuming repository metadata and managing packages locally. Repository administration, package-building tools, and advanced repository infrastructure are outside the scope of this release.</p><p>Future versions may expand the package format, repository system, release management, security model, and developer tooling.</p><hr><h1>Installation</h1><h2>Requirements</h2><ul><li><p>Linux</p></li><li><p>x86_64</p></li><li><p>Go 1.23 or newer when building from source</p></li></ul><h2>Build from Source</h2><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/Yassine-Jemi01/yspm.git
cd yspm
</code></pre><p>Build the executable:</p><pre><code class="language-bash">go build -o yspm ./cmd/yspm
</code></pre><p>Run:</p><pre><code class="language-bash">./yspm --help
</code></pre><h2>User-Local Installation</h2><p>Install the executable into the user's local binary directory:</p><pre><code class="language-bash">mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
</code></pre><p>Make sure <code inline="">~/.local/bin</code> is included in <code inline="">PATH</code>.</p><p>Check:</p><pre><code class="language-bash">echo "$PATH"
</code></pre><p>Then verify the installation:</p><pre><code class="language-bash">yspm --help
</code></pre><hr><h1>First Use</h1><p>Refresh repository metadata:</p><pre><code class="language-bash">yspm update
</code></pre><p>Search for a package:</p><pre><code class="language-bash">yspm search firefox
</code></pre><p>Inspect package metadata:</p><pre><code class="language-bash">yspm info firefox
</code></pre><p>Install a package:</p><pre><code class="language-bash">yspm install firefox
</code></pre><p>List installed packages:</p><pre><code class="language-bash">yspm list
</code></pre><p>Upgrade installed packages:</p><pre><code class="language-bash">yspm upgrade
</code></pre><p>Remove a package:</p><pre><code class="language-bash">yspm remove firefox
</code></pre><hr><h1>Commands</h1><h2><code inline="">update</code></h2><p>Refresh repository metadata for the currently selected stable release.</p><pre><code class="language-bash">yspm update
</code></pre><p><code inline="">update</code> refreshes repository information.</p><p>It does <strong>not</strong> install packages or upgrade installed packages.</p><hr><h2><code inline="">search</code></h2><p>Search package names and descriptions.</p><pre><code class="language-bash">yspm search firefox
yspm search browser
yspm search editor
</code></pre><p>Search operates on repository metadata and does not require downloading the package itself.</p><hr><h2><code inline="">info</code></h2><p>Display package metadata:</p><pre><code class="language-bash">yspm info firefox
</code></pre><p>Information may include:</p><ul><li><p>Name</p></li><li><p>Version</p></li><li><p>Description</p></li><li><p>Architecture</p></li><li><p>Package type</p></li><li><p>License</p></li><li><p>Dependencies</p></li><li><p>Size</p></li><li><p>SHA-256 checksum</p></li></ul><hr><h2><code inline="">install</code></h2><p>Install a package and its dependencies.</p><pre><code class="language-bash">yspm install ripgrep
</code></pre><p>If a package depends on other packages, yspm resolves and installs those dependencies first.</p><p>For example:</p><pre><code class="language-bash">yspm install devkit
</code></pre><p>may install:</p><pre><code class="language-text">ripgrep
fzf
bat
eza
devkit
</code></pre><p>Installation includes:</p><ol><li><p>Repository lookup</p></li><li><p>Dependency resolution</p></li><li><p>Package retrieval</p></li><li><p>SHA-256 verification</p></li><li><p>Temporary extraction</p></li><li><p>Installation</p></li><li><p>Local state update</p></li></ol><hr><h2><code inline="">list</code></h2><p>List installed packages:</p><pre><code class="language-bash">yspm list
</code></pre><hr><h2><code inline="">upgrade</code></h2><p>Upgrade installed packages within the currently selected stable release:</p><pre><code class="language-bash">yspm upgrade
</code></pre><p><code inline="">upgrade</code> only considers package versions available inside the selected repository release.</p><p>It does not silently move the system to another repository release.</p><hr><h2><code inline="">remove</code></h2><p>Remove an installed package:</p><pre><code class="language-bash">yspm remove ripgrep
</code></pre><p>yspm prevents removal when another installed package still depends on the requested package.</p><p>This prevents installed dependency relationships from being broken accidentally.</p><hr><h1>Package Format</h1><p>yspm separates package metadata from package contents.</p><p>Repository metadata provides enough information for yspm to search, inspect, resolve, download, and verify packages.</p><h2>Example</h2><p>A package entry can contain:</p><pre><code class="language-json">{
  "name": "ripgrep",
  "version": "15.2.0",
  "description": "Line-oriented search tool",
  "os": "linux",
  "architecture": "x86_64",
  "kind": "binary",
  "license": "MIT OR Unlicense",
  "size": 1234567,
  "url": "packages/ripgrep/ripgrep-15.2.0.tar.gz",
  "sha256": "64-character-hex-string",
  "dependencies": []
}
</code></pre><h2>Metadata Fields</h2>
Field | Description
-- | --
name | Package name
version | Package version
description | Short package description
os | Target operating system
architecture | Target CPU architecture
kind | Package type
license | Software license
size | Package size in bytes
url | Package location
sha256 | Expected SHA-256 checksum
dependencies | Required package names

<p>The exact fields used by a package depend on its type and repository metadata.</p><hr><h1>Package Types</h1><h2><code inline="">binary</code></h2><p>Command-line software distributed as an archive.</p><p>Examples include:</p><pre><code class="language-text">ripgrep
fzf
fd
bat
zoxide
lazygit
delta
eza
</code></pre><hr><h2><code inline="">app</code></h2><p>Graphical applications distributed using their upstream archive.</p><p>Examples include:</p><pre><code class="language-text">Firefox
Brave
Visual Studio Code
</code></pre><hr><h2><code inline="">appimage</code></h2><p>Applications distributed as a single AppImage file.</p><p>Example:</p><pre><code class="language-text">Obsidian
</code></pre><hr><h2><code inline="">meta</code></h2><p>A meta package contains no application files.</p><p>It only declares dependencies.</p><p>Example:</p><pre><code class="language-json">{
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
</code></pre><p>Meta packages are useful for defining groups of packages without shipping application files themselves.</p><hr><h1>Versions</h1><p>Package versions are explicit.</p><p>For example:</p><pre><code class="language-text">ripgrep 15.2.0
ripgrep 15.2.1
ripgrep 15.3.0
</code></pre><p>The repository maintainer determines which versions are included in each stable repository release.</p><p>A package may receive a newer version while the system remains on the same stable repository release.</p><hr><h1>Dependencies</h1><p>Packages can declare dependencies by package name.</p><p>For example:</p><pre><code class="language-json">{
  "name": "devkit",
  "dependencies": [
    "ripgrep",
    "fzf",
    "bat",
    "eza"
  ]
}
</code></pre><p>When installing <code inline="">devkit</code>, yspm resolves its dependencies before installing the requested package.</p><p>Dependencies can also contain their own dependencies.</p><p>The dependency graph is resolved recursively.</p><p>Circular dependencies are rejected.</p><p>Example:</p><pre><code class="language-text">A → B
B → C
C → A
</code></pre><p>This type of dependency cycle cannot be resolved normally.</p><hr><h1>Repository</h1><p>yspm uses numbered stable repository releases.</p><p>A repository can be organized like this:</p><pre><code class="language-text">repo/
└── releases/
    ├── 1/
    │   └── index.json
    └── 2/
        └── index.json
</code></pre><p><code inline="">v0.1.0</code> uses repository release <code inline="">1</code>.</p><p>Each numbered release represents a stable package catalog.</p><hr><h2><code inline="">index.json</code></h2><p>The repository index contains the package catalog for a release.</p><p>It provides metadata required for commands such as:</p><pre><code class="language-bash">yspm search firefox
yspm info firefox
</code></pre><p>without downloading the actual package first.</p><p>The index may contain:</p><ul><li><p>Package names</p></li><li><p>Versions</p></li><li><p>Descriptions</p></li><li><p>Package types</p></li><li><p>Architectures</p></li><li><p>Dependencies</p></li><li><p>Download locations</p></li><li><p>Package sizes</p></li><li><p>SHA-256 checksums</p></li></ul><hr><h1>Stable Release Model</h1><p>yspm follows a <strong>stable-release model</strong> rather than a rolling-release model.</p><p>Repository releases are numbered:</p><pre><code class="language-text">Release 1
Release 2
Release 3
</code></pre><p>A system remains attached to its selected release until an explicit release transition is performed.</p><p>For example:</p><pre><code class="language-text">Release 1
</code></pre><p>Running:</p><pre><code class="language-bash">yspm update
</code></pre><p>refreshes metadata for Release 1.</p><p>Running:</p><pre><code class="language-bash">yspm upgrade
</code></pre><p>updates packages available inside Release 1.</p><p>The system does not silently jump from:</p><pre><code class="language-text">Release 1 → Release 2
</code></pre><hr><h2>Package Updates Inside a Release</h2><p>Packages can receive updates while remaining inside the same stable release.</p><p>Example:</p><pre><code class="language-text">Release 1

ripgrep 15.2.0
     ↓
ripgrep 15.2.1
     ↓
ripgrep 15.3.0
</code></pre><p>The repository maintainer controls which package versions enter the stable release.</p><p>This allows packages to receive updates without automatically moving the entire system to another repository snapshot.</p><hr><h2><code inline="">update</code> vs <code inline="">upgrade</code></h2><h3><code inline="">update</code></h3><pre><code class="language-bash">yspm update
</code></pre><p>Refreshes repository metadata.</p><h3><code inline="">upgrade</code></h3><pre><code class="language-bash">yspm upgrade
</code></pre><p>Updates installed packages using versions available inside the selected release.</p><p>Neither operation changes the selected stable repository release.</p><hr><h2>Future Release Transitions</h2><p>A future version of yspm may provide an explicit operation such as:</p><pre><code class="language-bash">yspm release upgrade 2
</code></pre><p>The exact interface is intentionally not part of <code inline="">v0.1.0</code>.</p><p>A future release transition may perform additional validation before changing the repository release used by the system.</p><hr><h1>External Upstream Packages</h1><p>Large applications can point directly to official upstream download locations instead of storing their binaries inside the yspm repository.</p><p>For example, repository metadata may reference an upstream package URL:</p><pre><code class="language-json">{
  "name": "example-app",
  "url": "https://example.org/releases/example.tar.gz"
}
</code></pre><p>This keeps the repository smaller while allowing yspm to manage package metadata and verification.</p><p>External package downloads are still expected to be verified against the SHA-256 checksum stored in repository metadata.</p><hr><h1>Security</h1><p>Package managers execute software downloaded from external sources, so package integrity is a core requirement.</p><p>yspm uses several checks to reduce the risk of installing corrupted or incorrectly retrieved packages.</p><hr><h2>SHA-256 Verification</h2><p>Every installable non-meta package is expected to provide a SHA-256 checksum.</p><p>The installation process is conceptually:</p><pre><code class="language-text">download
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
</code></pre><p>If the calculated checksum does not match the repository metadata, installation stops.</p><p>This protects against corrupted or altered package contents.</p><hr><h2>Cache Verification</h2><p>Packages stored in the local cache are not automatically trusted.</p><p>Before a cached package is reused, yspm can verify its SHA-256 checksum against repository metadata.</p><p>If the cached file does not match the expected checksum, it must not be treated as a valid package.</p><hr><h2>Archive Safety</h2><p>Package archives must not be able to write files outside their intended installation directory.</p><p>During extraction, archive paths are validated so that paths escaping the intended directory are rejected.</p><p>For example:</p><pre><code class="language-text">../../etc/passwd
</code></pre><p>must not be allowed to escape the intended extraction location.</p><hr><h2>Stable Release Protection</h2><p>The selected stable repository release acts as an additional boundary.</p><p><code inline="">upgrade</code> only considers packages from the currently selected release.</p><p>A newer repository release is not selected automatically merely because it exists.</p><hr><h1>Security Limitations</h1><p>The first release does not yet implement:</p><ul><li><p>Repository signing</p></li><li><p>Package signatures</p></li><li><p>TUF-style metadata</p></li><li><p>Transparency logs</p></li><li><p>Sandboxed package installation</p></li></ul><p>SHA-256 provides file-integrity verification.</p><p>It does <strong>not</strong> prove the identity of the publisher by itself.</p><p>Cryptographic repository signing and stronger trust models are possible areas for future releases.</p><hr><h1>Architecture</h1><p>yspm is divided into small internal components.</p><pre><code class="language-text">cmd/yspm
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
</code></pre><p>The architecture separates user-facing command handling from package-management logic and local state.</p><hr><h2>CLI</h2><p>The executable entry point lives in:</p><pre><code class="language-text">cmd/yspm
</code></pre><p>It handles user-facing command dispatch and argument processing.</p><p>The CLI delegates package operations to the manager layer.</p><hr><h2>Manager</h2><p>The manager layer coordinates package-management operations such as:</p><ul><li><p>Search</p></li><li><p>Install</p></li><li><p>Remove</p></li><li><p>Upgrade</p></li><li><p>List</p></li><li><p>Package information</p></li><li><p>Dependency resolution</p></li></ul><p>The manager acts as the central coordinator between the CLI and lower-level components.</p><hr><h2>Repository</h2><p>The repository layer handles:</p><ul><li><p>Loading package metadata</p></li><li><p>Refreshing repository data</p></li><li><p>Looking up packages</p></li><li><p>Selecting the stable repository release</p></li><li><p>Accessing package information</p></li></ul><hr><h2>Store</h2><p>The store layer manages local state.</p><p>Typical paths include:</p><pre><code class="language-text">~/.cache/yspm/
~/.local/share/yspm/
~/.local/bin/
</code></pre><p>The cache stores downloaded package files.</p><p>The local data directory stores yspm state such as installed-package information.</p><p>The local binary directory can contain links to installed executable files.</p><hr><h2>Config</h2><p>The configuration layer handles local configuration and repository selection.</p><p>This keeps configuration concerns separate from package-management logic.</p><hr><h2>Model</h2><p>The model layer defines package metadata and related structures.</p><p>Keeping models separate from command handling makes the code easier to test and maintain.</p><hr><h1>Installation Flow</h1><p>A simplified installation flow is:</p><pre><code class="language-text">package request
      ↓
repository lookup
      ↓
dependency resolution
      ↓
cache / download
      ↓
SHA-256 verification
      ↓
temporary staging
      ↓
installation
      ↓
database update
</code></pre><p>The design intentionally separates these stages so a failed download or integrity check does not immediately become an installed package.</p><p>Temporary staging also provides a controlled location for validating package contents before they are moved into their final installation location.</p><hr><h1>Local Repository Testing</h1><p>For development and testing, a local repository index can be selected with:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
</code></pre><p>Then test repository operations:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
</code></pre><p>This allows development against a local repository without changing the normal repository configuration.</p><hr><h1>Development</h1><h2>Source Tree</h2><p>The project is organized approximately as:</p><pre><code class="language-text">yspm/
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
</code></pre><hr><h2>Build</h2><pre><code class="language-bash">go build -o yspm ./cmd/yspm
</code></pre><hr><h2>Tests</h2><p>Run the complete test suite:</p><pre><code class="language-bash">go test ./...
</code></pre><hr><h2>Static Analysis</h2><p>Run:</p><pre><code class="language-bash">go vet ./...
</code></pre><hr><h2>Local Repository</h2><p>Use a local repository index while developing:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
</code></pre><p>Then:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
</code></pre><hr><h2>Development Principles</h2><p>The project favors:</p><ul><li><p>Small components</p></li><li><p>Clear errors</p></li><li><p>Standard-library solutions where practical</p></li><li><p>Explicit security checks</p></li><li><p>Tests around package-management behavior</p></li><li><p>Minimal unnecessary complexity</p></li><li><p>Separation of concerns</p></li><li><p>Predictable behavior</p></li></ul><p>The goal is not to reproduce the full complexity of a distribution package manager.</p><p>The goal is to build a small package manager that is understandable, usable, and extensible.</p><hr><h1>Troubleshooting</h1><h2><code inline="">yspm: command not found</code></h2><p>Make sure the executable is installed in a directory included in <code inline="">PATH</code>.</p><p>For a user-local installation:</p><pre><code class="language-bash">mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
</code></pre><p>Then check:</p><pre><code class="language-bash">echo "$PATH"
</code></pre><p>You can also run the executable directly:</p><pre><code class="language-bash">./yspm --help
</code></pre><hr><h2>Package Not Found</h2><p>Refresh repository metadata:</p><pre><code class="language-bash">yspm update
</code></pre><p>Then search again:</p><pre><code class="language-bash">yspm search &lt;package&gt;
</code></pre><p>If the package still cannot be found, it may not be included in the currently selected repository release.</p><hr><h2>Repository Update Fails</h2><p>Verify that the configured repository is reachable and that the repository index is valid.</p><p>For local development:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
</code></pre><hr><h2>SHA-256 Checksum Mismatch</h2><p>A checksum mismatch means that the downloaded or cached file does not match the checksum recorded in repository metadata.</p><p>Do not bypass the verification.</p><p>The package should be downloaded again and the repository metadata should be checked.</p><hr><h2>Dependency Cycle Detected</h2><p>A dependency cycle occurs when packages depend on one another in a loop.</p><p>For example:</p><pre><code class="language-text">A → B
B → C
C → A
</code></pre><p>The repository metadata must be corrected before the dependency graph can be resolved.</p><hr><h2>Package Already Installed</h2><p>If yspm reports that a package is already installed, inspect installed packages:</p><pre><code class="language-bash">yspm list
</code></pre><p>To remove it:</p><pre><code class="language-bash">yspm remove &lt;package&gt;
</code></pre><p>Then reinstall it if necessary.</p><hr><h2>Package Cannot Be Removed</h2><p>yspm prevents removal when another installed package still depends on it.</p><p>For example:</p><pre><code class="language-text">devkit
  └── ripgrep
</code></pre><p>Removing <code inline="">ripgrep</code> while <code inline="">devkit</code> still depends on it would break the dependency relationship.</p><p>Remove or update the dependent package first.</p><hr><h2>Development Checks</h2><p>When debugging a development build, run:</p><pre><code class="language-bash">go test ./...
go vet ./...
</code></pre><p>Then rebuild:</p><pre><code class="language-bash">go build -o yspm ./cmd/yspm
</code></pre><p>For repository-specific testing:</p><pre><code class="language-bash">YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
</code></pre><hr><h1>References</h1><p>The project was informed by studying package-management concepts, documentation, and source code from established projects, including:</p><ul><li><p>Go documentation</p></li><li><p>Debian APT documentation and source</p></li><li><p>Fedora Packaging Guidelines</p></li><li><p>DNF source</p></li><li><p>Arch Linux pacman documentation</p></li></ul><p>These references are used for learning and architectural inspiration.</p><p>yspm is an independent implementation and does not copy their source code.</p><hr><h1>License</h1><p>yspm is distributed under the project's selected open-source license.</p><p>See the repository license file for the complete license text.</p><hr><h1>Final Note</h1><p><code inline="">yspm</code> is intentionally small.</p><p>Its design prioritizes understandable code, explicit behavior, package integrity checks, dependency handling, stable repository releases, and a simple user-facing workflow.</p><p>The project may grow over time, but complexity should only be introduced when it provides a clear benefit to package management.</p></body></html># yspm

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

---

## Table of Contents

* [[Goals](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#goals)](#goals)
* [[Project Status](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#project-status)](#project-status)
* [[Installation](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#installation)](#installation)
* [[First Use](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#first-use)](#first-use)
* [[Commands](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#commands)](#commands)
* [[Package Format](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#package-format)](#package-format)
* [[Package Types](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#package-types)](#package-types)
* [[Dependencies](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#dependencies)](#dependencies)
* [[Repository](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#repository)](#repository)
* [[Stable Release Model](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#stable-release-model)](#stable-release-model)
* [[External Upstream Packages](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#external-upstream-packages)](#external-upstream-packages)
* [[Security](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#security)](#security)
* [[Security Limitations](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#security-limitations)](#security-limitations)
* [[Architecture](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#architecture)](#architecture)
* [[Installation Flow](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#installation-flow)](#installation-flow)
* [[Local Repository Testing](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#local-repository-testing)](#local-repository-testing)
* [[Development](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#development)](#development)
* [[Troubleshooting](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#troubleshooting)](#troubleshooting)
* [[References](https://chatgpt.com/c/6aada9d4-67a8-83e9-8e2c-3f48b64e09c7#references)](#references)

---

# Goals

yspm focuses on:

* A small and predictable CLI
* Stable numbered repository releases
* Package metadata and dependency handling
* SHA-256 package verification
* Local package caching
* Safe installation and removal
* A simple Go codebase
* Clear separation between package metadata and package contents
* Explicit and predictable package upgrades

The goal is not to reproduce the full complexity of a distribution package manager.

The goal is to build a small package manager that is understandable, usable, and extensible.

---

# Project Status

`v0.1.0` is the first release of yspm.

The first release intentionally keeps the feature set small.

The yspm client currently focuses on consuming repository metadata and managing packages locally. Repository administration, package-building tools, and advanced repository infrastructure are outside the scope of this release.

Future versions may expand the package format, repository system, release management, security model, and developer tooling.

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

Build the executable:

```bash
go build -o yspm ./cmd/yspm
```

Run:

```bash
./yspm --help
```

## User-Local Installation

Install the executable into the user's local binary directory:

```bash
mkdir -p ~/.local/bin
cp yspm ~/.local/bin/
```

Make sure `~/.local/bin` is included in `PATH`.

Check:

```bash
echo "$PATH"
```

Then verify the installation:

```bash
yspm --help
```

---

# First Use

Refresh repository metadata:

```bash
yspm update
```

Search for a package:

```bash
yspm search firefox
```

Inspect package metadata:

```bash
yspm info firefox
```

Install a package:

```bash
yspm install firefox
```

List installed packages:

```bash
yspm list
```

Upgrade installed packages:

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

Refresh repository metadata for the currently selected stable release.

```bash
yspm update
```

`update` refreshes repository information.

It does **not** install packages or upgrade installed packages.

---

## `search`

Search package names and descriptions.

```bash
yspm search firefox
yspm search browser
yspm search editor
```

Search operates on repository metadata and does not require downloading the package itself.

---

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

---

## `install`

Install a package and its dependencies.

```bash
yspm install ripgrep
```

If a package depends on other packages, yspm resolves and installs those dependencies first.

For example:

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

Installation includes:

1. Repository lookup
2. Dependency resolution
3. Package retrieval
4. SHA-256 verification
5. Temporary extraction
6. Installation
7. Local state update

---

## `list`

List installed packages:

```bash
yspm list
```

---

## `upgrade`

Upgrade installed packages within the currently selected stable release:

```bash
yspm upgrade
```

`upgrade` only considers package versions available inside the selected repository release.

It does not silently move the system to another repository release.

---

## `remove`

Remove an installed package:

```bash
yspm remove ripgrep
```

yspm prevents removal when another installed package still depends on the requested package.

This prevents installed dependency relationships from being broken accidentally.

---

# Package Format

yspm separates package metadata from package contents.

Repository metadata provides enough information for yspm to search, inspect, resolve, download, and verify packages.

## Example

A package entry can contain:

```json
{
  "name": "ripgrep",
  "version": "15.2.0",
  "description": "Line-oriented search tool",
  "os": "linux",
  "architecture": "x86_64",
  "kind": "binary",
  "license": "MIT OR Unlicense",
  "size": 1234567,
  "url": "packages/ripgrep/ripgrep-15.2.0.tar.gz",
  "sha256": "64-character-hex-string",
  "dependencies": []
}
```

## Metadata Fields

| Field          | Description               |
| -------------- | ------------------------- |
| `name`         | Package name              |
| `version`      | Package version           |
| `description`  | Short package description |
| `os`           | Target operating system   |
| `architecture` | Target CPU architecture   |
| `kind`         | Package type              |
| `license`      | Software license          |
| `size`         | Package size in bytes     |
| `url`          | Package location          |
| `sha256`       | Expected SHA-256 checksum |
| `dependencies` | Required package names    |

The exact fields used by a package depend on its type and repository metadata.

---

# Package Types

## `binary`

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

---

## `app`

Graphical applications distributed using their upstream archive.

Examples include:

```text
Firefox
Brave
Visual Studio Code
```

---

## `appimage`

Applications distributed as a single AppImage file.

Example:

```text
Obsidian
```

---

## `meta`

A meta package contains no application files.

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

Meta packages are useful for defining groups of packages without shipping application files themselves.

---

# Versions

Package versions are explicit.

For example:

```text
ripgrep 15.2.0
ripgrep 15.2.1
ripgrep 15.3.0
```

The repository maintainer determines which versions are included in each stable repository release.

A package may receive a newer version while the system remains on the same stable repository release.

---

# Dependencies

Packages can declare dependencies by package name.

For example:

```json
{
  "name": "devkit",
  "dependencies": [
    "ripgrep",
    "fzf",
    "bat",
    "eza"
  ]
}
```

When installing `devkit`, yspm resolves its dependencies before installing the requested package.

Dependencies can also contain their own dependencies.

The dependency graph is resolved recursively.

Circular dependencies are rejected.

Example:

```text
A → B
B → C
C → A
```

This type of dependency cycle cannot be resolved normally.

---

# Repository

yspm uses numbered stable repository releases.

A repository can be organized like this:

```text
repo/
└── releases/
    ├── 1/
    │   └── index.json
    └── 2/
        └── index.json
```

`v0.1.0` uses repository release `1`.

Each numbered release represents a stable package catalog.

---

## `index.json`

The repository index contains the package catalog for a release.

It provides metadata required for commands such as:

```bash
yspm search firefox
yspm info firefox
```

without downloading the actual package first.

The index may contain:

* Package names
* Versions
* Descriptions
* Package types
* Architectures
* Dependencies
* Download locations
* Package sizes
* SHA-256 checksums

---

# Stable Release Model

yspm follows a **stable-release model** rather than a rolling-release model.

Repository releases are numbered:

```text
Release 1
Release 2
Release 3
```

A system remains attached to its selected release until an explicit release transition is performed.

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

The repository maintainer controls which package versions enter the stable release.

This allows packages to receive updates without automatically moving the entire system to another repository snapshot.

---

## `update` vs `upgrade`

### `update`

```bash
yspm update
```

Refreshes repository metadata.

### `upgrade`

```bash
yspm upgrade
```

Updates installed packages using versions available inside the selected release.

Neither operation changes the selected stable repository release.

---

## Future Release Transitions

A future version of yspm may provide an explicit operation such as:

```bash
yspm release upgrade 2
```

The exact interface is intentionally not part of `v0.1.0`.

A future release transition may perform additional validation before changing the repository release used by the system.

---

# External Upstream Packages

Large applications can point directly to official upstream download locations instead of storing their binaries inside the yspm repository.

For example, repository metadata may reference an upstream package URL:

```json
{
  "name": "example-app",
  "url": "https://example.org/releases/example.tar.gz"
}
```

This keeps the repository smaller while allowing yspm to manage package metadata and verification.

External package downloads are still expected to be verified against the SHA-256 checksum stored in repository metadata.

---

# Security

Package managers execute software downloaded from external sources, so package integrity is a core requirement.

yspm uses several checks to reduce the risk of installing corrupted or incorrectly retrieved packages.

---

## SHA-256 Verification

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

If the calculated checksum does not match the repository metadata, installation stops.

This protects against corrupted or altered package contents.

---

## Cache Verification

Packages stored in the local cache are not automatically trusted.

Before a cached package is reused, yspm can verify its SHA-256 checksum against repository metadata.

If the cached file does not match the expected checksum, it must not be treated as a valid package.

---

## Archive Safety

Package archives must not be able to write files outside their intended installation directory.

During extraction, archive paths are validated so that paths escaping the intended directory are rejected.

For example:

```text
../../etc/passwd
```

must not be allowed to escape the intended extraction location.

---

## Stable Release Protection

The selected stable repository release acts as an additional boundary.

`upgrade` only considers packages from the currently selected release.

A newer repository release is not selected automatically merely because it exists.

---

# Security Limitations

The first release does not yet implement:

* Repository signing
* Package signatures
* TUF-style metadata
* Transparency logs
* Sandboxed package installation

SHA-256 provides file-integrity verification.

It does **not** prove the identity of the publisher by itself.

Cryptographic repository signing and stronger trust models are possible areas for future releases.

---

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

The architecture separates user-facing command handling from package-management logic and local state.

---

## CLI

The executable entry point lives in:

```text
cmd/yspm
```

It handles user-facing command dispatch and argument processing.

The CLI delegates package operations to the manager layer.

---

## Manager

The manager layer coordinates package-management operations such as:

* Search
* Install
* Remove
* Upgrade
* List
* Package information
* Dependency resolution

The manager acts as the central coordinator between the CLI and lower-level components.

---

## Repository

The repository layer handles:

* Loading package metadata
* Refreshing repository data
* Looking up packages
* Selecting the stable repository release
* Accessing package information

---

## Store

The store layer manages local state.

Typical paths include:

```text
~/.cache/yspm/
~/.local/share/yspm/
~/.local/bin/
```

The cache stores downloaded package files.

The local data directory stores yspm state such as installed-package information.

The local binary directory can contain links to installed executable files.

---

## Config

The configuration layer handles local configuration and repository selection.

This keeps configuration concerns separate from package-management logic.

---

## Model

The model layer defines package metadata and related structures.

Keeping models separate from command handling makes the code easier to test and maintain.

---

# Installation Flow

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
temporary staging
      ↓
installation
      ↓
database update
```

The design intentionally separates these stages so a failed download or integrity check does not immediately become an installed package.

Temporary staging also provides a controlled location for validating package contents before they are moved into their final installation location.

---

# Local Repository Testing

For development and testing, a local repository index can be selected with:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

Then test repository operations:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
```

This allows development against a local repository without changing the normal repository configuration.

---

# Development

## Source Tree

The project is organized approximately as:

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

---

## Build

```bash
go build -o yspm ./cmd/yspm
```

---

## Tests

Run the complete test suite:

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

## Local Repository

Use a local repository index while developing:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

Then:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm search firefox
```

---

## Development Principles

The project favors:

* Small components
* Clear errors
* Standard-library solutions where practical
* Explicit security checks
* Tests around package-management behavior
* Minimal unnecessary complexity
* Separation of concerns
* Predictable behavior

The goal is not to reproduce the full complexity of a distribution package manager.

The goal is to build a small package manager that is understandable, usable, and extensible.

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

You can also run the executable directly:

```bash
./yspm --help
```

---

## Package Not Found

Refresh repository metadata:

```bash
yspm update
```

Then search again:

```bash
yspm search <package>
```

If the package still cannot be found, it may not be included in the currently selected repository release.

---

## Repository Update Fails

Verify that the configured repository is reachable and that the repository index is valid.

For local development:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

---

## SHA-256 Checksum Mismatch

A checksum mismatch means that the downloaded or cached file does not match the checksum recorded in repository metadata.

Do not bypass the verification.

The package should be downloaded again and the repository metadata should be checked.

---

## Dependency Cycle Detected

A dependency cycle occurs when packages depend on one another in a loop.

For example:

```text
A → B
B → C
C → A
```

The repository metadata must be corrected before the dependency graph can be resolved.

---

## Package Already Installed

If yspm reports that a package is already installed, inspect installed packages:

```bash
yspm list
```

To remove it:

```bash
yspm remove <package>
```

Then reinstall it if necessary.

---

## Package Cannot Be Removed

yspm prevents removal when another installed package still depends on it.

For example:

```text
devkit
  └── ripgrep
```

Removing `ripgrep` while `devkit` still depends on it would break the dependency relationship.

Remove or update the dependent package first.

---

## Development Checks

When debugging a development build, run:

```bash
go test ./...
go vet ./...
```

Then rebuild:

```bash
go build -o yspm ./cmd/yspm
```

For repository-specific testing:

```bash
YSPM_REPOSITORY="$PWD/repo/releases/1/index.json" ./yspm update
```

---

# References

The project was informed by studying package-management concepts, documentation, and source code from established projects, including:

* Go documentation
* Debian APT documentation and source
* Fedora Packaging Guidelines
* DNF source
* Arch Linux pacman documentation

These references are used for learning and architectural inspiration.

yspm is an independent implementation and does not copy their source code.

---

# License

yspm is distributed under the project's selected open-source license.

See the repository license file for the complete license text.

---

# Final Note

`yspm` is intentionally small.

Its design prioritizes understandable code, explicit behavior, package integrity checks, dependency handling, stable repository releases, and a simple user-facing workflow.

The project may grow over time, but complexity should only be introduced when it provides a clear benefit to package management.