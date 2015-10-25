* `python 2.x`
* `gir1.2-gtk-3.0` - provides Python API for GTK. It is a middleware layer between C libraries and language bindings.
* `libgtk-3-0 (>= 3.10)` - GTK library
* `libkeybinder-3.0-0` and `gir1.2-keybinder-3.0 (>= 0.3)` - binds global hot keys
* `gir1.2-glib-2.0` - provides the core object system used in GNOME, the main loop implementation, and a large set of utility functions
* `gir1.2-gdkpixbuf-2.0` - is a toolkit for image loading and pixel buffer manipulation
* `gir1.2-appindicator3-0.1` - provides API to show status in the indicator panel
* `python-pyinotify` - provides a mechanism for monitoring file system events. Used for monitoring file system for new `.desktop` files.
* `python-dbus` - D-Bus is a message bus system, a simple way for applications to talk to one another. Used to notify existing instance of the application to show the main window if Ulauncher is run multiple times.
* `python-levenshtein` - used for fuzzy search implementation with Levenshtein distance algorithm.
* `python-xdg` - used for opening files with default applications and getting user's paths like config and cache directory.

### Dev dependencies (installed via `pip`):
* `mock`
* `pytest`
* `pytest-pep8`
* `pytest-mock`