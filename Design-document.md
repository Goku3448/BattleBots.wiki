UML design diagram of BattleBots

<img width="986" alt="image" src="https://cdn.discordapp.com/attachments/1034972468894507019/1047365278713008138/image.png">


[DIA6.pdf](https://github.com/NMSU-CS-Cook/cs371-fa2022-project-battle-bots/files/10128225/DIA6.pdf)

***

Here's is a file specific description. This works as a quicker and more in-depth description than reviewing the actual implementations. 

### BattleBots.java 
- starts the gui which resides inside of menu.java. menu.java is the main contributor of flow. Currently BattleBots doesn’t have any functionality but will in the future be used for initializing multiplayer and any other components.

### menu.java 
- is the class for creating and displaying a GUI that is the visual representation of the other classes in the project. It is what allows a user to access the tools for creating robots/rosters, editing them, and having battles. Menu.java implements threading, so that when buttons are pushed, the GUI will stay synchronized, keeping the system from getting mixed up in execution. This also allows us to have live output to the GUI when executing methods. The GUI is implemented using javafx. It contains buttons which call methods from rosterHandler.java, robotHandler.java, and Battle.java to perform the actions within the GUI environment, rather than being in the terminal. While menu.java calls these other classes and their methods, menu is never called by any of the methods it calls, meaning they have an aggregation relationship.

### battle.java 
- is actually an object even though it would be assumed to not be. The reasoning behind the decision is to later incorporate replayability, potentially change things after the fact, and to have more flexibility with design later. Battle object needs to hold information to prevent a lot of Battle specific data being held in other classes. Battle object holds the two robots which are fighting, their current health, max damage range, defense multiplier, and luck multiplier data members. It has all the above data method setters, the actual battle method, constructor (which initializes all the data members), a helper method for the battle method (prints header). Should be noted that the inclusion of Thread is simply for pacing there isn’t any multithreading occurring here. The data generated throughout the battle is stored and then called and used by the summary.java file.

### summary.java 
- contains the values associated with a match (battle) between two robots. This includes the damage done by both robots included in the match, how much life each robot has at the end of the match, and the total number of critical hits that each robot landed in the match. It uses a boolean variable to determine which player won the match. It contains typical setters and getters for the attributes of the Summary object. The summary class also holds the method used to print the summary information to the main GUI window. 

### robot.java 
- contains all the attributes associated with our robot object. It has the typical setters, getters, and helper methods to set and handle them. It works solely as an object which contains data members for the attributes, special behaviors, and the robot's name.

### robotHandler.java
- is an abstract class that handles all actions associated with the robot object. Everything from creating, loading, deleting, saving, changing, and printing its information out is handled in robotHandler.java. Additionally there's some helper methods isNameTaken (which simply checks if a robot file of that name exists) and getDirectoryOfRobots (that gets the robots directory). Since robotHandler.java uses robot.java one or more times, and robot.java can exist without robotHandler.java, they have an aggregation relationship.

### roster.java 
- contains all the attributes that are associated with a roster object. This includes an array of robots that are in the roster, the size of the roster, the number of wins the roster has, the number of losses the roster has, the total number of matches played by the roster, and the rosters name. There is a method for adding robots to the roster, that will display the list of current saved robots and prompt the user to choose one to add to the roster. There are also typical setter and getter methods for the attributes of the roster.

### rosterHandler.java 
- is an abstract class that handles all actions associated with the roster object. Everything from creating, loading, deleting, saving, changing, and printing out all robots information is done inside rosterHandler.java. Additionally there's some helper methods isNameTaken (which simply checks if a roster file of that name exists) and getDirectoryOfRosters (that gets the roster directory). Since rosterHandler.java uses roster.java one or more times, and roster.java can exist without rosterHandler.java, they have an aggregation relationship.

### sounds.java
- is a simple class that handles all of the sounds. It holds our enum that's used to specify the sound to play. You pass a enum to the playSound java method which will handle all of the rest.