
| Project | Contributor-friendly Issues |
---|---
| Ulauncher App | [![GitHub issues by-label](https://img.shields.io/github/issues/Ulauncher/Ulauncher/contributor-friendly.svg?color=3cf014&label=All%20contributor-friendly&style=for-the-badge)](https://github.com/Ulauncher/Ulauncher/labels/contributor-friendly) <br> [![GitHub issues by-label](https://img.shields.io/github/issues/Ulauncher/Ulauncher/Python.svg?color=5319e7&label=Python&style=for-the-badge)](https://github.com/Ulauncher/Ulauncher/labels/Python) <br> [![GitHub issues by-label](https://img.shields.io/github/issues/Ulauncher/Ulauncher/JS.svg?color=a553cc&label=JS&style=for-the-badge)](https://github.com/Ulauncher/Ulauncher/labels/JS) <br> [![GitHub issues by-label](https://img.shields.io/github/issues/Ulauncher/Ulauncher/Linux.svg?color=0e035e&label=Linux&style=for-the-badge)](https://github.com/Ulauncher/Ulauncher/labels/Linux)|

You can fix any existing bugs or implement features/improvements that are marked with [contributor-friendly](https://github.com/Ulauncher/Ulauncher/labels/contributor-friendly) label.  
If you want to implement a new feature that's not listed among Github issues, please create a new issue and get feedback from maintainers first.


Before starting hacking, read [Python Code Style Guides](Python-Code-Style-Guides).

OK. Now you need to

1. Fork the repo
1. Branch out from **dev**
1. Write code
1. Test your code in as many distros as you can
1. Write unit tests if you feel like they are needed for your changes
1. Create a pull request and **specify platform names and versions** on which you have tested your code

If you're stuck with GTK things, you might want to check out [Useful Resources for a Python GTK Developer](Resources-for-a-Python-GTK-Developer).


### Directory Conventions

* *Config directory* (`~/.config/ulauncher/apps`) should contain only human-readable config files or other assets
* *Cache directory* (`~/.cache/ulauncher_cache/apps`) should contain auto-generated files (logs, user query DB, etc.)

---

If you have any questions, feel free to ask in a Github issue.