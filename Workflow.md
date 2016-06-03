## Compiling files with dotc

From sbt:
```
run <OPTIONS> <FILE>
```

From terminal:

```
$ ./bin/dotc <OPTIONS> <FILE>
```

Here are some useful debugging <OPTIONS>:
* `-Xprint:all` or `-Xprint:PHASE1,PHASE2,...` -- you can find phase names by searching the `src/dotty/tools/dotc/transform/` for `phaseName`
* `-Ylog:all` or `-Ylog:PHASE1,PHASE2,...`
* `-Ycheck:all` types the AST after each phase (the tests do this)

Orthogonally, change some `NoPrinter` to `new Printer` in `src/dotty/tools/dotc/config/Printers.scala` to have more output, specially ones defined by the nice `traceIndented` in the code (cf. `TypeComparer#isSubtype` for example).

## Running tests
You'll need to get the Scala 2 sources first, since one of the test compiles part of the standard library:
```
git clone -b dotty-library https://github.com/DarkDimius/scala.git ./scala-scala
```
Then from sbt:
```
partest --show-diff --verbose
```

### Running single tests

Running a single test assumes that you've already run the test-suite once (e.g. `partest`).
To test a specific test `tests/x/y.scala` (for example `tests/pos/t210.scala`): 

    runPartestRunner --show-diff --verbose tests/partest-generated/x/y.scala


## Type Stealer

There is no power mode for the repl yet, but you can inspect types with the type stealer:
```
$ ./bin/dotc -repl
scala> import test.DottyTypeStealer._; import dotty.tools.dotc.core._; import Contexts._,Types._;
```

Now, you can define types and access their representation. For example:
```
scala> val s = stealType("class O { type X }", "O#X")
scala> implicit val ctx: Context = s._1
scala> val t = s._2(0)
t: dotty.tools.dotc.core.Types.Type = TypeRef(TypeRef(ThisType(TypeRef(NoPrefix,<empty>)),O),X)
scala> val u = t.asInstanceOf[TypeRef].underlying
u: dotty.tools.dotc.core.Types.Type = TypeBounds(TypeRef(ThisType(TypeRef(NoPrefix,scala)),Nothing), TypeRef(ThisType(TypeRef(NoPrefix,scala)),Any))
```

# Pretty-printing

Many objects in the dotc compiler implement a `Showable` trait (e.g. `Tree`, `Symbol`, `Type`). These objects may be prettyprinted using the `.show` method