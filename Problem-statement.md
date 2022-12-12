### Battle bots 

**Character mechanics -**
	The idea of the game is to build a battle bot by selecting a certain level in each attribute. The attributes include constitution, defense, strength, and luck. Constitution will decide the health points of your robot. The defense will be used to determine how much damage is negated (will be a ratio). The strength is a measurement on how much damage your robot will deal with each attack. Finally, luck will be used in a roll dye to determine if you critical strike (deal more damage) or block an incoming attack. Additionally, special behaviors will be chance based and will include but not be limited to:

Generation 1 (basic special behaviors)

* `Shield block`: Have a constant chance to block critical strikes but ONLY attacks that are critical.
* `Shield bash`: Have a chance to have an additional multiplier attached to your critical strike (crits deal more).
* `Dodge roll`: Randomly, an incoming attack will miss. 
* `Ground slam`: Buffed crit and chance for your critical strike to prevent the opponent’s next attack.
* `Life leech`: Whenever you deal damage a certain amount of that damage is returned as health back to you.

Generation 2 is our interpretation of an element based inclusion. So we will have 3 elements that will have a weakness and strength relationship. This relationship is as shown:

- Grass is strong vs Water
- Water is strong vs Fire
- Fire is strong vs Grass

Each robot will have 1 element and and based on that will have 2 special behaviors as follows

### `Grass`
- Vine whip - Smack the enemy robot with a mechanical whip that's overgrown with vegetation. (randomly increase a normal attack but more so if opponents nature is weak to Grass)
- Root grip - Reduce the enemies ability to defend themselves by constantly having roots grab them. (reduce their defend)

### `Water`
- Water beam - Shoot a pressurized beam of water at the enemy robot. (randomly increase a normal attack but more so if opponents nature is weak to Water)
- Slippy ground - Reduce the enemies ability to attack by making them slip. (reduce their strength)

### `Fire`
- Fire punch - Punch the enemy robot with a flame fist. (randomly increase a normal attack but more so if opponents nature is weak to Fire)
- Burns - Reduce the enemies constitution by covering them in burns. (reduce their constitution) 


Once the robot’s attributes and special behaviors are decided, you will then have the option to choose what graphic represents that specific robot. Then you will have the ability to save them with no limit to how many can be created. This creates the ability to also save teams of robots to send into battle and trial their success rate. 


***


**Battle mechanics / pacing -**
Now that you’ve created your robot we can get into the battle mechanics. The goal is to provide a balanced but specialized game, with different builds trumping others with the main objective being to build a team of robots that average wins greater than your opponent. This means wild card builds can potentially trump more conservative builds each focusing on a specific counter. Once you have created and selected your team for the match you can fight either a player locally or fight the CPU’s builds. Players will have the opportunity to build 3-5 robots. These robots are then placed in a roster that are battled against each other. Once all of the battling is done a log will be shown describing who won and the match information. At the end of the matches, a victory or defeat screen will be shown detailing who won the most matches.

The game will be heavily focused on providing pleasing but minimal graphics. We wish to keep the game as minimal as possible with likely multiple revisions resulting in our polished final look. While the graphics won't be complex, we will be providing sound effects to make the game more immersive. The sound effects will be small bits of audio during the fight.


***


**Technical information -** 
	Battle bots will be based in java as it will allow us to use tools given for this project. Inside of java, we will be using a multitude of frameworks, methods, and data types all of which are included in the default java library. One that isn't included is

* `Javafx` - This will likely be the main source of our music, sound effects, and graphics. Javafx is an easy and well known source for playing audio files and implementing graphics.
 


***


## **Wrapping up -**
I’d like to spend a bit talking about smaller details to better visualize the scope of the project. We will work on having a seamless experience with all parts of the game solely being displayed inside the swing window(s). Currently planning to have music included in everything from the menu to the victory screen. Have each robot, and potentially rosters, be a simple file that can be exported and imported into any game install. Playable on Windows, macOS, and Linux. Each match should be different by using randomly determined multipliers. Additionally, we’d like the CPU to use either player-chosen or bots that come preinstalled. Please note any and all specifics can and will be changed as required.

