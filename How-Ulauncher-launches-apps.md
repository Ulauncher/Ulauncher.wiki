# How Ulauncher launches apps (as of 5.14.0)

Ulauncher uses [Gio.DesktopAppInfo](https://lazka.github.io/pgi-docs/Gio-2.0/classes/DesktopAppInfo.html) to read app info.

[Gio.DesktopAppInfo](https://lazka.github.io/pgi-docs/Gio-2.0/classes/DesktopAppInfo.html) inherits from [Gio.AppInfo](https://lazka.github.io/pgi-docs/Gio-2.0/classes/AppInfo.html), which has a `launch` method. Technically this is enough to launch any desktop app, and this was how apps were launched in Ulauncher previously

The problem is, those apps then become child processes of the main Ulauncher process, so if you exit or restart Ulauncher, or if it crashes, the apps you opened with Ulauncher would be terminated, so we don't do that any more.

Now instead we use these two ways to prevent this issue
1. Launch the app with `GLib.spawn_async()` with some flags and arguments to pass environment variables and start the app in s new session. This isn't enough when running Ulauncher as a service with systemd, but it should work for systems without systemd.
2. Use `systemd-run` with the `--slice` argument to open the apps in a new cgroup (used when `systemd-run` exists on your system).

To actually open the apps, the argument in the desktop entry `Exec` line is used, after stripping field codes like `%f`, `%F`, `%u` etc.

When the app is a terminal command, we have to check the preferences if the user set a terminal. Then we add this before the Exec argument. 

If the app is a terminal command and there's no user preference for the terminal, then we open with `gtk-launch` (part of GTK3), because otherwise it would run the command but not show the output. Technically, we could use `gtk-launch` for launching all apps (except for when users have set the terminal exec preference). However `gtk-launch` doesn't set focus to the apps you launch for regular apps, but it seems like it does indirectly for terminal apps.

This is very complicated and counter-intuitive, but unfortunately there's no easy way to handle all these cases, at least without adding dependencies.