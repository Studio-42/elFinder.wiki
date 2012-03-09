Sometimes you need to describe files, for example, if you integrating elFinder with enterprise document management system. This howto will show how to extend elFinder to show file description gotten from external source.

1. Add command for getting/setting description to volume driver.

```php
<?php

class elFinderVolumeMyDriver extends elFinderVolumeLocalFileSystem {
  public function desc($target, $newdesc = NULL) {
    $path = $this->decode($target);

      $description = GetYourCoolDescription($target);

      if ($newdesc != NULL) {
        if (($rc = WriteYourCoolDescription($target, $newdesc) == 0) {
          return -1;
        }
      }
      else {
        return $description;
      }
    }
    return $newdesc;

}
```
Replace GetYourCoolDescription($target) and WriteYourCoolDescription($target, $newdesc) with real code for getting/setting description from external source.

2. Register command in connector

```php
<?php

class myelFinder extends elFinder {

  function __construct($opts) {
    parent::__construct($opts);
    /* Adding new command */
    $this->commands['desc'] = array('target' => TRUE, 'content' => FALSE);
  }

  protected function desc($args) {
    $target = $args['target'];
    $desc = $args['content'];
    $error = array(self::ERROR_UNKNOWN, '#' . $target);

    if (($volume = $this->volume($target)) == FALSE
            || ($file = $volume->file($target)) == FALSE) {
      return array('error' => $this->error($error, self::ERROR_FILE_NOT_FOUND));
    }

    $error[1] = $file['name'];

    if ($volume->commandDisabled('desc')) {
      return array('error' => $this->error($error, self::ERROR_ACCESS_DENIED));
    }

    if (($desc = $volume->desc($target, $desc)) == -1) {
      return array('error' => $this->error($error, $volume->error()));
    }

    return array('desc' => $desc);
  }
```
3. Initialize connector with extended volume driver

```php
<?php

$opts = array( 
 'roots' => array(

    array(
      'driver' => 'MyDriver',
      'path' => '/tmp/myfiles',
      'URL' => 'http://example.com/my-files/',
    ),
 ),
);

$fm = new myelFinder($opts);
```

4. Clone js/commands/info.js end extend it with following code which is using new connector command to get/set description

```javascript
var desc = '<div id="elfinder-fm-file-desc">' + msg.calc + '</div>';
        
if (editDesc)  {
      
	desc  = '<textarea cols="20" rows="5" id="elfinder-fm-file-desc" class="ui-widget ui-widget-content" disabled="true" >' + msg.calc + '</textarea><input type="button" id="elfinder-fm-file-desc-btn-save" value="' + fm.i18n('btnSave') + '" />';
}

content.push(row.replace(l, Drupal.t('Description')).replace(v , desc));
        
fm.request({
	data : {
		cmd : 'desc', 
		target : file.hash
		},
	preventDefault : true
})
.done(function(data) {
	var fieldDesc = dialog.find('#elfinder-fm-file-desc');
          
	if (editDesc)  {
		fieldDesc.val(data.desc || '');
		fieldDesc.removeAttr('disabled');
	} else {
		fieldDesc.empty();
		fieldDesc.html(data.desc || '');
	}
});
```

Full extended info command source code can be found at [http://drupalcode.org/project/elfinder.git/blob/refs/heads/7.x-2.x:/js/info.js](http://drupalcode.org/project/elfinder.git/blob/refs/heads/7.x-2.x:/js/info.js)

4. Initialize client as following:

```html
<script type="text/javascript" src="elfinder.min.js"></script>
<script type="text/javascript" src="info.js"></script>
<script type="text/javascript">

$().ready(function() {
  if (Drupal.settings.elfinder) {

    var elfinderOpts = {
      url : Drupal.settings.elfinder.connectorUrl,
      lang : Drupal.settings.elfinder.langCode,
      rememberLastDir : Drupal.settings.elfinder.rememberLastDir,
      closeOnEditorCallback : false
    }
	
    $('#finder').elfinder(elfinderOpts);
  }
});
</script>
```