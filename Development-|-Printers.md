Printers are in https://github.com/lampepfl/dotty/blob/master/src/dotty/tools/dotc/config/Printers.scala. You can enable or disable them at will:
```
  val default: Printer = new Printer // new Printer => print
  val core: Printer = noPrinter      // noPrinter   => shut up
  val typr: Printer = noPrinter
  val constr: Printer = noPrinter
  val overload: Printer = noPrinter
  val implicits: Printer = noPrinter
  val implicitsDetailed: Printer = noPrinter
  val subtyping: Printer = noPrinter
  val unapp: Printer = noPrinter
  val completions = noPrinter
  val gadts = noPrinter
```