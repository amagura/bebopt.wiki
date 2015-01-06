# API (v0.2)

### Index
* [Public Methods](https://github.com/amagura/bebopt/wiki/API#public-methods)
* [Terminology](https://github.com/amagura/bebopt/wiki/API#terminology)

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
> Creates a short option object with the name `opt-name`, and the properties `callback` and `help-text`, which may be passed in any order so long as they come after `opt-name`.<br />
> If `callback` is omitted, then the option object will be created as a [child](https://github.com/amagura/bebopt/wiki/API#children).

## .shortOption(opt-name, callback)
> Creates a short option.  If `callback` is omitted, then option is created as a [child](https://github.com/amagura/bebopt/wiki/API#children)

## .shortOpt
> an alias to `.shortOption`

## .lO(opt-name, callback, help-text)
> Creates a long option object.  see [.sO](https://github.com/amagura/bebopt/wiki/API#soopt-name-callback-help-text) for more details.

## .longOption(opt-name, callback)
> Creates a long option. If `callback` is omitted, then option is considered a [child](https://github.com/amagura/bebopt/wiki/API#children).

## .longOpt
> an alias to `.longOption`

# Terminology
### Parents
An option is considered a _valid_ parent option if it:

1. has a callback

Each time a valid parent option is created, the global parent-ref is set.

The global parent-ref is no longer valid after `.help()` has been called on it or its child.

A parent can only have one child.

Each parent has a copy of its child.

### Children
An option is considered a _valid_ child option if it:

1. has no callback
2. has a _valid_ parent option preceding it

A child can only have one parent.  <sup>sorry it's a cruel world :P</sup>

Each child option has a copy of its parent option in the current version.  And by copy, I mean a direct copy.  A direct change to `parent` changes the child's copy of `parent`.