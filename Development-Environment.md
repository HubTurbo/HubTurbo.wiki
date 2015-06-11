
## Requirements

- [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 1.8u40 or later
- [Eclipse Luna](https://www.eclipse.org/luna/) (or alternatives)
    - [IntelliJ IDEA 14](https://www.jetbrains.com/idea/)
    - [Eclipse Kepler](http://www.eclipse.org/kepler/) (with [Java 8 support package](https://wiki.eclipse.org/JDT/Eclipse_Java_8_Support_For_Kepler))
- [Google Chrome](http://www.google.com/chrome/) 43 or later

## Environment Setup

### Check out current `master`

Development of HubTurbo moves fairly quickly. The `master` branch is generally always slightly ahead of the released version and contains features which will go into the next version, so you should check it out and build it to get started.

### Eclipse

An Eclipse project is provided in the repository, so setup is easiest with it.

After cloning the project,

- `File` > `Import` > `Existing projects into workspace`
- `Select root directory` > `Browse`
- Locate the project
- `Finish`

**Access Restrictions**

Eclipse may complain about access restrictions on JavaFX classes. This because they may not be available on other JDKs. We are developing for Oracle's, though, so we don't have to worry about this.

To disable the restrictions:

- `Windows` > `Preferences` > `Java` > `Compiler` > `Errors/Warnings`
    - On OS X, `Eclipse` > `Preferences` > `Java` > `Compiler` > `Errors/Warnings`
    - Alternatively, (`Project`) `Properties` > `Java Compiler` > `Errors/Warnings`
- Find "Forbidden reference" (using the filter or otherwise)
- `Forbidden reference (access rules)`: change to "Warning" or "Ignore"

Alternatively you may install [e(fx)clipse](http://www.eclipse.org/efxclipse/index.html), which does this for you.

### Gradle

HubTurbo may also be built using [Gradle](https://gradle.org/). We use Gradle and [Travis](https://travis-ci.org/) for [Continuous Integration (CI)](http://www.thoughtworks.com/continuous-integration) purposes.

Given a fresh clone of the repository:

- `./gradlew build` in the root directory. This will download a local copy of Gradle, then build the `jar` file and run tests.
    - On Windows Gradle may take up significant memory while running. Close the window when you are done to release it.
- The jar will then be available in `build/libs/HubTurbo-x.x.x-all.jar`. Simply double-click that file to run.

### IntelliJ IDEA

A project for IntelliJ is not provided, but setting one up is fairly straightforward. We can use the existing Gradle or Eclipse setups as a starting point.

**Importing Gradle setup**

- `File` > `Import project`
- Select project directory
- `Import project from existing model` > `Gradle`
- `Next`
- Choose where you want project files to be located
- `Finish`

**Importing Eclipse setup**

- `File` > `Import project`
- Select project directory
- `Import project from existing model` > `Eclipse`
- `Next`
- Choose where you want project files to be located
- `Next`
- Choose 1.8 for project SDK
- `Finish`
- `File` > `Project Structure`
    - Under `Project`, change `Project language level` to 8
    - Under `Modules` > `Sources`, change `src/test/java` to `Tests`

**Afterwards**

- `Navigate` > `Class` > `UI`
- `Run` > `Run`

## What now?

The [User Guide](https://github.com/HubTurbo/HubTurbo/wiki/Getting-Started) has lots of detail on how to use HubTurbo. Be sure to give it a quick read!

After that, check out the documentation on [architecture](https://github.com/HubTurbo/HubTurbo/wiki/Architecture) and [design](https://github.com/HubTurbo/HubTurbo/wiki/Design-Decisions-and-Guidelines) for an overview of the codebase, and why it's the way it is. Read about the [workflow](https://github.com/HubTurbo/HubTurbo/wiki/Workflow) once you are ready to contribute.

## Other Tools

This is a listing of editor plugins or tools which may be helpful for contributing to HubTurbo. *Their use is optional*; they just might make your life easier.

- [e(fx)clipse](http://www.eclipse.org/efxclipse/index.html): Eclipse tooling for JavaFX. Includes a GUI for viewing and editing FXML.

## Troubleshooting

**My IDE complains about diamond operator/lambda syntax not being supported!**

This is due to support for the required language level (8) not being present or not being correctly set. Check the project setup dialog in your IDE.

**Eclipse complains about JavaFX classes being restricted!**

See the above section on Eclipse.

**My IDE complains about package names! It expects that the package names be prefixed with `main.java.` or something similar.**

This is likely due to the source folders not being recognised as such.

Open the project setup dialog in your IDE and register the following directories as source directories:

- `src/main/java`
- `src/main/resources`
- `src/test/java` (add this as a test directory if your IDE supports it)

**My problem isn't listed here!**

Feel free to ask for help on the [mailing list](https://groups.google.com/forum/#!forum/hubturbo-contributors).