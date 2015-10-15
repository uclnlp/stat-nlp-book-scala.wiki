To run the stat-nlp-book, you will need to have the following programs/environments installed:

##### Git version control system
* Download [here](https://git-scm.com/downloads)
* Installation instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

Though we find the git command line the optimal choice, you might want to use a client like [GitHub Desktop](https://desktop.github.com/)

##### Java Development Kit (JDK)
* Download [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Installation instructions [here](https://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html)

##### Maven
* If you use Mac OS with homebrew simply do `brew install maven`
* If you use Windows, you might want to follow [these instructions](http://www.mkyong.com/maven/how-to-install-maven-in-windows/)
* Otherwise, follow installation instructions [here](https://maven.apache.org/install.html)

##### Scala programming language
* Download: [here](http://www.scala-lang.org/download/)
* Installation instructions: [here](http://www.scala-lang.org/download/install.html)

##### SBT
* Installation instructions [here](http://www.scala-sbt.org/release/tutorial/Setup.html)
* If you get out of memory errors when compiling the stat-nlp-book, increase the sbt heap size as instructed [here](http://stackoverflow.com/questions/15280839/how-to-set-heap-size-for-sbt)


##### IntelliJ IDEA IDE
* Download [here](https://www.jetbrains.com/idea/download/)
* Installation instructions [here](https://www.jetbrains.com/idea/help/basics-and-installation.html)
* IMPORTANT: Install Scala plugin, partial instructions given [here](https://www.jetbrains.com/idea/help/creating-and-running-your-scala-application.html). On Mac (similar conditions on Windows) machines you can do the following:
Click on: IntelliJ IDEA -> Preferences… -> Plugins -> Install JetBrains plugin... Then search for Scala, select it  and click on Install Plugin. After installing it, close the settings, and restart IntelliJ.
* Make sure you are able to run a toy Scala project in IntelliJ as instructed [here](https://www.jetbrains.com/idea/help/creating-and-running-your-scala-application.html)


##### Setting up Paths
* If you downloaded binaries, make sure to set up a path to them so that you can run scala, git, mvn etc. from anywhere on your machine. To do this follow the instructions [here](http://hathaway.cc/post/69201163472/how-to-edit-your-path-environment-variables-on-mac), but adapt depending on where you put scala, git, mvn etc.