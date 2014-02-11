Printers are in https://github.com/lampepfl/dotty/blob/master/src/dotty/tools/dotc/config/Printers.scala. You can enable or disable them at will:
```scala

  val default: Printer           = new Printer   // new Printer => print
  val core: Printer              = noPrinter     // noPrinter   => shut up
  ...
```