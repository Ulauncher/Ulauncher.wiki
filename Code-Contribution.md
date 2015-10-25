You can fix any existing bugs or implement features that are approved by maintainers (i.e., there is a github issue with set milestone).  
If you want to implement a new feature that's not listed among Github issues, please create a new issue and get feedback from maintainers first.

Before starting hacking, read [Python Code Style Guides](Python-Code-Style-Guides).

OK. Now you need to

1. Fork the repo. Obviously.
1. Branch out from **dev**.
1. Write code. (use `./run` to run Ulauncher for development. Make sure you closed already running instance.)
1. Test your code on as many distros as you can. (You might find [How to Build .deb](How-to-Build-.deb) useful)
1. Write unit tests if you feel like they are needed for your changes.
1. Create a merge request and **specify platform names and versions** on which you have tested your code.

If you're stuck with GTK things, you might want to check out [Useful Resources for a Python GTK Developer](Resources-for-a-Python-GTK-Developer).


Directory Conventions
=================

* *Config directory* (`~/.config/ulauncher/apps`) should contain only human-readable config files or other assets
* *Cache directory* (`~/.cache/ulauncher/apps`) should contain auto-generated files (logs, user query DB, etc.)
