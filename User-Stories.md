
***


## 1.0 – Robot creation _(Implemented)_

As a user, I want the ability to create custom robots so that I can have them fighting each other.

**Elaboration:** Users will have an entire suite of tools to design, create, modify, test, and save their created robots. 

**Constraints:** None 

**Effort Estimation:** 21

**Acceptance Test:** All tools used to create, modify, test, and save need to be able to handle all potential creations and valid sequences of actions. Any shortcomings need to be corrected and then thoroughly tested after the changes.

### 1.1 –  Robot Attribute Point Allocation _(Implemented)_

As a player, I want to be able to create a robot with customized attributes so that my robot will be able to perform the way I desire. 

**Elaboration:** I should be able to allocate a set amount of “attribute points” so that I can customize my robot to perform a certain way. For example, if I want my robot to have a lot of ‘strength’ and ‘constitution’ (health) so that it is capable of performing a larger number of more impactful attacks, I should be able to allocate attribute points so that I get these attributes, while sacrificing attribute points that could have been assigned elsewhere, such as ‘luck’ or ‘defense’.

**Constraints:** There should be a set number of attribute points to be allocated across the different attribute fields.

**Effort Estimation:** 3

**Acceptance Test:** Perform attribute point allocation and view the point distribution across all fields once done. If it matches what the player input, then the attribute point allocation is working correctly. 

### 1.2 – Export and Import Robots _(Implemented)_
As a user, I want to have the ability to save and import any robot I create so that I don't have to recreate the robot.

**Elaboration:** The user should be able to avoid recreating the same robot and be able to share it around, or to use it on a different machine. 

**Constraints:** Not able to save multiple robots with the same name.

**Effort Estimation:** 3

**Acceptance test:** Once the robot gets created, we save all its stats and abilities into a text file that will be exported into a file called the “robots name.txt”. We can later import the robot back by using all the saved values. The exported file can be moved and used on different machines that contain the game.

### 1.3 – Implement Character summary before match _(Implemented)_

As a user, I want to be able to see where I allocated the attribute points towards. This will help towards not creating robots that have the same attributes.
 
**Elaboration:** Users will have the ability to output a summary of the robot they have created. The summary will include showing how many points were allocated to all of the attributes available, the name they used for that specific robot, and what kind of special behavior they have.  
 
**Constraints:** None
 
**Effort Estimation:** 2
 
**Acceptance Test:** Thoroughly test the printed summary, to see that it includes the needed information for each robot that has been created. Also check that if robots were to be deleted that summary will not show up. 

### 1.4 – Randomizers _(Discarded)_

As a user I want to see a randomizer for names and/or attributes when creating the robots so that I do not have to focus on creating all the robots and just try out the game.

**Elaboration:** Two randomizers for name creation for robots and for the attributes of the robots. Users will not have to come up with a name for the robot and just focus on picking the attributes. Or if they are not sure on how many points to use in each attribute to make a decent robot they can just use the randomizer and see how that particular choice does and adjust it later on to make it better.

**Constraints:** Using maximum amount of points given for attributes. Limiting the amount of names in the list for the randomizer.

**Effort Estimation:** 2

**Acceptance Test:**  Test boundaries with randomizer so there won’t be any out of bounds errors. Also making sure when using the randomizer when creating the attributes of the robot, for it to use all the points available and not use more than there are.



***

## 2.0 - Have my robots battle others _(Implemented)_

As a user, I want to see the robots visually battle each other so that I know what is going on.

**Elaboration:** Users must be able to see and/or hear the robots battling on the screen and seeing their remaining health. Having sound cues or visual effects when a hit connects or if it a robot dodges.

**Constraints:** None

**Effort Estimation:** 34

**Acceptance Test:** Running tests to check if the visuals and sounds are syncing up correctly. Checking once a robot is hit if their health is decreased by the correct amount.

### 2.1 –  View the constitution defense and strength _(Implemented)_

As a user I want to view the constitution, defense, and strength so that I am able to determine the robots performance.

**Elaboration:** Users must be able to see the changes in the constitution, defense or strength during a battle so they can implement different techniques to win. The user will be able to observe if the robot that was created is the most effective robot and if not, they are able to make adjustments to the attributes so that they can create a winning robot team.

**Constraints:** None

**Effort estimation:** 5

**Acceptance Test:** During every battle constitution, defense, and strength need to be updated upon any changes to their value. If a change occurs late or before an expected effect that behavior (ordering) must be corrected.

### 2.2 - Create and edit a full roster of robots _(Implemented)_

As a user, I want to be able to edit my roster of saved robots so that if I have a robot that is not strong I can delete it and develop more.

**Elaboration:** Users should have the ability to change the roster of robots by adding or deleting, so that they are able to develop a strong team for battle.

**Constraints:** Cannot delete robot and then restore robot.

**Effort estimation:** 13

**Acceptance test:** Ability to create a robot and save it to the roster then display the roster and select the robot that must be deleted.


***

## 3.0 - Visuals _(Implemented)_

As a user, I want to be able to see the robot's action during battle, so that I can see the action getting made.

**Elaboration:** Seeing the actions that the robots take as well as any other indicators that can be useful.

**Constraints:** Having simple graphics or at least nothing too complicated that javaFx can't  handle.

**Effort Estimation:** 34

**Acceptance Test:** Seeing if all the visuals are synced up to all the actions the robots will have. 
   

### 3.1 - Fighting mechanics balancing _(Implemented)_

As a user, I want to play a game that has balance in its mechanics so that I can enjoy the experience of coming up with unique builds.

**Elaboration:** The fighting mechanics of BattleBots will be very complex and as such the game needs to have balance. This will prevent players from discovering builds that are significantly better on average than others.

**Constraints:** None

**Effort Estimation:** 13

**Acceptance Test:** Test a wide range of builds and each should win at a rate consistent with others (disregarding niche builds). 


### 3.2 - Include Sound Effects Related To Fighting _(Implemented)_

As a user, I want to hear some sort of sound effects throughout my robots fight, related to attacking, defending, and special behaviors so that the fight feels more immersive.

**Elaboration:** I want there to be little sound effects like metal clashing as the robots attack, or a “clunk” sound when I block an attack, or a “whoosh” sound when I dodge, and I would like there to be a unique sound for each of the special behaviors to further their uniqueness.

**Constraints:** Only plays a sound effect in specified scenarios. For example, the sound effect for the Ground Slam special behavior should only play when Ground Slam is activated.

**Effort Estimation:** 8

**Acceptance Test:** Have some robots fight and listen to the sounds that occur during the fight.


***

## 4.0 - Gen 2 implementation _(Implemented)_

As a user, I want to be able to have a different type of attributes and special behaviors.

**Elaboration:** Users will have the to chose between gens when they are creating and fighting robots. For gen 2 it will be themed around elements, this will be seen on the attributes and special behaviors, they will be based on the 4 elements (water, fire, air, earth).

**Constraints:** No constraints

**Effort Estimation:** 21

**Acceptance Test:** Be able to have the attacking balanced and there being lingering effects for certain elements. There no being conflict when choosing between the first or second generations.


***

## 5.0 - Polish game _(Implemented)_

As a user, I want to play a game that’s polished and doesn’t contain any blatant issues or discrepancies with other segments of the game. So I can stay immersed in the game and not face troubleshooting issues. 

**Elaboration:** BattleBots needs to through the entire development cycle fix glitches, bugs, or glaring inconsistencies with any part of the game.

**Constraints:** None

**Effort Estimation:** 55

**Acceptance Test:** Test the entire gameplay loop and all menu options to discover any inconsistencies so they can be solved. 
 

### 5.1 - Improve graphics / make them consistent _(Implemented)_

As a user, I want play a game with polished graphics. 

**Elaboration:** BattleBots should have graphics that are polished and consistent throughout the entire experience

**Constraints:** None

**Effort Estimation:** 21

**Acceptance Test:** Test an entire gameplay loop and ensure the none of the segments are jarring or inconsistent with any other segment.

