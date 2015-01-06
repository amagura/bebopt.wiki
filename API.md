# API (v0.2)

### Index
* [Public Methods](https://github.com/amagura/bebopt/wiki/API#Public-Methods)
* [Terminology](https://github.com/amagura/bebopt/wiki/API#Terminology)

---

# Public Methods
All public methods are guaranteed to return a reference to `this`, or raise an exception on misuse.

### .usage(string)
> Sets `this._usage` to `string`; it is the first thing printed by [printHelp](https://github.com/amagura/bebopt/wiki/API#printHelp)

#### Example:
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
## Methods for defining options `.sO(OPT-NAME, CB, HELP-STRING)` or `.sO(OPT-NAME, HELP-STRING, CB)`

