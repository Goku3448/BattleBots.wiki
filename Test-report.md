1. Component testing

&emsp; Component testing was something we have always tried to focus on. We did component testing for our graphics and sound prototypes. For graphics we first worked on an entirely different implementation just to learn the common practices and any potential hurdles. Then came implementing the bare bones of our end goal implementation. We built a simple window and the most basic animations. We then tested a more intricate but expandable and less error prone implementation which after a lot of testing is what we currently use.
Throughout this entire process the graphics component was in the graphics prototype branch and was tested thoroughly before integration. Testing was a more rudimentary form as it was mostly subjective about timing. Then for sound it was a far more simple testing, which was making sure it could run inside of a thread. This is because javafx must run on the main thread meaning it must be on a different thread. We tested this implementation until it was working in the way we intended (method call that spawned a new thread). Largely our testing for components has been just playing the game as this is the most direct approach we’ve found. The majority of component testing was needed because animations and sounds are run via a thread so timing was a big hurdle. Luckily adding simple sleep commands was sufficient as we know the timings for animations and playtime of sounds. 

2. System testing

&emsp; In order to perform “System Testing”, we viewed the system as a whole and thought about how it should function, and how we expected it to function based on the requirements we had put in place as well as the testing we had done throughout development. To do the system test, we tested each piece of the system in a single run of it. Meaning, we “ran”/launched our program one time, and made sure that any functionality was able to be done within that launch, without restarting. This testing entailed making sure that all aspects of our Battle Bots game worked, and some of this was required to be done in a specific order. We would first create robots (enough to fill 2 rosters), ensuring that robot creation worked, these robots could then be deleted or edited, which was tested by creating an extra robot and deleting it, to make sure robot deletion worked. Then the editing robot functionality was tested by moving attribute points around on a robot and running a robot summary on it afterwards to make sure that the changes were made and saved accurately. Once the robots were created and all the robot functionality had been tested, these robots were used to create a roster. A roster summary was then called for each of the two rosters made, to test that function, as well as make sure that the rosters were created and saved accurately. Then, once that was done, we would do a fight, which requires two rosters to fight each other, which is why order matters in the testing. Once the fight had been called and finished successfully. At this point, there are only a couple more things to test in our system. We then deleted the rosters and deleted all the robots and closed the program. 

3. Regression testing

&emsp; In the project battle bots, we did all regression testing by hand. Every time a new component was implemented to the project, we would go back to test all other functionality that may or may not have been related to it.  An example we have is when creating and adding new abilities, once implemented we made sure that these new abilities were balanced with previous ones that were created by hand. We have not used any tools for regression testing, but that may change as there are plans on creating a tool to help with the balancing of new abilities and special behaviors.
In the project battle bots, we did all regression testing by hand. Every time a new component was implemented to the project, we would go back to test all other functionality that may or may not have been related to it.  An example we have is when creating and adding new abilities, once implemented we made sure that these new abilities were balanced with previous ones that were created by hand. We have not used any tools for regression testing, but that may change as there are plans on creating a tool to help with the balancing of new abilities and special behaviors.

4. Acceptance testing

&emsp; For this project the system testing that was commonly used when new features were being integrated was functionality and performance testing. Each feature was thoroughly tested to see that it was working with already existing code and they would be simple to use from the user end. Many of the testing done was with the GUI windows, this was to see that they were working correctly and had full functionality. 

&emsp; We created GUI windows for essentially every function in our game so that we can maximize the users enjoyment and minimize their struggle to play. By following the User Stories that we created in the beginning of development we were able to accomplish the requirements that were established. Each user story was made to reflect the wants and needs of the users so for every issue we related them to the users preferences to know if what we were developing would be accepted by the users from the specifications. 

&emsp; User Stories:
- Robot creation: Completely implemented
- Robot Attribute Point Allocation: Completely implemented
- Export and Import Robots: Completely implemented
- Implemented Character summary before match: Completely implemented
- Randomizer: Discarded
- Have my robots battle others: Completely implemented
- View the constitution defense and strength: Completely implemented
- Create and edit a full roster of robots: Completely implemented
- Visuals: Completely implemented
- Fighting mechanics balancing: Completely implemented
- Include Sound Effects Related To Fighting: Completely implemented
- Multiplayer implementation: Discarded
- Gen 2 fighting mechanics: Completely implemented
- Polish game: Completely implemented
- Improve graphics / make them consistent: Completely implemented



