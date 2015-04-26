I highly advice using the Eclipse IDE to develop EpicWorship.
Also be sure your JDK is configured. We are currently at Java 7, but we may soon move to Java 8.

Checkout/Clone the project and import into eclipse as an existing MAVEN project.

If you see a bunch of unresolved classes that can't be found, chances are those will be JavaFX classes e.g. ActionEvent...which means you will have to include the jfxrt.jar file into your JDK from within eclipse. Go into the configuration of your installed JDK, click edit, look for jfxrt.jar (same folder as other jars) and add that. Eclipse should now be able to find JavaFX classes. This is for the benefit of running and debuging in eclipse though. Maven is smart enough to include jfxrt.jar when building the app i.e. when running "Maven Install".


MAVEN

Maven uses the pom.xml file. This is how we handle all the dependencies for EW.
To build EW, run Maven build. MAven install for when you want to package a new EW release....but that requires more detailed instructions. It is currently optimized for windows. 