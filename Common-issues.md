# Performance issues

## Large folders

elFinder can get slow when displaying folders with hundreds or thousands of images. Especially if your server has relatively slow IO this can be caused by slow MIME type detection. See [this issue](https://github.com/Studio-42/elFinder/issues/2275) for example.

To improve performance here you can change the default detection method which can decrease load time for large folders 20-fold:

[`'mimeDetect'=>'mime_content_type'`](https://github.com/Studio-42/elFinder/wiki/Connector-configuration-options-2.1#mimeDetect)
