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

- Go to releases: https://github.com/Ulauncher/Ulauncher/releases/
- Find the release you need and copy the URL to the `.tar.gz` asset.


```bash
mkdir ulauncher-build
cd ulauncher-build
curl https://src.fedoraproject.org/rpms/ulauncher/blob/rawhide/f/ulauncher.spec -o ulauncher.spec
# edit the file: change version to what you need and Source0 to the URL you found earlier
sudo dnf install rpm-build rpmdevtools
rpmdev-setuptree
cp ulauncher.spec ~/rpmbuild/SPECS/
spectool -g -R ~/rpmbuild/SPECS/ulauncher.spec
sudo dnf builddep ~/rpmbuild/SPECS/ulauncher.spec
rpmbuild -ba ~/rpmbuild/SPECS/ulauncher.spec
sudo dnf install ~/rpmbuild/RPMS/noarch/ulauncher-*.rpm
```