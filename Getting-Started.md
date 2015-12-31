### Documentation
Besides this wiki, the [docs/](https://github.com/lampepfl/dotty/tree/master/docs) directory and the code itself, here are some useful resources:
#### Talks on Dotty
- [Compilers are Databases](https://www.youtube.com/watch?v=WxyyJyB_Ssc)
- [Hands-on Dotty](https://www.youtube.com/watch?v=aftdOFuVU1o)

### To get started:
#### Requirements
Make sure that you are using Java 8 or later, the output of `java -version` should contain `1.8`.
#### Compiling and running code
```shell
git clone https://github.com/lampepfl/dotty.git
cd dotty
# Compile code using Dotty
./bin/dotc tests/pos/HelloWorld.scala
# Run it with the proper classpath
scala -J-Xbootclasspath/a:.:target/scala-2.11/classes/ HelloWorld
```

### To use the Scala IDE:

Run `sbt eclipse` to generate the project definition files.

Notes:
 * Download [the Bundle of the Scala IDE for Eclipse for **Scala 2.11**](http://scala-ide.org/download/sdk.html#for-scala-211x).
 * Alternatively, download Eclipse Standard [4.3.x (Kepler)](http://www.eclipse.org/downloads/packages/eclipse-standard-431/keplersr1) or [4.2.x (Juno)](http://www.eclipse.org/downloads/packages/eclipse-classic-422/junosr2) and install [the Scala IDE for **Scala 2.11**](http://scala-ide.org/download/current.html#for-scala-211x).
 * There are 2 spurious version incompatibility warnings
 * To run dotty in Eclipse:
   * Navigate to `dotty.tools.dotc.Main`
   * `Run As...` > `Scala Application`
   * then go to `Run Configurations` > `Main$` > `Classpath` > `Bootstrap entries`:
     * add the Scala library (`Advanced...` > `Add library...` > `Scala library`)
     * add the dotty classfiles (`Add projects...` > `[x] dotty`)
   * then go to `Run Configurations` > `Main$` > `Arguments` and add `${project_loc}/examples/hello.scala`