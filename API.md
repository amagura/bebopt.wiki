# API (v0.2)

### Index
* [Public Methods](https://github.com/amagura/bebopt/wiki/API#Public-Methods)
* [Terminology](https://github.com/amagura/bebopt/wiki/API#Terminology)

---

# Public Methods
All public methods are guaranteed to return a reference to `this`, or raise an exception on misuse.

## .usage(string)
> Sets `this._usage` to `string`; it is the first thing printed by [printHelp](https://github.com/amagura/bebopt/wiki/API#printHelp)

#### Example:
```javascript
var argv = Bebopt
  .usage('hello')
  .sO('h', '\tprint this message and exit', function() {
     this.printHelp();
     process.exit(0);
  }).parse();
/**
hello
   -h    print this message and exit
**/
```

## .help(string)
> Sets the current [parent](https://github.com/amagura/bebopt/wiki/API#parents) option's help-text to `string`.

## .sO(opt-name, callback, help-text)
> Creates a short option object with the name `opt-name`, and the properties `callback` and `help-text`.<br />
> `callback` and `help-text` can be passed in any order as long as they appear after `opt-name`.<br />
> If `callback` is omitted, then the option object will be created as a [child](https:/github.com/amagura/bebopt/wiki/API#children).

## .lO(opt-name, callback, help-test)
> Creates a long option object.  see [.sO](https://github.com/amagura/bebopt/wiki/API#soopt-name-callback-help-text) for more details.

