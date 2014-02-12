### Member Lookup

`tpe.member(name)` now returns a `Denotation`, not a `Symbol`. If no member is found it returns `NoDenotation` (instead of `NoSymbol).


### Logging, Error Reporting, Failures

Debugging during development / debugging: instead of `Predef.println`, use `dotc.config.Printers.somePrinter.println` [Printers.scala](https://github.com/lampepfl/dotty/blob/master/src/dotty/tools/dotc/config/Printers.scala). Printers can be easily added, enabled and disabled without changing command line arguments.

```scala

  val default: Printer           = new Printer   // new Printer => print
  val core: Printer              = noPrinter     // noPrinter   => shut up
  ...
```

There are various kinds of logging
  * Errors, warnings, etc: `ctx.inform`, `ctx.warning`, `ctx.error`, etc.
  * Log messages displayed under `-Ylog:phase`: `log(msg)` in scalac => `ctx.log(msg)` in dotc
  * Debug-Log messages displayed under `-Ydebug -Ylog:phase`: `debuglog(msg)` in scalac => `ctx.debuglog(msg)` in dotc
  * Assertions: `assert(invariant)`
  * Fatal errors: `abort(msg)` in scalac => `throw new dotty.tools.dotc.FatalError(msg)` in dotc

