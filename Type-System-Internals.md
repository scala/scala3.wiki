## Class diagrams
- [Simplified class diagram](https://martres.me/dotty-types-simplified.pdf)
- [Complete class diagram](https://martres.me/dotty-types.pdf)

## Proxy types and ground types
A type which inherits `TypeProxy` is a proxy for another type accessible using the
`underlying` method, other types are called _ground_ types and inherit `CachedGroundType`
or `UncachedGroundType`.
```
Type -+- ProxyType --+- NamedType ----+--- TypeRef
      |              |                 \
      |              +- SingletonType-+-+- TermRef
      |              |                |
      |              |                +--- ThisType
      |              |                +--- SuperType
      |              |                +--- ConstantType
      |              |                +--- MethodParam
      |              |                +--- RefinedThis
      |              +- PolyParam
      |              +- RefinedType
      |              +- TypeBounds
      |              +- ExprType
      |              +- AnnotatedType
      |              +- TypeVar
      |
      +- GroundType -+- AndType
                     +- OrType
                     +- MethodType -----+- ImplicitMethodType
                     |                  +- JavaMethodType
                     +- PolyType
                     +- ClassInfo
                     |
                     +- NoType
                     +- NoPrefix
                     +- ErrorType
                     +- WildcardType

```

## Representations of types
 Type                      | Representation
 ------------------------- | -----------------------------
 `p.x.type`                | `TermRef(p, x)`
 `p#T`                     | `TypeRef(p, T)`
 `p.x.T` == `p.x.type#T`   | `TypeRef(TermRef(p, x), T)`
 `this.type`               | `ThisType`
 `A & B`                   | `AndType(A, B)`
 `A | B`                   | `OrType(A, B)`
 `=> T`                    | `ExprType(T)`
 `p { refinedName }`       | `RefinedType(p, refinedName)`
 type of the value `super` | `SuperType`
 `type T >: A <: B`      | `TypeRef` with underlying type `TypeBounds(A, B)`
 `class p.C ...`           | `ClassInfo(p, C, ...)`

### Representation of methods
```scala
def f[A, B <: Ord[A]](x: A, y: B): Unit
```
is represented as:
```scala
val p = PolyType(List("A", "B"))(
    List(TypeBounds(Nothing, Any),
         TypeBounds(Nothing, Ord[A])))

MethodType(List("x", "y"), List(PolyParam(p, 0),
                                PolyParam(p, 1)))
          (TypeRef(TermRef(ThisType(TypeRef(NoPrefix,<root>)),scala),
                           Unit))
```

## Source Code
* [dotty/tools/dotc/core/Types.scala](https://github.com/lampepfl/dotty/blob/master/src/dotty/tools/dotc/core/Types.scala)