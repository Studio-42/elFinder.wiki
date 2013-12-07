Sometimes you need to describe files, for example if you are integrating elFinder with an enterprise document management system. This howto will show how to extend elFinder to show a file description gotten from external source.

1. Add command for getting/setting description to volume driver.  In this example using a file named elFinderVolumeMyDrive.class.php.

```php
<?php

class elFinderVolumeMyDriver extends elFinderVolumeLocalFileSystem {
  public function desc($target, $newdesc = NULL) {
      $path = $this->decode($target);  // get readable path from hash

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
Replace GetYourCoolDescription($target) and WriteYourCoolDescription($target, $newdesc) with real code for getting/setting the description from external source.

2. Register the command in the elFinder object.  In this example using a file named myelFinder.class.php.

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

3. Include these extended files (elFinder subclass and custom volume driver) in the connector.

```php
<?php
include_once dirname(__FILE__).DIRECTORY_SEPARATOR.'elFinderConnector.class.php';
include_once dirname(__FILE__).DIRECTORY_SEPARATOR.'elFinder.class.php';
include_once dirname(__FILE__).DIRECTORY_SEPARATOR.'elFinderVolumeDriver.class.php';
include_once dirname(__FILE__).DIRECTORY_SEPARATOR.'elFinderVolumeLocalFileSystem.class.php';
// don't forget our new included files
include_once dirname(__FILE__).DIRECTORY_SEPARATOR.'elFinderVolumeMyDrive.class.php';
include_once dirname(__FILE__).DIRECTORY_SEPARATOR.'elmyFinder.class.php';

$opts = array( 
 'roots' => array(
    array(
      'driver' => 'MyDriver',  // use my custom volume driver
      'path' => '/tmp/myfiles',
      'URL' => 'http://example.com/my-files/',
    ),
 ),
);

$connector = new elFinderConnector(new elmyFinder($opts), true);  // instantiate using our custom elFinder object
$connector->run();
```

4. Edit js/commands/info.js and extend it with following code using the new connector command to get/set description

```javascript
// add a 'desc' item to the 'msg' variable near the top of the file
        msg = {
            calc : fm.i18n('calc') ,
            size : fm.i18n('size') ,
            unknown : fm.i18n('unknown') ,
            path : fm.i18n('path') ,
            aliasfor : fm.i18n('aliasfor') ,
            modify : fm.i18n('modify') ,
            perms : fm.i18n('perms') ,
            locked : fm.i18n('locked') ,
            dim : fm.i18n('dim') ,
            kind : fm.i18n('kind') ,
            files : fm.i18n('files') ,
            folders : fm.i18n('folders') ,
            items : fm.i18n('items') ,
            yes : fm.i18n('yes') ,
            no : fm.i18n('no') ,
            link : fm.i18n('link') ,
            desc: fm.i18n('desc') // our new property
        };
```
```javascript
// add the dialog control markup after the 3 'content.push' lines in the middle of the file
var editDesc = true;
var desc = '<div id="elfinder-fm-file-desc">' + msg.calc + '</div>';        
if (editDesc)  {    
	desc  = '<textarea cols="20" rows="5" id="elfinder-fm-file-desc" class="ui-widget ui-widget-content" disabled="true" >' + msg.calc + '</textarea><input type="button" id="elfinder-fm-file-desc-btn-save" value="' + fm.i18n('btnSave') + '" />';
}

content.push(row.replace(l, 'Description').replace(v , desc));
        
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
```javascript
// just above the 'Load Thumbnail' code
    if (editDesc) {
      var inputDesc = $('#elfinder-fm-file-desc', dialog);
      var btnSave = $('#elfinder-fm-file-desc-btn-save', dialog).button();
      
      btnSave.click(function() {
        fm.lockfiles({files : [file.hash]});
        fm.request({
          data   : {cmd : 'desc', target : file.hash, content : inputDesc.val()},
          notify : {type : 'desc', cnt : 1}
          })
					.always(function() {
						fm.unlockfiles({files : [file.hash]})
					});
      });
    }
```
Full extended info command source code can be found at [http://drupalcode.org/project/elfinder.git/blob/refs/heads/7.x-2.x:/js/info.js](http://drupalcode.org/project/elfinder.git/blob/refs/heads/7.x-2.x:/js/info.js)

4. Finally, initialize the client using the following:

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