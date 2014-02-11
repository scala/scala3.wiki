Overview explanation how symbols, named types and denotations hang together: [Denotations.scala:22](https://github.com/lampepfl/dotty/blob/master/src/dotty/tools/dotc/core/Denotations.scala#L22)

### Denotation

Comment with a few details: [Denotations.scala:70](https://github.com/lampepfl/dotty/blob/master/src/dotty/tools/dotc/core/Denotations.scala#L70)

A `Denotation` is the result of a name lookup during a given period

* Most properties of symbols are now in the denotation (name, type, owner, etc.)
* Denotations usually have a reference to the selected symbol
* Denotations may be overloaded (`MultiDenotation`). In this case the symbol may be `NoSymbol` (the two variants have symbols).
* Non-overloaded denotations have an `info`

#### Denotation vs. SymDenotation

`@todo`

### Symbol

* `Symbol` instances have a `SymDenotation`

### Tree

* Trees don't have symbols
  * `tree.symbol` is `tree.denot.symbol`
  * `tree.denot` is `tree.tpe.denot` where the `tpe` is a `NamdedType` (see next point)
* Subclasses of `DenotingTree` (`Template`, `ValDef`, `DefDef`, `Select`, `Ident`, etc.) have a `NamedType`, which has a `denot` field. The denotation has a symbol.
  * The `denot` of a `NamedType` (prefix + name) for the current period is obtained from the symbol that the type refers to. This symbol is searched using `prefix.member(name)`.
