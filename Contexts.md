The `Context` contains the global state of the compiler, for example
  * `period` (run and phase id)
  * `mode` (type checking mode)
  * `typerState` (for example undetermined type variables)
  * `compilationUnit`
  * `tree` (current tree)
  * `typer` (current typer)
  * `phase`
  * ...

The type checker passes contexts through all methods and adapts fields where necessary, e.g.

    ...
    case tree: untpd.Block => typedBlock(desugar.block(tree), pt)(ctx.fresh.withNewScope)
    ...

A number of fields in the context are typer-specific (`mode`, `typerState`).

### Contexts in other phases

Other phases need a context for many things, for example to access the denotation of a symbols (depends on the period). In many phases




### Using contexts

* Nested contexts should be named `ctx` to enable implicit shadowing
* Keep in mind memory leaks
