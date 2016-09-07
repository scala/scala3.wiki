## This Month in Dotty

This page is an attempt at providing a write-up of what happened in Dotty every month, inspired by [This Week in Rust](https://this-week-in-rust.org). The proposed workflow is to collaborate on the write-up on this wiki page, then publish it on a blog and reset the wiki page every month.

### Phantom types
...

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