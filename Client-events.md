Most of elFinder events pass some data to event handlers. This data stored in ```event.data``` object.
Events handlers can be attached in two ways:
1 on elFinder init

```
$('selector').elfinder({
    // options ...
    handlers : {
        select : function(event, elfinderInstance) {
            console.log(event.data);
            console.log(event.data.selected); // selected files hashes list
        }
    }
})
``` 

2 after elFinder init:

```
var elfinder = $(selector).elfinder(options).elfinder('instance');
// or
var elfinder = new window.elFinder(document.getElementById('my-id'), options);

elfinder.bind('upload', function(event) { ... });
elfinder.one('load', function(event) { ... });
elfinder.unbind('load', function(event) { ... });
```