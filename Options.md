# elFinder 2.x Options

This is a list of the available options for elFinder, along with their default values. Options are specified by passing an object with certain properties into the first argument of $.elfinder(). Example:

```javascript
var elfOptions = {
    url: 'php/connector.php',
    lang: 'en'
}
var elf = $('#elfinder').elfinder(elfOptions).elfinder('instance');   
```

**Note:** This page is in progress and as such will not list everything. For further documentation, see inside the `js/elFinder.options.js` file.

## requestType

The AJAX request type. Available choices are `post` and `get`.

**Data type:** string

**Default value:** `get`

## dragUploadAllow

Allow to drag and drop to upload files.

**Data type:** string

**Default value:** `auto`

## customData

Data to append to all requests and to upload files. These can be any extra data that must be passed to the connector script. For example, you could use these to pass authentication information.

**Data type:** object

**Default value:** `{}`

## lang

The interface lang to use. Can currently be one of the following: `ar`, `cs`, `de`, `en`, `fr`, `jp`, `nl`, `pt_BR`, `ru`

**Data type:** string

**Default value:** `en`