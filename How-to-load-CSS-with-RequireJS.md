## Why does not customized CSS apply?

When loading elFinder using RequireJS, "css/elfinder.min.css" and "css/theme.css" are automatically loaded. However, since it is loaded after CSS to load in HTML, it looks different from the expected display.

## Solutions (Example to load "themes/moono/css/theme.css")
### Case . 1
Use client configuration `cssAutoLoad` to load additional CSS.

e.g.
```javascript
opts = {
    cssAutoLoad : ['themes/moono/css/theme.css'], // Array of additional CSS URLs
    url : 'php/connector.minimal.php', // connector URL (REQUIRED)
    lang: lang                         // auto detected language (optional)
}
```

### Case . 2

Disable `cssAutoLoad` and load css in html source.

```javascript
opts = {
    cssAutoLoad : false, // Disable CSS auto loading
    url : 'php/connector.minimal.php', // connector URL (REQUIRED)
    lang: lang                         // auto detected language (optional)
}
```

**In HTML source**
```html
<link rel="stylesheet" href="css/elfinder.min.css" type="text/css">
<link rel="stylesheet" href="css/theme.css" type="text/css">
<link rel="stylesheet" href="themes/moono/css/theme.css" type="text/css">
```