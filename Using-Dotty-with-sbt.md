See https://github.com/smarter/dotty-example-project for a simple sbt project that compiles code with Dotty

# Experimental incremental compilation support
To test incremental compilation, you can use the same test project as above but you will need this branch of dotty: https://github.com/dotty-staging/dotty/tree/add/sbt-phase and this branch of dotty-bridge: https://github.com/smarter/dotty-bridge/tree/incremental
```scala
git clone https://github.com/dotty-bridge/dotty.git -b add/sbt-support
cd dotty
sbt ";dotty-interfaces/publishLocal;publishLocal"
cd ..

git clone https://github.com/smarter/dotty-bridge.git -b incremental
cd dotty-bridge
sbt publishLocal
cd ..