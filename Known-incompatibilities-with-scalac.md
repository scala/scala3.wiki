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


_Initially Migrated from https://github.com/lampepfl/dotty/issues/1473_