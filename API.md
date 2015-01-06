# API (v0.2)

### Index
* [Public Methods](https://github.com/amagura/bebopt/wiki/API#Public)
* [Terminology](https://github.com/amagura/bebopt/wiki/API#Terminology)
---

# Public Methods
All public methods are guaranteed to return a reference to `this`, or raise an exception on misuse.

## `.usage([text])`
Sets the usage text that is printed out, just before the help text, by [printHelp](https://github.com/amagura/bebopt/wiki/API#printHelp)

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

