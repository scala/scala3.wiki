## This Month in Dotty

This page is an attempt at providing a write-up of what happened in Dotty every month, inspired by [This Week in Rust](https://this-week-in-rust.org). The proposed workflow is to collaborate on the write-up on this wiki page, then publish it on a blog and reset the wiki page every month.

### Phantom types
The main motivation behind the phantom types is to provide zero overhead proof static evidences. We already have such kind of static evidences with `=:=` and `<:<` but without true phantom types are materialized in runtime even though they are never used. In the future we also intend to use these evidences to model function capabilities such as a `CanThrow[E]` evidence which would make a function explicitly ask permission to be able to throw some exception.

Phantom classes are types for which instances have no runtime use, as such they are safely erasable by design. For this purpose the phase `PhantomRefErasure` will remove all term references that derive from `PantomAny`. `PhantomDeclErasure` will remove all classes/traits that extends `PhantomAny` and members that return a Phantom type.

The lattice bounded by `PhantomAny` and `PhantomNothing` is completely disjoint of the runtime types (`Any`/`Nothing`). Therefore if `PhantomNothing <: P <: PhantomAny` then `Nothing <: P <: Any` is false. Conversely if `Nothing <: T <: Any` then `PhantomNothing <: T <: PhantomAny` is false.

```
           +-----+                           +------------+
           | Any |                           | PhantomAny |
    +------+-----+----+               +------+-+----------+-----+
    |                 |               |        |                |
+---v----+       +----v---+        +--v--+  +--v--+      +------v-----+
| AnyRef |       | AnyVal |        | =:= |  | <:< |      | Capability |
+---+----+       +----+---+        +--+--+  +----++      +------+-----+
    |                 |               |          |              |
 +--v---+             |               |          |              |
 | Null |             |               |          |              |
 +------+             |               |          |              |
    |                 |               |          |              |
    +-------+   +-----+               +-------+  |       +------+
            |   |                             |  |       |
         +--v---v--+                       +--v--v-------v--+
         | Nothing |                       | PhantomNothing |
         +---------+                       +----------------+
```

`PhantomRefErasure` will remove:
* Parameters that are subtype of `PhantomAny`.
* Arguments that are subtype of `PhantomAny`.
* Calls to functions that return a value of subtype of `PhantomAny`.
* Functions definitions that return a subtype of `PhantomAny` are not modified even if they have phantom parameters. These are handled by `PhantomDeclErasure`.

`PhantomDeclErasure` will remove:
* Value or method definitions that return a value of a subtype of `PhantomAny`.
* Classes and traits that extend `PhantomAny`.

Additional restrictions:
* Expressions of phantom types can not be used in statement position.
* Expressions of phantom types can not be if branching expressions `if`, `match` and `try`.
* Cannot use 'return' on phantom objects.
* `val`, `lazy val` and `var` cannot hold phantom values.
* `def`, `val`, `lazy val` and `var` cannot be used in phantom classes.
  Phantom modules can define `def` if they return return a phantom.
  It is still possible to implement methods on phantom classes using implicit classes.
* Instantiation of anonymous phantom classes is disallowed.


### Direct higher-kinded types implementation
...

### Dottydoc

The dotty version of Scaladoc was implemented by [@felixmulder](http://github.com/felixmulder) during his Google Summer of Code project. It differs from the old way Scaladoc worked in some ways - but supports most of its features. It is also much faster - taking only 20 seconds to generate documentation for the standard library.

The new architecture enables the user to specify a template and resources to be used when generating the static site - or it can produce a JSON representation of the documented library.

```
                         source files
                               |
                               v
                       +--------------+
 (template) -------->  |              |
                       |   dottydoc   | -----> JSON/html
[resources] -------->  |              |
                       +--------------+

(...) == optional file
[...] == optional list of files
```

The templating language currently supported is Mustache, you can find a more complete explanation of the new tool in the related [PR](https://github.com/lampepfl/dotty/pull/1453).

### Exhaustivity and redundancy check

Exhaustivity and redundancy check of pattern matching is implemented ([#1364](https://github.com/lampepfl/dotty/pull/1364)). This implementation is a complete rewrite, which is simpler than the current implementation in Scala. The initial testing shows that it fixes many [open issues](https://github.com/lampepfl/dotty/pull/1364) about GADTs and path-dependent types. Interested readers can find more details [here](https://dl.dropboxusercontent.com/u/54580502/patmat-scala16.pdf).

### Error messages improvements
...

### Tree printing improvements (`-Xprint-diff`)
* Now `-Xprint` will not print the tree at some phase if it has not changed since the last print.
* In addition to `-Xprint`, one can add `-Xprint-diff` to print in green the parts of the tree string that have changed. There is also `-Xprint-diff-del` which does the same as `-Xprint-diff` and in addition prints in red the parts of the tree that were replaced or deleted.