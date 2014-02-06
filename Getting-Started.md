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
```
  sbt eclipse
```
Notes: 
 * You will need the Scala IDE for 2.11.0-M7
 * There are 2 spurious version incompatibility warnings
 * To run dotty in Eclipse:
   * Navigate to `dotty.tools.dotc.Main`
   * `Run As...` > `Scala Application`
   * then go to `Run Configurations` > `Main$` > `Classpath` > `Bootstrap entries`:
     * add the Scala library (`Advanced...` > `Add library...` > `Scala library`)
     * add the dotty classfiles (`Add projects...` > `[x] dotty`)
   * then go to `Run Configurations` > `Main$` > `Arguments` and add `${project_loc}/examples/hello.scala`