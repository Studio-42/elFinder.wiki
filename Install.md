## Minimal setup

1. Download and unzip one of the [releases](https://github.com/Studio-42/elFinder/releases) below to your PHP server
2. Rename /php/connector.minimal.php-dist to /php/connector.minimal.php
3. Load /elfinder.html in your browser to run elFinder

### Configuration explained 

#### jQuery and jQuery UI

jQuery >= 1.8.0 and jQuery UI >= 1.9.1 are required. If you use custom jQuery UI build than make sure _selectable_, _draggable_, _droppable_, _resizable_, _dialog_, _slider_ and _tabs_ are included.

```html
<link rel="stylesheet" type="text/css" href="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.4/themes/smoothness/jquery-ui.css" />
<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/1.12.0/jquery.min.js"></script>
<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.4/jquery-ui.min.js"></script>
```

#### elFinder

Include elFinder CSS and JS files.

```html
<link rel="stylesheet" type="text/css" media="screen" href="css/elfinder.min.css">
<script type="text/javascript" src="js/elfinder.min.js"></script>

<!-- Mac OS X Finder style for jQuery UI smoothness theme (OPTIONAL) -->
<link rel="stylesheet" type="text/css" media="screen" href="css/theme.css">
```

#### Translation (optional)

Include optional translation if needed. [List of available translations](https://github.com/Studio-42/elFinder/tree/master/js/i18n).

```html
<script type="text/javascript" src="js/i18n/elfinder.ru.js"></script>
```

#### Initialize file manager

Create elFinder on your page.

```html
<script type="text/javascript" charset="utf-8">
	$().ready(function() {
		var elf = $('#elfinder').elfinder({
			// lang: 'ru',             // language (OPTIONAL)
			url : 'php/connector.php'  // connector URL (REQUIRED)
		}).elfinder('instance');			
	});
</script>

<!-- Element where elFinder will be created (REQUIRED) -->
<div id="elfinder"></div>
```

**Note:** by default connector file name ends with `-dist`, you need to remove (rename) it first. This is done to prevent security issue with default elFinder install.

For more advanced options check available [[client configuration options]] and [[connector configuration options]].

See the full [html example](https://github.com/Studio-42/elFinder/blob/master/elfinder.html).
