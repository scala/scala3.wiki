## Running

From sbt:
```
run <OPTIONS> <FILE>
```

Here are some useful debugging <OPTIONS>:
* `-Xprint:all` or `-Xprint:PHASE1,PHASE2,...` -- you can find phase names by searching the `src/dotty/tools/dotc/transform/` for `phaseName`
* `-Ylog:all` or `-Ylog:PHASE1,PHASE2,...`
* `-Ycheck:all` types the AST after each phase (the tests do this)

Orthogonally, change some `NoPrinter` to `new Printer` in `src/dotty/tools/dotc/config/Printers.scala` to have more output, specially ones defined by the nice `traceIndented` in the code (cf. `TypeComparer#isSubtype` for example).

## Running the test suite
You'll need to get the Scala 2 sources first, since one of the test compiles part of the standard library:
```
git clone -b dotty-library https://github.com/DarkDimius/scala.git ./scala-scala
```
Then from sbt:
```
partest --show-diff --verbose
```

**TODO**: document partest options

Here are some: 

To test a specific test `x/y`: 

    partest --show-diff --verbose tests/partest-generated/x/y

To test a specific test without bootstrap and preliminary tests:

    partest-only-no-bootstrap --show-diff --verbose tests/partest-generated/x/y

## Type Stealer

There is no Dotty repl yet, but you can run a Scala 2 repl with the Dotty jar loaded using:
```
./bin/dotc -repl
```
In the repl, import the Dotty type stealer and the Dotty types:
```
scala> import test.DottyTypeStealer._; import dotty.tools.dotc.core.Types._;
```

Now, you can define types and access their representation. For example:
```
scala> val s = stealType("object o { type X }", "o.X")
scala> implicit val ctx = s._1
scala> val t = s._2(0)
t: dotty.tools.dotc.core.Types.Type = TypeRef(TermRef(ThisType(TypeRef(NoPrefix,<empty>)),o),X)
scala> val u = t.asInstanceOf[TypeRef].underlying
u: dotty.tools.dotc.core.Types.Type = TypeBounds(TypeRef(ThisType(TypeRef(NoPrefix,scala)),Nothing), TypeRef(ThisType(TypeRef(NoPrefix,scala)),Any))
```

# Pretty-printing

* Use the `.show` method