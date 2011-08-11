http://elfinder.org/forum/#/20110811/integration-with-tinymce-inline-788796

In the TinyMCE init code, add the following line:

```javascript
file_browser_callback : 'elFinderBrowser'
```

Then add the function (change the script url to the correct file):

```javascript
function elFinderBrowser (field_name, url, type, win) {
     var cmsURL = '/elfinder/elfinder.html';    // script URL - use an absolute path!
     tinyMCE.activeEditor.windowManager.open({
           file : cmsURL,
           title : 'elFinder 2.0',
           width : 900,  
           height : 450,
           resizable : "yes",
           inline : "yes",  // This parameter only has an effect if you use the inlinepopups plugin!
           popup_css : false, // Disable TinyMCE's default popup CSS
           close_previous : "no"
       }, {
           window : win,
           input : field_name
       });
       return false;
}
```
Then edit the elfinder.html file (and set the correct path to tiny_mce_popup.js:

```javascript
<!-- TinyMCE Popup class (REQUIRED) -->
        <script type="text/javascript" src="path/to/tiny_mce/tiny_mce_popup.js"></script>
   <!-- elFinder initialization (REQUIRED) -->
        <script type="text/javascript">
            var FileBrowserDialogue = {
                init : function () {
                    // Here goes your code for setting your custom things onLoad.
                },
                mySubmit : function (URL) {
                    
                    var win = tinyMCEPopup.getWindowArg("window");

                    // insert information now
                    win.document.getElementById(tinyMCEPopup.getWindowArg("input")).value = URL;

                    // are we an image browser
                    if (typeof(win.ImageDialog) != "undefined") {
                        // we are, so update image dimensions...
                        if (win.ImageDialog.getImageData)
                            win.ImageDialog.getImageData();

                        // ... and preview if necessary
                        if (win.ImageDialog.showPreviewImage)
                            win.ImageDialog.showPreviewImage(URL);
                    }

                    // close popup window
                    tinyMCEPopup.close();
                }
            }

            tinyMCEPopup.onInit.add(FileBrowserDialogue.init, FileBrowserDialogue);
            $().ready(function() {
                var elf = $('#elfinder').elfinder({
                    // lang: 'ru',             // language (OPTIONAL)
                    url : 'php/connector.php',  // connector URL (REQUIRED)
                    getfile : {
                        onlyURL : true,
                        multiple : false,
                        folders : false
                    },
                    getFileCallback : function(url) {
                        path = url.path;
                        FileBrowserDialogue.mySubmit(path);
                    }                     
                }).elfinder('instance');            
            });
        </script>
```