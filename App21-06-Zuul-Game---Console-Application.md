# App21-06: Zuul Game - Console Application

## Description (10 Marks)

This game is based on the scenario of obtaining the parts and hardware required to build a functioning PC setup. The map for the game is based on a disjointed technology store, with all the items that the player will have to collect being scattered around various locations. The objective of this game is for the player to explore the various locations within the store to be able to locate and collect the required items. The player will have to find these items with no clues given as to where each item is located, giving the game a more challenging and time consuming aspect of having to explore every part of the map in order to succeed at winning the game. In order to win the game, all the items have to be collected by the player and it is impossible to win the game if one or more item is left uncollected by the user, just like if a PC was missing a key piece of hardware, it wouldn't be able to run. This gives the game a realistic aspect as well as the fun and entertaining aspect. 

This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
  
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)     
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)      
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://grack.com/demos/adventure/)

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
![Zuul Starting Locations](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/Map.jpg)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 

![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/Use%20Case.jpg)  

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App21-06%20Classes.jpg)

*The student should include a more detailed Class Diagram *

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from Outside | "go north" from Outside | Enter Store Entrance | Entered Store Entrance from Outside | |    
| 02 | East from Store Entrance | "go east" from Store Entrance | Enter Miscellaneous Section | Entered Miscellaneous Section from Store Entrance | |    
| 03 | Wrong Direction | "go south" from Miscellaneous Section | Go where? Message | Error Message displayed | No Exit exists for this instruction |    
| 04 | Enter Staff Area | "go north" from Aisle 6 | Enter Staff Area  & Game Ends | Entered Staff Area but Game not fully ended | Still displays an exits list, albeit blank |    
| 05 | Incomplete Finish | "finish" with insufficient Items/Low Score | Game Over Message | Game Over message displayed | |    
| 06 | View Score | "score" | Prints the Player's score and Item Percentage | The Player's Score and Item Percentage is printed | |
| 07 | Pick Up Nonexistent Item | "take usb-stick" | Take what? Message | Error Message displayed | usb-stick Item does not exist |    
| 08 | Pick up Item in wrong location | "take hdmi-cable" in Aisle 1 | Take what? Message | Error Message displayed | hdmi-cable Item located elsewhere in the Map |    
| 09 | East from Accessories Section | "go east" from Accessories Section | Enter Staff Area | Entered Staff Area from Accessories Section | |
| 10 | Leave Staff Area | "go south" from Staff Area | No exit Message | Error Message displayed | No exits assigned to Staff Area |    
| 11 | Take Item again | "take keyboard" after being picked up | Take what? Message | Error Message displayed | Item already picked up |    
| 12 | Finish when Complete | "finish" | Prints Game Won message | Game Won Message printed | | 
| 13 | East from Aisle 6 | "go east" from Aisle 6 | Enter Aisle 7 | Entered Aisle 7 from Aisle 6 | |    
| 14 | Wrong Direction | "go south" from Aisle 1 | No exit Message | Error Message displayed | No exit assigned to south of Aisle 1 |    
| 15 | Wrong Direction | "go outside" from Store Entrance | Go where? message | Error Message displayed | No exit named outside exists |     
| 16 | Pick up Item | "take cpu" from Aisle 1 | cpu Item removed from Aisle 1 | cpu Item removed from Aisle 1 and added to Player | |    
| 17 | South from Aisle 2 | "go south" from Aisle 2 | Enter Components Section | Entered Components Section from Aisle 2 | |    
| 18 | Wrong Direction | "go north" from Aisle 5 | No exit Message | Error Message displayed | No exit assigned to north of Aisle 5 |  
| 19 | West from Accessories Section | "go west" from Accessories Section | Enter Aisle 4 | Entered Aisle 4 from Accessories Section | |    
| 20 | Restart Game | "restart" | Game resets and restarts | New instance of Game started | |                  
## Game Walkthroughs (Testing 40% of total)

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo1.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo2.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo3.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo4.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo5.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo6.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo7.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo8.jpg)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-sambaker149/blob/master/app216-zuul/demo9.jpg)

## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 5 issues and a total of 10 issues*

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*