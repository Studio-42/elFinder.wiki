## Option 1 - Create/destroy elFinder on every icon click:

```javascript
$('selector').elrte({
  fmOpen : function(callback) {
    $('<div />').dialogelfinder({
      url: 'php/connector.php',
      commandsOptions: {
        getfile: {
          oncomplete: 'destroy' // destroy elFinder after file selection
        }
      },
      getFileCallback: callback // pass callback to file manager
    });
  }
});
```

[Demo 1](http://jsbin.com/otedag) ([source](http://jsbin.com/otedag/edit))

## Option 2 - Create dialog only once and reuse it if needed again

```javascript
var dialog;
$('selector').elrte({
  fmOpen: function(callback) {
    if (!dialog) {
      // create new elFinder
      dialog = $('<div />').dialogelfinder({
        url: 'connectors/php/connector.php',
        commandsOptions: {
          getfile: {
            oncomplete : 'close' // close/hide elFinder
          }
        },
        getFileCallback: callback // pass callback to file manager
      });
    } else {
      // reopen elFinder
      dialog.dialogelfinder('open')
    }
  }
});
```

### Discussion

http://elrte.org/redmine/boards/2/topics/3210?r=3232#message-3232

### UPDATE (delagen): if don't work try this update:
instead of 
```javascript
getFileCallback: callback
```
write this:
```javascript
getFileCallback: function(file) { callback(file.path); }
```

### UPDATE I have found the above two suggestions cause errors and this line works:

```javascript
getFileCallback: function(file) { callback(file.url); }
```
