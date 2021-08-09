Fedora and Ubuntu (since 17.04) start [Wayland](https://wayland.freedesktop.org/) session by default.
Ulauncher in Wayland does not receive hotkey events when triggered from some windows (like terminal or OS Settings).

Please follow these steps to fix that:
* Install package `wmctrl` (needed to activate app focus)
* Open Ulauncher Preferences and set hotkey to something you'll never use
* Open `Settings > Keyboard` (may be named "Keyboard Shortcuts"), then scroll down to `Customize Shortcuts > Custom Shortcuts > +`
* In Command enter `ulauncher-toggle`, set name and shortcut, then click Add

> If you followed the instructions and Ulauncher still doesn't get focus when launched, try the workaround in [this comment](https://github.com/Ulauncher/Ulauncher/issues/183#issuecomment-360592973).

Another option is to switch from Wayland to X11:
* Log out
* Click on a gear box and select `GNOME on Xorg`
* Set Ulauncher hotkey as usual