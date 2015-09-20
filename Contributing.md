[Contact me](../../) first so I'm at least aware that you're planning on contributing.

##Dependencies
1. [Node.js](https://nodejs.org/)
2. r.js (`npm install -g r.js`)
3. AMDclean (`npm install amdclean --save-dev`)

##Guidelines
* Each module's code should pass [JSLint](http://www.jslint.com) with no options. The only global variable allowed is `define`.
* Modules are developed using [RequireJS](http://requirejs.org/). require.js is already available in the [tests](../tree/master/tests) directory.
* Commit messages must be detailed, and must list and explain the reason for each change.

##Steps Before Issuing a Pull Request
1. If you added a module, add a file for it in the [tests/modules] directory, using the same format as the existing modules.
2. If you added functions to a module, add thorough tests for the new functions in the module's file in the [tests/modules] directory. typicaljs uses [QUnit](http://qunitjs.com) for unit testing.
3. Open [tests/index.html](../tree/master/tests/index.html) in a web browser and make sure that all tests pass.
4. If you added a module, add lines for it to [build.sh], using the same format as the existing lines. Then, add a directory and build files for it in the [build/modules](../tree/master/build/modules) directory, using the same format as the existing modules.
5. Increment the version number in [build/wrap.start](../tree/master/build/wrap.start) in accordance with [Semantic Versioning](http://semver.org/).
6. Run [build.sh].

<!--Link Shortcuts-->
[tests/modules]: ../tree/master/tests/modules
[build.sh]: ../tree/master/build/build.sh