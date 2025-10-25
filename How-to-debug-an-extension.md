Assuming you already
- started Ulauncher
- installed `debugpy` (see below)
- ran an extension in preview mode with debugger (`ulauncher preview --with-debugger <path>`)
- received message like `Extension <name> started with debugger enabled. Connect your debugger to: 127.0.0.1:5678`

## Install `debugpy`

`debugpy` is required for `--with-debugger` option.

Install it using:
- Debian/Ubuntu: `sudo apt-get install python3-debugpy`
- Arch Linux: `sudo pacman -S python-debugpy`
- Fedora: `sudo dnf install python3-debugpy`

## Steps for debugging with VSCode

1. Open "Run and Debug" panel
1. Click the wrench icon, `launch.json` will be opened
1. Add configuration as in the example below and save the file
1. In the "Run and Debug" panel, select and run "Attach to debugger" action

```json
{
  "version": "0.2.0",
  "configurations": [
      {
          "name": "Attach to debugger",
          "type": "debugpy",
          "request": "attach",
          "connect": {
              "host": "localhost",
              "port": 5678
          },
          "justMyCode": false
      }
  ]
}
```