### To get started:
Fork and clone the repository on your machine:
```
git clone git@github.com:<your github username>/dotty.git
cd dotty
```

You need to have scala source in "../scala"

And then, in the console:
```
sbt compile
sbt run
sbt test
```

### To use the Scala IDE:

Run `sbt eclipse` to generate the project definition files.

Notes:
 * Download Eclipse Standard [4.3.x (Kepler)](http://www.eclipse.org/downloads/packages/eclipse-standard-431/keplersr1) or [4.2.x (Juno)](http://www.eclipse.org/downloads/packages/eclipse-classic-422/junosr2)
 * You will need the Scala IDE for **Scala 2.11** (currently not yet released; use a [milestone](http://scala-ide.org/download/milestone.html) or a [nightly build](http://scala-ide.org/download/nightly.html)).
 * There are 2 spurious version incompatibility warnings
 * To run dotty in Eclipse:
   * Navigate to `dotty.tools.dotc.Main`
   * `Run As...` > `Scala Application`
   * then go to `Run Configurations` > `Main$` > `Classpath` > `Bootstrap entries`:
     * add the Scala library (`Advanced...` > `Add library...` > `Scala library`)
     * add the dotty classfiles (`Add projects...` > `[x] dotty`)
   * then go to `Run Configurations` > `Main$` > `Arguments` and add `${project_loc}/examples/hello.scala`
