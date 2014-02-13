The code for the backend is split up by functionality and assembled in the objet `GenBCode`.

```
object GenBCode    --- [defines] -->        PlainClassBuilder       GenBCode also defines class BCodePhase, the compiler phase
     |                                              |
 [extends]                                      [extends]
     |                                              |
BCodeSyncAndTry    ---------------->        SyncAndTryBuilder
     |                                              |
BCodeBodyBuilder   ---------------->        PlainBodyBuilder
     |                                              |
BCodeSkelBuilder   ---------------->        PlainSkelBuilder
     |                                       /      |       \
 BCodeHelpers      ---------------->  BCClassGen BCAnnotGen ...  (more components)
     |       \      \-------------->  helper methods
     |         \     \------------->  JMirrorBuilder, JBeanInfoBuilder (uses some components, e.g. BCInnerClassGen)
                \
     |   BytecodeWriters  --------->        methods and classes to write byte code files
     |
 BCodeTypes        ---------------->        maps and fields for common BTypes, class Tracked, methods to collect information on classes, tests for BTypes (conforms), ...
     |
BCodeIdiomatic     ---------------->        utilities for code generation, e.g. genPrimitiveArithmetic
     |
  BCodeGlue        ---------------->        BType class, predefined BTypes
```
object GenBCode
  - extends BCodeSyncAndTry              // class SyncAndTryBuilder, which extends PlainBodyBuilder
    - extends BCodeBodyBuilder           // class PlainBodyBuilder, which extends PlainSkelBuilder
      - extends BCodeBodyBuilder         // class PlainSkelBuilder, which extends BCClassGen, BCAnnotGen, ..., BCJGenSigGen
        - extends BCodeHelpers           // traits BCClassGen, BCAnnotGen, ..., BCJGenSigGen
          - extends BCodeTypes 
          - extends BytecodeWriters
  - class BCodePhase                     // phase added to compiler
```