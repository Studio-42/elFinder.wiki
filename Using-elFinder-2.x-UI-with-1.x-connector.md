elFinder 2.x connector uses new JSON protocol but it is still possible to use new elFinder 2.x UI part (JavaScript) with old elFinder 1.x connector through proxy transport class.

Backward compatibility was tested with next connectors:

 * [Official PHP 1.x connector](https://github.com/Studio-42/elFinder/tree/1.x)
 * [Official Python 1.x connector](https://github.com/Studio-42/elfinder-python)
 * [Ruby/Rails gem](https://github.com/phallstrom/el_finder)

## Setup

Download and extract elFinder 2.x, make changes to `elfinder.html` as described below:

### 1. Include special proxy class

```html
<script src="js/proxy/elFinderSupportVer1.js" type="text/javascript" charset="utf-8"></script>
```

### 2. Define `transport` option and point `url` to elFinder 1.x connector:

```javascript
$().ready(function() {
	$('#finder').elfinder({
		url : '../elfinder-1.x/src/connectors/php/connector.php',
		transport : new elFinderSupportVer1(),
		// more options
	});
});
```

You don't need to make any changes to your connector.