## Requirements

elFinder build system is based on [Node.js](http://nodejs.org/) tools, that means you need nodejs 0.4.x (test with 0.4.7 and 0.4.11) to be installed on your computer. Also you will need [npm](http://npmjs.org/) - a package manager for node, to install build tools.

_Please note that currently nodejs 0.4.x works on Linux, Mac OS X and others unix-like operating systems. **It will not work on Windows**._

After you have nodejs and npm installed next is to install build tools:

* Build tool:    https://github.com/mde/jake
* JS compressor: https://github.com/mishoo/UglifyJS/
* CSS optimizer: https://github.com/afelix/csso

Install them using next commands (or see install guides for each of them on the sites above):

```
npm -g install jake
npm -g install uglify-js
npm -g install csso
```

_Note: `-g` flag is used to install module globally on your system, that will require root privileges, you can omit for local install._

## Building elFinder

Get the latest sources from github: `git clone git://github.com/Studio-42/elFinder.git`

Enter elFinder directory `cd elFinder`

Run `jake -C ./build elfinder`, elFinder will be build inside _build_ directory, css and js files will be minified.

For more info run `jake` and `jake --tasks`