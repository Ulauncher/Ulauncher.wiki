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
# edit PKGBUILD. Find line:
# source=("ulauncher::git+https://github.com/Ulauncher/Ulauncher.git")
# If you want to build from branch xxx, append `#branch=xxx` to the URL:
# source=("ulauncher::git+https://github.com/Ulauncher/Ulauncher.git#branch=xxx")
makepkg -is

sudo pacman -S fakeroot # if it asks for it
```

### Fedora

```bash
mkdir ulauncher-build
cd ulauncher-build
curl https://src.fedoraproject.org/rpms/ulauncher/blob/rawhide/f/ulauncher.spec -o ulauncher.spec
```