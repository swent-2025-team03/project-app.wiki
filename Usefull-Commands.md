### Commands

This page regroups various sets of commands helpfull when working with our code.

## Commands for Coverage : 

1- `./gradlew ktfmtFormat` — format Kotlin code automatically (if the plugin is enabled).  
2- `./gradlew createDebugCoverageReport` — run all tests and generate a code coverage report located in `app/build/reports/coverage/`.  
3- `./gradlew cleanTest createDebugCoverageReport` — clean previous test data before generating a fresh coverage report.  

**To open the coverage report:**  

- open app/build/reports/coverage/debug/index.html (macOS/Linux)
- start app\build\reports\coverage\debug\index.html (Windows)

