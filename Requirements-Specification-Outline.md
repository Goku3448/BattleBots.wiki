# Requirements Specification for Battle Bots

***

## 1.0 Introduction
### 1.1 Purpose of Product
Battle Bots is a small game where you get to create your robots to battle against others. The goal of the game is to create a winning Battle Bot team by editing the robot's strength, constitution, defense and luck. This product is designed to be both challenging and engaging. While the user can modify attributes, there will also be special behaviors, as well as "nature" (fire, water, grass) of a robot that will give an advantage to the players or the enemies to equalize the playing level. This product is created for single players. The player will create a team of 5 robots to send into battle against another team. Once the battle is over there will be a display of the battle information and outcome of the winning team.

### 1.2 Scope of Product
Battle Bots will be a game where the user can create their own rosters of custom robots with different attributes and strengths to fight against an included randomly generated roster of CPU robots or other rosters that have been created. The game will save the robots and have a roster of the robots to be used. Will also include graphics and sound to enhance the fighting experience. 

### 1.3 Acronyms, Abbreviations, Definitions
	Attributes:
		- Strength: determines damage dealt to opponent
		- Defense: determines amount of damage blocked 
		- Constitution: determines starting hit points 
		- Luck: determines chance of a critical strike
	Special behavior:
		- Shield block: Chance to block critical strikes 
		- Shield bash: Chance to have a multiplier attached to the critical strike
		- Dodge roll: Chance of incoming attack will miss
		- Ground slam: Chance of stunning opponent
		- Life leech: Chance of getting life when dealing damage to opponent
    Natures:
            - Grass: Gives the robot access to "Grass" special behaviors (Vine Whip, Root Grip). Grass is strongest against Water.
            - Water: Gives the robot access to "Water" special behaviors (Water Beam, Slippy Ground). Water is strongest against Fire.
            - Fire: Gives the robot access to "Fire" special behaviors (Fire Punch, Burns). Fire is strongest against grass.

### 1.4 References
[Problem Statement](https://github.com/NMSU-CS-Cook/cs371-fa2022-project-battle-bots/wiki/Problem-statement )

[End User Profile](https://github.com/NMSU-CS-Cook/cs371-fa2022-project-battle-bots/wiki/End-user-profile)

***

## 2.0 General Description of Product

### 2.1 Context of Product
Battle Bots will be available for Windows, mac, and Linux. The game will be created and developed using the Java environment with the javaFx Library.

### 2.2 Domain Model with Description
Menu class acts like a hub, as it's where we call to created robot, roster and starts battle. As the battle is running it sends information into the summary object. 
![SCR-20220929-lzu](https://cdn.discordapp.com/attachments/331581052759834624/1043260073117499442/image.png)


### 2.3 Product Functions (general)
Some functions of the product are the creation of robots by selecting a certain level in each attribute, with a special behavior, nature, and sprite for the robot also being included. Being able to create and customize the rosters you want to use for each battle, this includes the customizations of already created robots and being able to delete them if they aren’t needed. 

### 2.4 User Characteristics and Expectations
Our users should have basic knowledge on using a computer and being able to install Java (Version: 19.0.1 or higher) and JavaFX, as well as having some experience with game interfaces. Being able to read simple text in English. As for expectations, users should be curious and to want to experiment with creating several robots to see how changing some of the abilities will create a new unique robot that can be stronger than the previous one. 

### 2.5 Constraints
Battle bots will be constrained to (windows, mac, and Linux) devices. The device needs to have java (Version: 19.0.1 or higher) installed along with the javaFX jdk.

### 2.6 Assumptions and Dependencies
Battle bots will depend on the user having a pc that has java (Version: 19.0.1 or higher) and javafx installed. We will also assume that the user has a mouse and keyboard to be able to interact with the game.

***

## 3.0 Functional Requirements
[User Stories](https://github.com/NMSU-CS-Cook/cs371-fa2022-project-battle-bots/wiki/User-Stories) 	

***

## 4.0 System and Non-functional Requirements
### 4.1 External Interface Requirements (User, Hardware, Software, Communications)
The project will use java (Version: 19.0.1 or higher) as the interface.

NF.4.1.1. Needs java (Version: 19.0.1 or higher) installed

NF.4.1.2 Needs javaFX installed 
	
### 4.2 Performance Requirements
The performance Requirements of the project will be fairly light weight.

NF.4.2.1. A computer that can handle minor graphical processing.

### 4.3 Design Constraints
The project's external constraints are time management, and graphic style.

NF.4.3.1. Time management 

NF.4.3.2. Project can only support one player at a time

### 4.4 Quality Requirements
Users can expect simple and minimalistic graphics as well as the sound design.

NF.4.4.1. Simple GUI’s

NF.4.4.2. Simple Graphics 

NF.4.4.3. Simple sound effects 
      
### 4.5 Other Requirements
N/A

***

## 5.0 Appendices
N/A