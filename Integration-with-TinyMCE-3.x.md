In the TinyMCE init code, add the following line:

```javascript
file_browser_callback : 'elFinderBrowser'
```

Then add the function (change the script url to the correct file):

```javascript
function elFinderBrowser (field_name, url, type, win) {
  var elfinder_url = '/elfinder/elfinder.html';    // use an absolute path!
  tinyMCE.activeEditor.windowManager.open({
    file: elfinder_url,
    title: 'elFinder 2.0',
    width: 900,  
    height: 450,
    resizable: 'yes',
    inline: 'yes',    // This parameter only has an effect if you use the inlinepopups plugin!
    popup_css: false, // Disable TinyMCE's default popup CSS
    close_previous: 'no'
  }, {
    window: win,
    input: field_name
  });
  return false;
}
```

Create (or edit) *elfinder.html* file. Include jQuery, jQuery UI, elFinder and include `tiny_mce_popup.js`

```html
<!-- Include jQuery, jQuery UI, elFinder (REQUIRED) -->

<!-- TinyMCE Popup class (REQUIRED) -->
<script type="text/javascript" src="path/to/tiny_mce/tiny_mce_popup.js"></script>

<script type="text/javascript">
  var FileBrowserDialogue = {
    init: function() {
      // Here goes your code for setting your custom things onLoad.
    },
    mySubmit: function (URL) {
      var win = tinyMCEPopup.getWindowArg('window');

      // pass selected file path to TinyMCE
      win.document.getElementById(tinyMCEPopup.getWindowArg('input')).value = URL;

      // are we an image browser?
      if (typeof(win.ImageDialog) != 'undefined') {
        // update image dimensions
        if (win.ImageDialog.getImageData) {
          win.ImageDialog.getImageData();
        }
        // update preview if necessary
        if (win.ImageDialog.showPreviewImage) {
          win.ImageDialog.showPreviewImage(URL);
        }
      }

      // close popup window
      tinyMCEPopup.close();
    }
  }

  tinyMCEPopup.onInit.add(FileBrowserDialogue.init, FileBrowserDialogue);

  $().ready(function() {
    var elf = $('#elfinder').elfinder({
      // set your elFinder options here
      url: 'php/connector.php',  // connector URL
      getfile: {
        onlyURL: true,
        multiple: false,
        folders: false
      },
      getFileCallback: function(url) { // editor callback
        path = url.path;
        FileBrowserDialogue.mySubmit(path); // pass selected file path to TinyMCE 
      }
    }).elfinder('instance');      
  });
</script>
```

### Discussion
http://elfinder.org/forum/#/20110811/integration-with-tinymce-inline-788796