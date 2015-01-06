# API - v0.2

### Requiring
Loading Bebopt into the current scope is done the same way as you load other modules.

```javascript
var Bebopt = require('bebopt'); // Bebopt exports a class.
```
***
# Concepts
## Parent and Child references
* Parent references are _options defined ***with*** a callback_.
* Child references are _options defined ***without*** a callback_.

Parent references are created when:
 * an option is defined __with__ _a callback_
Child references are created when:  used when a succeeding option is defined _without_ a callback, and recycled when either `.help()` is called or another parent reference is created.

# Public Functions
All public functions are guaranteed to return a reference to `this`, or raise an exception on misuse.

## `.usage([text])`
Sets the usage text that is printed out just before the help text, if any.

```javascript
var argv = Bebopt
  .usage('hello')
  .sO('h', '\tprint this message and exit', function() {
     this.printHelp();
     process.exit(0);
  }).parse();
/*
hello
    -h    print this message and exit
*/
```

## `.help([text])`
Sets the preceding option's help-text to `text`.  Note, if the preceding option is a reference; the reference must have a parent.  Calling `.help()` resets the parent reference; calls to `.help()` should be the last call in a parent-child chain.

__NOT OK__:
```javascript
var args = new Bebopt()
  .shortOpt('h').help('text') // child with no parent
```

__OK__:
```javascript
var args = new Bebopt()
  .shortOpt('h', function() {}) // parent
  .shortOpt('?').help('text') // child
```

__NOT OK__:
```javascript
var args = newBebopt()
  .shortOpt('h', function() {}) // parent
  .shortOpt('?').help('text') // child
  .shortOpt('.') // orphan
  .shortOpt(',').help('text') // orphan
```

__OK

__NOTE__ calling `.usage()` 

```javascript
var Bebopt = new (require('bebopt'));

var args = Bebopt
.usage('Usage: ')
.app('