## Wrap up the milestone

- Close completed issues and put them under the appropriate milestone
- Issues which weren't finished should be moved to the next milestone

## Update build.gradle

- Update version number in [build.gradle](https://github.com/HubTurbo/HubTurbo/blob/master/build.gradle#L25)

## Tag the release

- Change version number in `ui.UI`
- Commit and tag, in the following format: `VMAJOR.MINOR.PATCH`
    - Replace `MAJOR`, `MINOR`, and `PATCH` with version numbers
    - No leading zeroes (i.e. `1` instead of `01`)
    - Example: `V0.12.1`
- `git push`
- `git push --tags`

## Create and upload JAR

**Eclipse**

- `File` > `Export` > `Runnable JAR file`
- `Extract required libraries into generated JAR` **(important!)**
- Name the JAR file in the format: `resource-vMAJOR.MINOR.PATH.jar`
- Finish wizard

**Gradle**

- `./gradlew build`
- The JAR will be in `build/libs/HubTurbo-x.x.x-all`.

<!--

IntelliJ instructions only seem to work sporadically?

**IntelliJ IDEA**

- `File` > `Project Structure` > `Artifacts`
- `+` > `JAR` > `From modules with dependencies`
- Fill out form
    - Main class: `ui.UI`
    - JAR files from libraries: `extract to target jar`
    - Directory for META-INF/MANIFEST.MF: `src/main/resources`
- `OK` > `OK`
- `Build` > `Build Artifacts` > `Build`

-->

**Afterwards**

- Upload JAR file to [Releases](https://github.com/HubTurbo/HubTurbo/releases/new) under the tag you just created

## Document changes

- Update the [changelog](https://github.com/HubTurbo/HubTurbo/wiki/Changelog)

## Enable automatic updates

- Update [HubTurbo.xml](https://github.com/HubTurbo/AutoUpdater/blob/master/HubTurbo.xml) (both `serverURI` and `version`)
- Commit (and optionally tag) in the same format as before

## Housekeeping

- Delete oldest [release](https://github.com/HubTurbo/HubTurbo/releases) (such that only 5 major versions remain in total)