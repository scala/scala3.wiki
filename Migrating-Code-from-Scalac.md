### Member Lookup

`tpe.member(name)` now returns a `Denotation`, not a `Symbol`. If no member is found it returns `NoDenotation` (instead of `NoSymbol).


### Logging

* `debuglog(msg)` => `Printers.somePrinter.println(msg)`