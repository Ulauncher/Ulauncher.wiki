Assuming you already
- started Ulauncher
- ran an extension in preview mode with debugger (`ulauncher preview --with-debugger <path>`)
- received message like `Extension <name> started with debugger enabled. Connect your debugger to: 127.0.0.1:5678`

## Steps for debugging with VSCode

1. Open "Run and Debug" panel
1. Click the wrench icon, `launch.json` will be opened
1. Add configuration as in the example below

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