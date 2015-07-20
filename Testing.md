There are two kinds of tests for HubTurbo, GUI Tests and Unit Tests. They are separated into two packages in the `test` folder, namely `guitests` and `tests`. 

## GUI Tests

For GUI Tests, HubTurbo supports a few launch arguments/flags to aid in testing. 

E.g. `--test=true --bypasslogin=true --closeonquit=true` (in program arguments) which simulates a test mode. 
- `test` - used to enable test mode which by default doesn't read/write to any external `json` file (everything is kept in memory) and uses stubs for certain components like `BrowserComponent`
- `testconfig` - used to enable reading/writing of the `settings/test.json` file during test mode (for user preferences)
- `bypasslogin` - used to bypass the login dialog (username and password will be left empty)
- `testjson` - used to enable reading/writing to the repository `json` files during test mode
- `testchromedriver` - used to test `BrowserComponent` and `ChromeDriverEx`
- `closeonquit` - used for test mode to shutdown jvm on quit (not used for ci/tests because that will cause tests to fail)

## Unit Tests
