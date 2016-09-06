## This Month in Dotty

This page is an attempt at providing a write-up of what happened in Dotty every month, inspired by [This Week in Rust](https://this-week-in-rust.org). The proposed workflow is to collaborate on the write-up on this wiki page, then publish it on a blog and reset the wiki page every month.

### Phantom types
...

### Direct higher-kinded types implementation
...

### Dottydoc

The dotty version of Scaladoc was implemented
by [@felixmulder](http://github.com/felixmulder) during his Google
Summer of Code project. It differs from the old way Scaladoc worked
in some ways - but supports most of its features. It is also much
faster - taking only 20 seconds to generate documentation for the
standard library.

The new architecture enables the user to specify a template and resources to
be used when generating the static site - or it can produce a JSON
representation of the documented library.

```text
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

The templating language currently supported is Mustache, you can find
a more complete explanation of the new tool in the related
[PR](https://github.com/lampepfl/dotty/pull/1453).

### Error messages improvements
...

### Tree printing improvements (`-Xprint-diff`)
...