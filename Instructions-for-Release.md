## Wrap up the milestone

- Close completed issues
- Issues which weren't finished should be moved to the next milestone

## Create and upload JAR

- Change version number in `ui.UI`
- Commit and tag, in the following format: `VMAJOR.MINOR.PATCH`
    - Replace `MAJOR`, `MINOR`, and `PATCH` with version numbers
    - No leading zeroes (i.e. `1` instead of `01`)
    - Example: `V0.12.1`
- Push
- In Eclipse, `File > Export > Runnable JAR file > ...`
- `Extract required libraries into generated JAR` **(important!)**
- Name the JAR file in the format: `resource-vMAJOR.MINOR.PATH.jar`
- Finish wizard
- Upload JAR file to [Releases](https://github.com/HubTurbo/HubTurbo/releases/new) under the tag you just created

## Update build.gradle

- Update version number in [build.gradle](https://github.com/HubTurbo/HubTurbo/blob/master/build.gradle#L25)

## Document changes

- Update the [changelog](https://github.com/HubTurbo/HubTurbo/wiki/Changelog)

## Enable automatic updates

- Update [HubTurbo.xml](https://github.com/HubTurbo/AutoUpdater/blob/master/HubTurbo.xml) (both `serverURI` and `version`)
- Commit (and optionally tag) in the same format as before

## Housekeeping

- Delete oldest [release](https://github.com/HubTurbo/HubTurbo/releases) (such that only 5 major versions remain in total)