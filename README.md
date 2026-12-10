# Git for Debian — DEB Packages

Modern Git DEB packages for Debian 9 (Stretch) and legacy Debian Linux systems, providing native Debian filesystem layout, standard configuration paths, and compatible runtime dependencies.

Designed for servers running older Debian distributions that require newer Git versions without upgrading the operating system or glibc.

## Downloads

Download prebuilt Git DEB packages from [GitHub Releases](../../releases).

| Git Version | Distribution | Architecture | glibc |
|---|---|---|---|
| 2.34.1 | Debian 9 (Stretch) | amd64 | 2.24 |

## Features

- Native Debian `.deb` packages.
- Standard Debian installation paths.
- Compatible with Debian 9 (Stretch) and glibc 2.24.
- Drop-in replacement for the distribution-provided Git package.
- Standard system, user, and repository configuration paths.
- No operating system or glibc upgrade required.
- HTTPS and SSH transport support.
- Suitable for Forgejo, Git servers, CI/CD environments, and legacy Linux systems.

## Installation

Download the appropriate DEB package from the Releases page and install it:

```bash
sudo dpkg -i git_*_amd64.deb
```

Verify the installation:

```bash
git --version
git --exec-path
```

Expected output:

```text
git version 2.34.1
/usr/lib/git-core
```

## Filesystem Layout

The packages follow the standard Debian Git filesystem layout.

| Component | Path |
|---|---|
| Git executable | `/usr/bin/git` |
| Git core commands | `/usr/lib/git-core/` |
| Repository templates | `/usr/share/git-core/templates/` |
| System configuration | `/etc/gitconfig` |
| User configuration | `~/.gitconfig` |
| Repository configuration | `.git/config` |

Existing Git repositories and configuration files do not require migration.

## Forgejo Compatibility

Debian 9 ships with Git 2.11.0, which does not meet the minimum Git version required by Forgejo 13 and later.

These packages provide Git 2.34.1 for legacy Debian servers, addressing the Git version requirement of newer Forgejo releases without replacing the operating system.

Compatibility with other Forgejo runtime requirements must be verified separately.

## Upstream Projects

- [Git](https://git-scm.com/)
- [Debian](https://www.debian.org/)
- [Forgejo](https://forgejo.org/)

## Security Notice

Debian 9 is an end-of-life distribution. Historical Git releases may contain known security vulnerabilities.

These packages are intended for environments with legacy compatibility requirements and are not a substitute for operating system security updates.

## License

The original build scripts in this repository are licensed under LGPL-2.1.

Git and its corresponding distributed binaries remain licensed under GPL-2.0-only. Third-party components retain their respective licenses.

## Disclaimer

This is an independent packaging project and is not affiliated with or endorsed by the Git, Debian, or Forgejo projects.
