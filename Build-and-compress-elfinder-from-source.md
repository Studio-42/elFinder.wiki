## Requirements

elFinder build system is based on [Node.js](http://nodejs.org/), it must be installed on your computer. Also you will need [npm](http://npmjs.org/) - a package manager for node, to install build tools.

_Tested with nodejs 0.4.x and 0.6.x on Linux and Mac OS X. Should also work on Windows with latest nodejs, but it's not tested much._

After you have nodejs and npm installed next is to install build tools:

* Build tool:    [jake](https://github.com/mde/jake)
* JS compressor: [UglifyJS](https://github.com/mishoo/UglifyJS)
* CSS optimizer: [CSSO](https://github.com/afelix/csso)

Install them using next commands (or see install guides for each of them on the sites above):

```
npm install jake
npm install uglify-js@1
npm install csso@1
```

## Building elFinder

Get the latest sources from github: `git clone git://github.com/Studio-42/elFinder.git`

Enter elFinder directory `cd elFinder`

Set npm paths for nodejs (this is needed for nodejs to find npm modules):

    export NODE_PATH=`npm root`

Run `jake -C ./build elfinder`, elFinder will be build inside _build_ directory (make sure you have created this directory before running jake), css and js files will be minified.

After build you can pack release by running `jake -C ./build release`, you will find .tar.gz and .zip files in `./build/pkg` directory

For more info run `jake` and `jake --tasks`