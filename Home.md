## Welcome to the tourney-at-harrenhal wiki!

### Goal
Build an app to manage a tournament bracket. The app will have an Angular2/TypeScript front end, a NodeJS/Express backend and Cassandra database.

_stretch goal: progressive web app using nativescript_

The initial commit code is unrelated but demonstrates JWT, tests and CI/CD hooks.

### Epics
* Authentication via some STS (secure token service).
    * we will use JWT as our token mechanism
* User Management
    * do we want self reg or an admin setting up users?
* Tournament Management
    * manage tournament info
    * manage player participation in the tournament (entry, withdrawal, etc)
    * seeding of players
    * create and manage the bracket (variations of brackets?)
    * scheduling games
* Notifications
    * upcoming tournaments
    * upcoming games
    * notifications will be sent via email (hipchat integration?)
* Reports
    * current tournament status
    * past tournament results (summary and detail)

### Non functional requirements
* unit, integration and end-to-end tests (with minimum coverage > 70%) in local and CI
* static code analysis during CI
* leverage hosted continuous integration
* continuous performance testing in local and CI
* run in a clustered and load balanced setup
* host on AWS
* monitor in local and prod
* SLAs: response time < 2 seconds; error rate < 0.01%

### Process
* collaborate on this repository
* use GitHub's issue tracking system for bugs