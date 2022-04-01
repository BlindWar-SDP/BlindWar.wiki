 # Henrique

I finished the management of the user image. It can be chosen by the user on its smartphone, then it is saved and displayed each time the user logs in. I also finished synchronizing the user info with the database, so now they are displayed correctly and saved each time the user logs in and logs out. I made some changes based on PR reviews. Paul helped me on a problem with the tests.


# Artúr 
My task for this week was to add a draw logic to the statistics, finish linking it to the user db and do some research on hosting multiplayer games on a given device. In the end I also added a proper ELO algorithm. I had other projects to work on, so I wasn't able to work as much as I wanted, and my code may need some rethinking eventually, but I was able to finish all my tasks.

# Mathias
My task was to clean the code for the solo game. I construct an abstraction layer (based on Nael's code) for the music location (local storage or assets). I met a bug where FileDescriptor for assets and the one for local storage does not behave the same (I read about an obscure bug). I couldn't think about the multiplayer since this refactoring take me too much time. The refactoring enables me to uncomment some tests that would not have worked before (and remove some duplicates codes) and therefore, upgrade the test coverage !.

# Joris (Scrum master)
I added the possibility to recognize any language with the Speech Recognizer. I removed a lot of warnings from the past sprint(imports/formats/missing attributes). I added a Levenshtein distance algorithm to test if a title is correct. Finally, I helped to fix some problems in our test.

# Paul
I adapted the login interface to respect the app them for users to get a better a UX. Moreover I added a function to check if we have internet access which will be useful in our management of offline/online mode, but we still need to complement offline mode implementation. I improve some activity tests, and read some documentations about local memory storage for offline mode. I missestimated a bit the login ux improvement task, evil hides in details, and its corresponding testing. Thus, I had a bit less time on others tasks.

# Naël
My tasks were to implement the mode selection and correct some problems related to User Experience. My time estimate was slightly off as I had to refactor some of the code of the previous weeks and face unexpected problems with Cirrus. I believe that the time spent refactoring was necessary to scale the game and will be beneficial for the next sprints.

# Overall

A lot of problems with cirrus, some tests worked not all the time. We managed to correct this but it took a lot of time. Some of our members get midterm this week. Overall the sprint tasks are done and the application continue to grow and to upgrade.