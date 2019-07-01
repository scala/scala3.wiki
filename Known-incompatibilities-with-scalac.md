__Note__: This page only document minor changes. Major changes are documented in Dotty [website](http://dotty.epfl.ch/docs/index.html) under `REFERENCE > OTHER CHANGED FEATURES & DROPPED FEATURES`.

## Overloading:
- disallowed overloading of parameter-less methods https://github.com/lampepfl/dotty/pull/1465

## Widening and constraint solving:
- vals infer less precise types than equivalent `object`s
- implicit search on with type parameters in contravariant positions works differently

## Supercalls:
- restriction on super-calls inside traits: https://github.com/lampepfl/dotty/issues/1392#issuecomment-235879678

## Definitions:
- unnamed type parameters not supported: https://github.com/lampepfl/dotty/issues/235

## Structural types need an [explicit import](http://dotty.epfl.ch/docs/reference/changed/structural-types.html) in Dotty

```scala
val o: { def foo: Int } = new Object { def foo = 1 } 
o.foo // Error in Dotty

import scala.reflect.Selectable.reflectiveSelectable
o.foo // OK
```

## Scalac infers structural types
```scala
val o = new Object { def foo = 1 } 
o.foo // OK in Scalac

import scala.reflect.Selectable.reflectiveSelectable
o.foo // Error in Dotty
```

## Overridden members without explicit type inherit type from parent in Dotty
```scala
class A { def opt: Option[Int] = None }
class B extends A { override def opt = Some(1) }
val some: Some[Int] = (new B).opt // Error in Dotty
```

## Private member types not visible in public API [#5831](https://github.com/lampepfl/dotty/issues/5831)

The following code compiles in Scalac, but not in Dotty:

```Scala
trait Matchers { matchers =>
  private sealed trait Collected extends Product with Serializable
  def foo[T](collected: Collected, xs: scala.collection.GenTraversable[T]): Int  = 3
}
object Matchers extends Matchers
```

The reason is that the private type `Collected` should not be visible in the signature of 
the public method `foo`.

_Initially Migrated from https://github.com/lampepfl/dotty/issues/1473 and https://github.com/lampepfl/dotty/issues/4027_