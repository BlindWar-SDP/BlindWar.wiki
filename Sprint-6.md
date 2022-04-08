 # Henrique

I've implemented the fact that the user's information is updated after a game has ended, and it's working pretty well. I finish by writing the tests for this new feature. Since I have to simulate a game to check that user's information is updated, I use similar tests than the ones which check the game's flow. Naël gave me advices about how to write such tests.


# Artúr 

I write the multiplayer menu layout and placed back buttons on every interface. My work allows smooth navigation between the different activities of the application. Some unexpected issues were uncovered that I'll deal with next week, but this didn't create any problems for the issues on hand.

# Mathias(Scrum master)

I have reworked the sound implementation as we can easily play music from local storage, assets folder and online URL. With the colaboration of Nael, we have implemented playlist that can combine local storage music and online ones. I have refactored the code to get consistent naming convention over the project.

# Joris 

I start the week by upgrading guessing system which improve a lot the user experience on the game. Firstly, voice recognition has been implemented. Secondly, the game will constantly guess the name of the song without writing an error. When the user write 3/4 of a right answer, it counts as a win ! If the user click on the guess button, the game tell him that they is wrong. On the second part of the week I dug into multiplayer logic and found a tutorial which I have linked in my issue. I have started implemented some codes for that purpose.

# Paul

I had some problems running the tests on the main branch, which was a real issue (and not the one I have assigned myself :) ). Finally, after some teamwork and good advice from the scrum Master, I could run the tests. I had some new properties for the player which can be modified by the user. In the database, I've tried to make the username unique but, I met a problem: if a user create an account while offline, how to check that its name is unique ? We must discuss that with the team and take some decision during the next sprint.

# Naël
I had to implement the playlist selection feature : this task went smoothly and more or less follows my time estimate. I took extra time to correct issues related to some layouts that were not adapted to certain screen sizes, as well as refactor part of the project to enhance the coverage of the tests and correct minor problems linked to the fetching, UI and game logic. 


# Overall

