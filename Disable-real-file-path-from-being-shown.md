This is a replacement for for the `FileURL` option in the 1.x (old version). This option will disable any associations with your real file path and mask it with the connector.php script. Instead of example/path/file.jpg link being shown to client, they will get connector.php?cmd=file&target=whateverhashtofilepath. 

Example: 

```php
$opts = array(
	// 'debug' => true,
	'roots' => array(
		array(
			'driver'        => 'LocalFileSystem',   // driver for accessing file system (REQUIRED)
			'path'          => '../files/',         // path to files (REQUIRED)

		           // root url (DISABLE IT BY COMMENTING THE FOLLOWING LINE OUT.)
		     // 'URL'           => dirname($_SERVER['PHP_SELF']) . '/../files/', // URL to files (REQUIRED)
			'accessControl' => 'access'             // disable and hide dot starting files (OPTIONAL)
		)
	)
);
```