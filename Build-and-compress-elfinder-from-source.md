## Requirements

elFinder build system is based on [Node.js](http://nodejs.org/) tools, that means you need nodejs 0.4.x (test with 0.4.7 and 0.4.11) to be installed on your computer. Also you will need [npm](http://npmjs.org/) - a package manager for node, to install build tools.

_Please note that currently nodejs 0.4.x works on Linux, Mac OS X and others unix-like operating systems. **It will not work on Windows**, nodejs 0.5.x is not tested yet._

After you have nodejs and npm installed next is to install build tools:

* Build tool:    https://github.com/mde/jake
* JS compressor: https://github.com/mishoo/UglifyJS/
* CSS optimizer: https://github.com/afelix/csso

Install them using next commands (or see install guides for each of them on the sites above):

```
npm install jake
npm install uglify-js
npm install csso
```

## Building elFinder

Get the latest sources from github: `git clone git://github.com/Studio-42/elFinder.git`

Enter elFinder directory `cd elFinder`

Set npm paths for nodejs (this is needed for nodejs to find npm modules)

    export NODE_PATH=`npm root`

Run `jake -C ./build elfinder`, elFinder will be build inside _build_ directory (make sure you have created this directory before running jake), css and js files will be minified.

For more info run `jake` and `jake --tasks`