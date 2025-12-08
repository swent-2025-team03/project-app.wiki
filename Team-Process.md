# Team Process

This page defines how our team organizes and collaborates during the project.

First, here are a few usefull Team links/ useful to know things:

### Individual Retrospective Link Table

|Meika Seshimo|Kevin Morgado|Nils Caspar|Adam Franco|Alain Mérillat|Nicolas Berlin|Adam Cohen|
|-------------|-------------|-----------|-----------|--------------|--------------|----------|
|[Link](https://docs.google.com/spreadsheets/d/16bMBradTUuOIqdIGiI_dOKHChz74QLmR31MHAAGrdAU/edit?usp=sharing)|[Link](https://docs.google.com/spreadsheets/d/1BZw7yAzDaH2PgD5IVvZPXDJGHKwrJxHCie3y66vhpWg)|[Link](https://docs.google.com/spreadsheets/d/1wVNurDR0wItThDhfwaezVXoW9ykSzvFUXBwAHCveCqI/edit?pli=1&gid=1732452240#gid=1732452240)|[Link](https://docs.google.com/spreadsheets/d/16BDhNvBbOCTpSBY-qYIShbQkNvpkplAjl3mflB_a6R4/edit?gid=391494174#gid=391494174)|wip|[Link](https://docs.google.com/spreadsheets/d/1qMdXxf-D1B8-umQMLdt93GjM9I_HAG8I28CStdwGgMg/edit?gid=0#gid=0)|wip|

At the end of the page you can also find some useful commands for the project.

## 1. Code Review Process
- All code changes submitted via Pull Requests (PRs)
- Each PR must:
  - Contain a clear description
  - Reference the related issue (if applicable)
  - Be small and focused
- At least one reviewer must approve before merging
- Reviewers check:
  - Code readability and maintainability
  - Documentation/comments
  - Tests and correctness

## 2. Communication Protocol
- Telegram: Saturday, Monday, Wednesday
- In-person meetings: Mondays 10:00–12:00
- Complex merges/conflicts:
  - Notify the team immediately on Telegram
  - Schedule a short call if needed
- Document important decisions in a shared doc

## 3. Branch Naming Conventions
- `feature/<short-description>` → new features  
- `bugfix/<issue-number>` → bug fixes  
- `hotfix/<short-description>` → urgent fixes  
- `test/<short-description>` → adding new tests afterward
- `main` branch is always deployable

## 4. Stand-Up Meetings
- On Telegram, three times a week (Sat, Tue, Thu)

## 5. Scrum Roles
- Each Sprint has:
  - Scrum Master (SM)
  - Product Owner (PO)
- Roles rotate each Sprint
- SM and PO also contribute as Developers

## 6. Sprint Planning & Retrospectives
- **Sprint Planning:** define goals and assign tasks
- **Retrospective:** discuss what went well, improvements, and action items

## 7. Definition of Done
A task/feature is considered done when:
- Code is implemented and reviewed
- Tests are written and passing
- Documentation updated
- Branch merged into main

## Useful Commands : 

### Coverage Commands :

1- `./gradlew ktfmtFormat` — format Kotlin code automatically (if the plugin is enabled).  
2- `./gradlew createDebugCoverageReport` — run all tests and generate a code coverage report located in `app/build/reports/coverage/`.  
3- `./gradlew cleanTest createDebugCoverageReport` — clean previous test data before generating a fresh coverage report.  

**To open the coverage report:**  

- open app/build/reports/coverage/debug/index.html (macOS/Linux)
- start app\build\reports\coverage\debug\index.html (Windows)
_Last Updated: 13.10.2025_
