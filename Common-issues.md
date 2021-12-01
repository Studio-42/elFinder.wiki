# Performance issues

## Large folders

elFinder can get slow when displaying folders with hundreds or thousands of images. Especially if your server has relatively slow IO this can be caused by slow MIME type detection. See https://github.com/Studio-42/elFinder/issues/2275#issuecomment-355627266

To improve performance here you can change the default detection method:

[`'mimeDetect'=>'mime_content_type'`](https://github.com/Studio-42/elFinder/wiki/Connector-configuration-options-2.1#mimeDetect)
