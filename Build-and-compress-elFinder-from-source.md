## Requirements

elFinder build system is based on [Node.js](http://nodejs.org/), it must be installed on your computer. Also you will need [npm](http://npmjs.org/) - a package manager for node, to install build tools.

_Tested with nodejs 0.10.x and up (0.12, 4.x, 5.x) on Linux and Mac OS X. Should also work on Windows, but it's not tested much._

After you have nodejs and npm installed next is to install build tools:

* Build tool:    [jake](https://github.com/jakejs/jake)
* JS compressor: [UglifyJS](https://github.com/mishoo/UglifyJS2)
* CSS optimizer: [CSSO](https://github.com/css/csso)

Get the latest elFinder sources from github: `git clone git://github.com/Studio-42/elFinder.git`

Enter elFinder directory `cd elFinder`

Simply run `npm install` to install build tools. By default npm installs packages into `node_modules` directoy.

## Building elFinder

Run `npm run build`, it will build elFinder inside _build_ directory. CSS and JS files will be composed into single files and minified.

### Advanced

If you want to dig into elFinder build process you can install _jake_ globally by running `npm install -g jake` or execute it directly from `./node_modules/.bin/jake`.

For more info run `jake` and `jake --tasks`