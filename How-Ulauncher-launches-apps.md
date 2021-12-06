# How Ulauncher launches apps (as of 5.14.2)

Launching apps is something you would think would be the most straight forward part of the Ulauncher app, but unfortunately it is not.

Ulauncher uses [Gio.DesktopAppInfo](https://lazka.github.io/pgi-docs/Gio-2.0/classes/DesktopAppInfo.html) to read app info.

[Gio.DesktopAppInfo](https://lazka.github.io/pgi-docs/Gio-2.0/classes/DesktopAppInfo.html) inherits from [Gio.AppInfo](https://lazka.github.io/pgi-docs/Gio-2.0/classes/AppInfo.html), which has a `launch` method. Technically this is enough to launch any desktop app, and this was how apps were launched in Ulauncher previously

The problem is, those apps then become child processes of the main Ulauncher process, so if you exit or restart Ulauncher, or if it crashes, the apps you opened with Ulauncher would be terminated. So we don't do that any more.

Now instead we use these two ways to prevent this issue
1. Launch the app with `GLib.spawn_async()` with some flags and arguments to pass environment variables and start the apps as new sessions, detached from the main process. 
2. The above would be enough when running Ulauncher directly or with XDG autostart, but we also support running Ulauncher as a systemd service. When you do that all of these child processes would still be treated as child processes and closed when the main process crashes or is launched. So when we detect that Ulauncher is running as a systemd service, we use `systemd-run` to open the apps in a different scope. The code to do this [isn't safe to run](https://github.com/Ulauncher/Ulauncher/issues/854) in all environments, and we still haven't fully understood how to handle that.

This is the main part of the confusion, but there's some extra trouble if it's a terminal command with a desktop entry (like Htop and Vim). If it is, we check the preferred terminal setting (if any), before falling back on using `gtk-launch`, which will use a [hardcoded list of apps](https://gitlab.gnome.org/GNOME/glib/-/blob/84464d82fab3f0f85c1d6c7eafc37f61d88423c6/gio/gdesktopappinfo.c#L2581-L2626) GTK uses to open terminal apps (because there's no standard for this [yet](https://gitlab.freedesktop.org/xdg/xdg-specs/-/issues/54)). `gtk-launch` is actually just like using the original solution `AppInfo.launch()`, except it can be wrapped in the methods described above (1-2) and it doesn't set focus to the apps you launch unless they are terminal emulators.

This is very complicated and counter-intuitive, but unfortunately there's no easy way to handle all these cases, at least without adding dependencies.