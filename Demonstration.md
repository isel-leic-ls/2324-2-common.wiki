# Demonstration Guide Draft #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration. Within this time frame,one or more selected students 
must complete the following steps: 

1. Clone the group repo to a new folder.
2. Checkout the phase 2 tag (`0.2.*` tag).
3. Use gradle at command line, to clean and build the project.
4. Use gradle at command line, to clean and build the project again.
5. At command line, launch HTTP Server with Postgres implementation 
6. With Postman, do the following actions through the API:
   1. Create two players
   2. Try to create another player with the same email of the first 
   3. List all games of genre RPG
   4. Create two games one with genre RPG and the other with RPG and Action
   5. List all games of genre RPG
   6. Create a session with an invalid date   
   7. Create three sessions for the same game
   8. Add a player to the first one
   9. Show the details of the first session
   10. List all sessions using a page of length 2, going through all the pages.
   11. Remove a player from a session
   12. Show the details of the session
   13. Remove the session
   14. Try to show the details of the session
7. Launch the browser
8. Go to the application root and follow all edges of the navigation graph