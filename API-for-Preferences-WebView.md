# API Design

Since there is no HTTP server to serve a webpage and handle HTTP requests, Preferences UI is loaded via `file://` protocol and JS-to-Python communication is done via JSONP using custom scheme `prefs://` as a gateway.

> Web Inspector is available from a context menu

## JS to Python

### JSONP Spec

* Requests go to `prefs://...`
* Callback name is `callback` and is passed in query string
* Callback is called with arguments: `data`, `error`.
* If `error` is `undefined`, response is successful
* Python will respond with a JS string that calls a callback with data or error

Example requests:
* `prefs://get/all?callback=__jp32`
* `prefs://set/autostart?value=1&callback=jp82`

### JSONP Implementation

There is a JSONP library in `data/ui/preferences/js/libs/jsonp.js`. It exposes a global function `jsonp(url, [params], [options])`. And returns a promise.

Usage:

```js
jsonp('prefs://get/all').then(function(data){
    console.log('All user preferences', data);
}).error(function(error){
    console.error(error);
});
```

```js
jsonp('/set/hotkey-show-app', {value: '<Primary>Space'}).then(function(){
    console.log('Success');
}).error(function(error){
    console.error(error);
});
```

## Python to JS Notifications

All asynchronous notifications should be handled in JS by implementing global `onNotification` function.
It should take two arguments:

* `name` - event name
* `data` - value (can be of a different type)

# Resources

* `/get/all`  
Returns a dictionary with all available user preferences.  
Response:  
  
   ```js
   {
       'show-indicator-icon': (bool), // Indicator (tray) icon visibility
       'hotkey-show-app': (str), // Main hotkey. Example: 'Ctrl+Alt L', 'Super L+Space', etc.
       'autostart-allowed': (bool),
       'autostart-enabled': (bool),  
       'show-recent-apps': (bool),
       'theme-name': (str),
       'version': (str), // current ulauncher version
   }
   ```
* `/set/show-indicator-icon`  
Request params: `value=(true|false)`
* `/set/autostart-enabled`  
Can only be turned on if `autostart-allwed` is `true`.  
Request params: `value=(true|false)`
* `/set/show-recent-apps`  
If set to true, a list of recent apps will be shown on by default.  
Request params: `value=(true|false)`
* `/set/hotkey-show-app`  
Request params: `value=(str)`. Example: `value=<Primary>Space`
* `/set/theme-name`  
Request params: `value=(str)`. Example: `value=light`
* `/show/hotkey-dialog`  
Dialog box with a hotkey prompt will be displayed.  
Specify name for `hotkey-set` notification.  
Request params: `name=(str)`
* `/show/file-browser`  
Request params: `type=(image|all)`, `name=(str)`
Opens a file browser window and blocks settings UI. When file is selected `file-select` notification is fired with the same `name` as in the request, plus `path` value.
* `/open/web-url`  
Used to open URL in a user's default browser.  
Request params: `url=(str)`
* `/close`  
Closes preferences window

## Shortcuts API

* `/shortcut/get-all`  
Returns an array of shortcuts. Example:  

   ```js
   [
     {
       'id': 'dad51010-04ee-44fc-81c4-ed6fb72cbf19',
       'icon': 'file:///...', // retrieved using `/show/file-browser`
       'name': 'Google Maps',
       'keyword': 'gmaps',
       'cmd': 'https://www.google.com.ua/maps/search/%s' // `%s` will replace with watever value is entered after a keyword
     },
     ...
   ]
   ```
* `/shortcut/add`  
Request params (all values must be string type): `icon`, `name` (display name), `keyword`, `cmd` (can be URL, CLI command, or an executable script if it starts with `#!`)  
Return value: `{id: (str)}`
* `/shortcut/update`  
Request parameters are the same, with an additional `id=(str)` param.
* `/shortcut/delete`  
Request params: `id=(str)`


# Notifications

Bellow are name-value pares for `onNotification(name, data)` calls.

* `hotkey-set`, `{name: (str), value: (str), displayValue: (str)}`  
Value example: `<Primary>Space`, Display value example: `Ctrl+Space`
* `file-select`, `{name: (str), path: (str)}`  
If `path` is empty, no file was selected.