Most of elFinder events pass some data to event handlers. This data stored in ```event.data```.
event.data can be object, string or undefined.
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

## Events list

```init``` calls once on elFinder node created,

```load``` calls once on elFinder get first connector response,

```api```  calls once on elFinder get first connector response and event.data contains api version,

```open``` calls on open folder

```select``` calls on select/unselect files
```dblclick``` calls on file double click

