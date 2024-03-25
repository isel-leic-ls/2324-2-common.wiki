Phase 2 - Draft

## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##


### Additional Operations ###
 
* Delete a session

* Update a session
  * `capacity` - the maximum number of players.
  * `date` - session date  

* Remove a player from a session

### Single Page Application

The main requirement for the second phase is the delivery of a [Single Page Application (SPA)](https://developer.mozilla.org/en-US/docs/Glossary/SPA) to provide a Web User Interface to the `GET` operations developed in the first phase.

In this repository there are two examples of simple Single Page Applications:
1. [A simple one](https://github.com/isel-leic-ls/2324-2-common/tree/main/initial_demos_project/static-content/spasimple)
2. [One more complete using a router](https://github.com/isel-leic-ls/2324-2-common/tree/main/initial_demos_project/static-content/sparouter)

To see these two examples working, you must launch the HTTPServer application on `file pt.isel.ls.http.HttpServer.kt` and go to the following URI on your web browser: `http://localhost:9000/`

Note that the routes in `file pt.isel.ls.http.HttpServer.kt` have been updated.

Create HTML views that contain links to ensure the navigability defined in the following graph, changes to the graph should be discuss with the teacher:

![Link graph](https://docs.google.com/drawings/d/e/2PACX-1vSqsa-H1aoJw56DEXgx2pdii5jhzIS2fZayE7Kgq1jQwOBkjI06uXaeexSvTFDnw-7v2BBCsLS1292-/pub?w=1078&h=520)

(Click [here](https://docs.google.com/drawings/d/e/2PACX-1vSqsa-H1aoJw56DEXgx2pdii5jhzIS2fZayE7Kgq1jQwOBkjI06uXaeexSvTFDnw-7v2BBCsLS1292-/pub?w=1616&h=781) for a bigger picture)

**Note** - In this phase assume that the player information is already known (e.g. token and player name)

## Report ##

The technical report created for phase 1 should be updated and/or extended with the relevant technical information.
The sections developed for phase 1 can be improved or changed.
There should **not** be a separate report for phase 2.
The goal is to have a single report, updated through all the project phases.

There isn't any template for phase 2.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (April 14), through the creation of the 0.2.0 tag on the group´s GitHub repository.
