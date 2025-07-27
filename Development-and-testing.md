# How to build Ulauncher from any branch for different distros

### Debian

```bash
make run-container

# then within a container:
make deb
```

### Arch

```bash
git clone https://aur.archlinux.org/ulauncher-git.git
cd ulauncher-git
makepkg -is
```

### Fedora

TBD