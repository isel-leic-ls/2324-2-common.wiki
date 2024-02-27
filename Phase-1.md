# Phase 1 - Draft


## Goals ##


The Software Laboratory project consists of the analysis, design and implementation of an information system to manage multiplayer video game sessions.
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.


## Domain


* A _player_ is characterized by  a unique number, a name and a unique email.


* A _game_ is characterized by, a unique number, a unique name, the developer and a set of genres (e.g., RPG, Adventure, Shooter, Turn-Based, Action)


* A _session_ is characterized by a unique number, the number of players, the session date, the game and the associated players.




## Phase 1 requirements


Development of the backend service. The service must expose an HTTP API to frontend client applications. The API should provide the following functionalities:




#### Player Management


* Create a new player, given the following parameters:
  * `name` - the player's name
  * `email` - the player's unique email.

  Returns the player's token and the player’s identifier.


* Get the details of a player.


#### Game Management


* Create a game, given the following parameters:
  * `name` - the game name
  * `developer` - the game developer
  * `genres` - the set of genres.

  Returns the game identifier.


* Get the details of the game.


* Get a list with the games, given the following parameters:
  * `genres` - the list of games of a given genre, or genres
  * `developer` - the list of games of the given developer




#### Session Management


* Creates a new session, given the following parameters
  * `capacity` - the maximum number of players.
  * `gid` - game identifier
  * `date` - session date

  Returns the session identifier.


* Add a player to the session.


* Get the detailed information of a session.


* Get a list with the sessions, given the following parameters
  * `gid` - game identifier
  * `date` - session date (optional)
  * `state` - open or close (optional)
  * `pid` - player identifier (optional)


#### Paging


All Web API `GET` operations that return a sequence should support paging, i.e., the ability to return a subsequence from the overall sequence. This paging is defined by two parameters:


* `limit` - length of the subsequence to return.
* `skip` - start position of the subsequence to return.
For example, the request `GET /players?skip=6&limit=3` returns the users subsequence starting at the seventh user and ending on the ninth user.


**NOTE**: For all operations that require authentication, a user token must be sent in the [Authorization header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) using a Bearer Token. This token is generated at user creation, and consists of a UUID string (you can use UUID class from `java.util` package for ID generation). Students should decide which functionalities require authentication and authorization.


## Non-functional requirements ##


The backend must be developed with Kotlin technology. To handle/receive HTTP requests, the [HTTP4K](https://www.http4k.org) library must be used. The body serialization/deserialization should be done using the [kotlinx.serialization library](https://kotlinlang.org/docs/serialization.html)- You can see a functional usage example of both libraries [here](https://github.com/isel-leic-ls/2324-2-common/blob/main/src/main/kotlin/pt/isel/ls/http/HTTPServer.kt).
The data that are specific to the application, which can be created, altered and deleted must be **stored in a Postgres database**. Tests run using data stored in memory, not the database.
The following non-functional requirements will be highly valued.
* Readability.
* Testability, including on machines not belonging to the development team.

**NOTE**: Tests are mandatory


## Guidelines about design and implementation ##


At the **beginning** of the development, the server application should store the data in memory and the solution should start with 4 files:


* <code>sessionsServer.kt</code> - file that constitutes the entry point to the server application
* <code>sessionsWebApi.kt</code> - implementation of the HTTP routes that make up the REST API of the web application
* <code>sessionsServices.kt</code> - implementation of the logic of each of the application's functionalities
* <code>sessionsDataMem.kt</code> - access to data, stored in memory.


The dependencies between these are as follows:


<pre>
sessionsServer.kt -> sessionsWebApi.kt -> sessionsServices.kt -> sessionsDataMem.kt
</pre>




During the development of this phase other files can (and should) be created, in order to structure the code in a more logical and readable form. Solutions with large code files are highly discouraged.


## Report and HTTP API Documentation


* The phase 1 delivery must include a technical report, in the docs repository folder, using the following [template](Report-Template).


* It also has to include the HTTP API documentation required for a frontend client application to use this API. This documentation should not include any information about the internal backend implementation. Students are encoraged to follow [OpenAPI](https://oai.github.io/Documentation/specification.html) specification.




## Delivery date


The project must be delivered until March 24 (end of week 5), via the creation of a 0.1.0 tag on the GitHub repository.







