# awesome-software

An Ansible role to configure repositories and install/remove software packages
on **Debian/Ubuntu/Linux Mint** and **RHEL/Rocky/AlmaLinux/CentOS** systems.

The role detects the distribution and system type (VM / container / bare metal),
can rebuild the default distribution repositories in the modern **deb822**
(`.sources`) format, manages custom repositories, and installs/removes packages
in logical groups.

## Supported distributions

| Family | Distributions |
| --- | --- |
| Debian | Debian 12/13, Ubuntu 22.04/24.04/26.04, Linux Mint 21.3/22/22.1/22.2/22.3 |
| Red Hat | RHEL, CentOS (Stream), Rocky Linux, AlmaLinux (8/9) |

## Features

* Automatic distribution detection (name, version, codename, family).
* Automatic system-type detection (VM / container / bare metal) and
  `qemu-guest-agent` installation on VMs.
* Rebuild the default distribution repositories in **deb822** format (Debian
  family) — main, updates, backports (Ubuntu) and security.
* Redefine the default repositories via the `repo_templates` variable to point
  at a local mirror.
* Manage custom repositories: Debian legacy (`.list`), Debian deb822
  (`.sources`), RHEL (`.repo`), or a repository shipped as a `.deb`/`.rpm`
  package installed from a URL.
* EPEL support (RHEL family).
* Install packages grouped by category (base / system / desktop / multimedia /
  network) in a single package-manager transaction.
* Remove packages defined in `deleted_awesome_package_list`.
* Optional full-system upgrade with a configurable strategy.
* Debug mode for diagnostics.

## Requirements

* Ansible-core **2.14+**.
* Root access — run with `become: true`.
* Debian family: `python3-apt` and `python3-debian` (installed automatically).

## Role variables

### Repository management

| Variable | Default | Description |
| --- | --- | --- |
| `awesome_remove_all_repos` | `false` | Remove all existing repositories before adding new ones. |
| `awesome_add_default_repos` | `false` | Add the standard distribution repositories. |
| `awesome_add_epel` | `true` | Add EPEL (RHEL family only). |
| `repo_templates` | *(from vars)* | Definition of the default distribution repositories (see below). |
| `custom_awesome_repo_list` | `[]` | Additional user repositories. |

### System upgrade

| Variable | Default | Description |
| --- | --- | --- |
| `apt_upgrade` | `false` | Upgrade all packages: `false`, `true`, `dist`, `full`, `safe`. |
| `apt_autoremove` | `false` | Remove unneeded dependencies after the upgrade. |
| `apt_cache_valid_time` | `3600` | apt cache validity in seconds. |
| `awesome_install_qemu_agent` | `true` | Install `qemu-guest-agent` on VMs. |

### Package lists (install)

Debian family:

| Variable | Example packages |
| --- | --- |
| `default_awesome_package_list_base` | (empty by default) |
| `default_awesome_package_list_system` | python3, nano, sudo, tmux, htop |
| `default_awesome_package_list_desktop` | (empty by default) |
| `default_awesome_package_list_multimedia` | (empty by default) |
| `default_awesome_package_list_network` | curl, wget, traceroute, tcpdump, dnsutils |

RHEL family (add `_rpm_` before the category):

| Variable | Example packages |
| --- | --- |
| `default_awesome_package_list_rpm_base` | curl, git, vim, htop, tmux |
| `default_awesome_package_list_rpm_system` | openssh-server, dkms, strace |
| `default_awesome_package_list_rpm_desktop` | (empty by default) |
| `default_awesome_package_list_rpm_multimedia` | (empty by default) |
| `default_awesome_package_list_rpm_network` | tcpdump, nmap, traceroute |

Every default list has a matching `custom_*` list that is appended to it:

```
custom_awesome_package_list_base
custom_awesome_package_list_system
custom_awesome_package_list_desktop
custom_awesome_package_list_multimedia
custom_awesome_package_list_network
```

### Package lists (remove)

| Variable | Default | Description |
| --- | --- | --- |
| `deleted_awesome_package_list` | `[]` | Packages to **remove** (Debian family). |
| `deleted_awesome_package_list_rpm` | `[]` | Packages to **remove** (RHEL family). |

### Debug

| Variable | Default | Description |
| --- | --- | --- |
| `awesome_debug` | `false` | Print detected distribution and repository details. |

## Default repositories (`repo_templates`)

The default distribution repositories are defined by the `repo_templates`
variable in `vars/repo_templates.yml` (Debian family) and
`vars/repo_templates_rpm.yml` (RHEL family).

Each Debian-family entry maps the distribution to its release codenames,
mirrors and components:

```yaml
repo_templates:
  Debian:
    versions: { "12": "bookworm", "13": "trixie" }
    mirror: "http://deb.debian.org/debian"
    security_mirror: "http://deb.debian.org/debian-security"
    backports: false
    components: [main, contrib, non-free, non-free-firmware]
  Ubuntu:
    versions: { "22.04": "jammy", "24.04": "noble", "26.04": "resolute" }
    mirror: "http://archive.ubuntu.com/ubuntu"
    security_mirror: "http://security.ubuntu.com/ubuntu"
    backports: true
    components: [main, restricted, universe, multiverse]
  LinuxMint:
    versions: { "21.3": "virginia", "22": "wilma", "22.1": "xia", "22.2": "zara", "22.3": "zena" }
    mirror: "http://packages.linuxmint.com"
    components: [main, upstream, import, backport]
    ubuntu_base: { "21.3": "22.04", "22": "24.04", "22.1": "24.04", "22.2": "24.04", "22.3": "24.04" }
```

### Using a local mirror

Redefine `repo_templates` in your inventory or playbook vars to point the
default repositories at a local mirror:

```yaml
- name: Use a local mirror
  hosts: all
  become: true
  vars:
    awesome_add_default_repos: true
    repo_templates:
      Debian:
        versions: { "12": "bookworm", "13": "trixie" }
        mirror: "http://mirror.internal.example.com/debian"
        security_mirror: "http://mirror.internal.example.com/debian-security"
        backports: false
        components: [main, contrib, non-free, non-free-firmware]
      Ubuntu:
        versions: { "22.04": "jammy", "24.04": "noble", "26.04": "resolute" }
        mirror: "http://mirror.internal.example.com/ubuntu"
        security_mirror: "http://mirror.internal.example.com/ubuntu-security"
        backports: true
        components: [main, restricted, universe, multiverse]
  roles:
    - awesome_software
```

For RHEL family, the `$releasever` and `$basearch` variables are native DNF/YUM
variables and are resolved by the package manager, so a local mirror is just a
change of `baseurl`:

```yaml
  vars:
    awesome_add_default_repos: true
    repo_templates:
      rocky:
        - name: "rocky_baseos"
          description: "Rocky Linux $releasever - BaseOS"
          baseurl: "http://mirror.internal.example.com/rocky/$releasever/BaseOS/$basearch/os/"
          gpgcheck: 1
          gpgkey: "http://mirror.internal.example.com/rocky/RPM-GPG-KEY-Rocky-$releasever"
          enabled: 1
        - name: "rocky_appstream"
          description: "Rocky Linux $releasever - AppStream"
          baseurl: "http://mirror.internal.example.com/rocky/$releasever/AppStream/$basearch/os/"
          gpgcheck: 1
          gpgkey: "http://mirror.internal.example.com/rocky/RPM-GPG-KEY-Rocky-$releasever"
          enabled: 1
  roles:
    - awesome_software
```

## Custom repositories (`custom_awesome_repo_list`)

Each entry is a dict in one of five formats:

**Debian legacy (writes a `.list` file):**

```yaml
custom_awesome_repo_list:
  - repo: "deb http://deb.debian.org/debian trixie main contrib non-free"
    file: "debian_main"
```

**Launchpad PPA by name (resolved to deb822 automatically):**

The role queries the Launchpad API for the PPA's signing key, downloads the key
to `/etc/apt/keyrings/` and writes a deb822 `.sources` file. This replaces the
deprecated `apt-key`/`add-apt-repository` path, which is broken on modern
systems.

```yaml
custom_awesome_repo_list:
  - repo: "ppa:ondrej/php"          # resolves to ppa.launchpadcontent.net/ondrej/php
  - repo: "ppa:ondrej/php"          # optional overrides:
    suites: "noble"                 #   target release codename
    components: ["main"]            #   components
    signed_by: "/etc/apt/keyrings/custom.gpg"  #   custom key (path or URL)
```

**Debian deb822 (writes a `.sources` file) — full description with a custom key:**

Use this when you want full control over the repository, including an explicit
signing key (a local path, a fingerprint, or a URL). This is the recommended
way to add a PPA by its full description.

```yaml
custom_awesome_repo_list:
  - name: "ondrej-php"
    uris: "https://ppa.launchpadcontent.net/ondrej/php/ubuntu"
    suites: "{{ ansible_facts.distribution_release }}"
    components: ["main"]
    signed_by: "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0xB8DC7E53946656EFBCE4C1DD71DAEAAB4AD4CAB6"
```

**RHEL (writes a `.repo` file):**

```yaml
custom_awesome_repo_list:
  - name: "epel"
    description: "Extra Packages for Enterprise Linux"
    baseurl: "https://download.fedoraproject.org/pub/epel/$releasever/Everything/$basearch/"
    gpgcheck: 1
    gpgkey: "https://download.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-$releasever"
    enabled: 1
```

**Repository shipped as a package (installed from URL):**

```yaml
custom_awesome_repo_list:
  - url: "https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb"
```

## Example playbooks

### Basic workstation setup

```yaml
- name: Setup workstation
  hosts: all
  become: true
  roles:
    - awesome_software
```

### Add default repositories and upgrade

```yaml
- name: Rebuild repos (deb822) and upgrade
  hosts: all
  become: true
  vars:
    awesome_add_default_repos: true
    apt_upgrade: full
    apt_autoremove: true
  roles:
    - awesome_software
```

### Install custom packages and remove unwanted ones

```yaml
- name: Custom packages
  hosts: all
  become: true
  vars:
    custom_awesome_package_list_base:
      - tmux
      - zsh
      - fzf
    deleted_awesome_package_list:
      - nano
      - vim-tiny
  roles:
    - awesome_software
```

## Detected facts

The role sets the following facts about the target host:

```yaml
distro_name: "LinuxMint"          # normalized distribution name
distro_version: "22.2"            # full version
distro_major_version: "22"        # major version
distro_release: "zara"            # release codename
distro_codename: "zara"           # alias
distro_display: "Linux Mint 22.2 (Zara)"
distro_family: "Debian"           # Debian or RedHat
distro_base: "Ubuntu"             # base distribution (for derivatives)
distro_normalized_version: "22.2"
package_manager: "apt"            # apt or dnf
repo_format: "deb822"             # deb822 or rpm

system_virt_type: "kvm"
system_virt_role: "guest"
is_virtual_machine: true
is_container: false
```

## Testing (molecule)

Three [molecule](https://ansible.readthedocs.io/projects/molecule/) scenarios are
provided:

```bash
# deb822 default repos on Debian 12
molecule test -s default

# Launchpad PPA by name + full-description PPA with custom key on Ubuntu 24.04
molecule test -s ppa

# RPM repos + EPEL on Rocky Linux 9
molecule test -s rpm
```

The scenarios use the Docker driver (systemd-in-container), so Docker must be
installed and the current user in the `docker` group. The `ppa` scenario needs
network access to `api.launchpad.net`, `ppa.launchpadcontent.net` and
`keyserver.ubuntu.com`.

## License

MIT

## Author

nightsnake
