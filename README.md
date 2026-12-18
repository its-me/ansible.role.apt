# ansible role apt

Manages APT on Debian: repositories, keys, pinning and package installation.

## What it does

- Writes the Debian repositories to `/etc/apt/sources.list.d/debian.sources` (deb822 format) and removes the legacy `/etc/apt/sources.list`.
- Allows expired release signatures on Debian releases older than `apt_latest_supported_debian` (archived releases).
- Configures installation of recommended and suggested packages.
- Adds an external repository to `/etc/apt/sources.list.d/<repo_name>.list`, with its key in `/etc/apt/keyrings/` referenced via `signed-by`.
- Pins packages to a version or to the external repository.
- Installs packages.

## Variables

| Variable | Default | Description |
|---|---|---|
| `apt_all` | `{}` | Repositories for all hosts, keyed by repository name |
| `apt_env` | `{}` | Repository overrides for an environment or host, merged into `apt_all` |
| `apt_repo` | | Repository from `apt_all`/`apt_env` to add and install packages from |
| `apt_packages` | | Packages to install; `name=version` pins a version |
| `apt_pin` | | Package to pin without installing; `name=version` pins a version |
| `apt_install_recommends` | | Install recommended packages (`true`/`false`) |
| `apt_install_suggests` | | Install suggested packages (`true`/`false`) |
| `apt_mirror_main` | `http://deb.debian.org` | Debian mirror |
| `apt_mirror_security` | `http://security.debian.org` | Debian security mirror |
| `apt_latest_supported_debian` | `12` | Oldest Debian release not moved to the archive |
| `apt_keyrings_dir` | `/etc/apt/keyrings` | Directory for repository keys |

## Repositories

Each repository has a `repo` (one or more APT source lines) and an optional `key`:

```yaml
apt_all:
  repo_name:
    repo: deb https://example.com/debian {{ ansible_facts['distribution_release'] }} main
    key: https://example.com/debian/key.asc
```

`key` is either a URL or `<keyserver>=<key id>`, e.g. `keyserver.ubuntu.com=9DC858229FC7DD38854AE2D88D81803C0EBFCD88`. The key is saved to `/etc/apt/keyrings/<repo_name>.asc` (`.gpg` for URLs ending in `.gpg`) and added to the source line as `signed-by`, alongside any existing `[...]` options.

Debian backports, which needs no key:

```yaml
apt_all:
  backports:
    repo: deb http://deb.debian.org/debian {{ ansible_facts['distribution_release'] }}-backports main contrib non-free-firmware
```

Override a repository for an environment or host:

```yaml
apt_env:
  repo_name:
    repo: deb https://mirror.example.com/debian {{ ansible_facts['distribution_release'] }} main
```

## Usage

The role is meant to be used as a dependency of other roles.

Install packages from Debian:

```yaml
dependencies:
  - role: apt
    apt_packages:
      - curl
```

Install packages from backports or an external repository:

```yaml
dependencies:
  - role: apt
    apt_repo: backports
    apt_packages:
      - some-package
```

Packages installed with `apt_repo` set are pinned to that repository's host (priority 999). A package given as `name=version` is pinned to that version (priority 1001).

## Tags

| Tag | Tasks |
|---|---|
| `apt` | All tasks |
| `sources` | Debian repositories and expired signatures |
| `recommends` | Recommended and suggested packages |
| `key` | Repository key |
| `repo` | External repository |
| `transport` | `apt-transport-https` package |
| `update` | Package database update |
| `pin` | Pinning |
| `packages`, `install` | Pinning and installing packages |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container. It installs a Debian package, adds the GitHub CLI repository with its key and installs from it, pins a version, checks that a second run changes nothing and verifies the sources, settings, pins and packages:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
