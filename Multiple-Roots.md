If you would like to add more than one root directory like the one in shown in [demo](http://elfinder.org/), just `mount` another set of driver and name it `LocalFileSystem` on your opts inside connector.php

Example:

```php
<?php

$opts = array(
	'roots' => array(
		array(
			'driver'        => 'LocalFileSystem',        // driver for accessing file system (REQUIRED)
			'path'          => 'path/to/files/root',     // path to files (REQUIRED)
			'URL'           => 'http://www.localhost.com/files/root/',   // URL to files (REQUIRED)
			'alias'  => 'Root',   // The name to replace your actual path name. (OPTIONAL)
			'accessControl' => 'access'   // disable and hide dot starting files (OPTIONAL)
		),
		array(
			'driver'        => 'LocalFileSystem',   // driver for accessing file system (REQUIRED)
			'path'          => 'path/to/files/second_root',         // path to files (REQUIRED)
			'URL'           => 'http://www.localhost.com/files/second_root/', // URL to files (REQUIRED)
			'alias'  => 'Secondary Root',    // The name to replace your actual path name. (OPTIONAL)
			'accessControl' => 'access'     // disable and hide dot starting files (OPTIONAL)
		)
	)
);
```


Discussion:
[[https://github.com/Studio-42/elFinder/issues/98#issuecomment-1866035]]