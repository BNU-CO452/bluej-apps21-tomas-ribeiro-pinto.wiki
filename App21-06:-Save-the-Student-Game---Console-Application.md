*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks)

**Synopsis (Included in the game menu):**

Welcome to Save the Student! Save the student is an exciting new game about the daily life of a university student. Pick a student among the available characters, and save them from disaster by leading them to their graduation ceremony successfully! For this, you will have to navigate through the campus and complete the challenges of each academic stage. But be careful! You might catch the freshers’ flu, fail an assignment for being too drunk or even because you lost all your money in that cheap takeaway food…
Are you up to this challenge or will you let your character fail to graduate?

**How to win the game:**
The game is simple and consists in navigating the campus to complete challenges. Each location has a challenge or a type of interactive play that increases or decreases player's grades or score, according to their performance. The score attribute is related to social and health behaviour of the player, whereas the grades attribute is more related to the academic success of the player while in the game.

To graduate, which is the objective of the game, the player needs to complete all the 7 challenges available and achieve 50% or more in score and grades at the time of graduation to win the game. The player has to think about the best strategy to increase both social and academic levels to have the best performance. If the player falls below 20% (included) while in the game, they lose it because they are expelled from university. 


This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
  
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)     
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)      
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://grack.com/demos/adventure/)

## User Requirements (10 Marks)

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as score and grades.
2. A set of Items that the player can pick up and use(minimum of 4)
3. A Map object that contains a set of at least 8 interconnected campus locations
4. An increased set of recognised commands like music and buy (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game - graduation -, and losing the game - falling below 50% of score or grades.

## Zuul Locations (10 Marks)
![Zuul Starting Locations](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/App21-06%20Game/game_map.png)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 

![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/App21-06%20Game/game_classes.png)

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from outside  | "Go South" from outside | Enter Pub | Entered Pub | |    
| 02 | West from outside | "Go West" from outside | Enter SU | Entered SU and started challenge | Asks for student card. When card is picked up, the player can enter the location |
| 03 | Wrong Direction | "Go" from outside | Go where? message| Message displayed successfully | |       
| 04 | Wrong Direction | "Go Home" from outside | No exit in this direction | Message displayed successfully | | 
| 05 | Take item in outside | "Take card" from outside | Card added to Inventory | Card added to inventory successfully | |  
| 06 | Take sanitizer in reception | "Take sanitizer" in the reception | Sanitizer added to inventory and received points for taking it | Message and score increased as expected | |  
| 07 | Take sanitizer again | "Take sanitizer" | Sanitizer is already in inventory message | Message displayed successfully | |  
| 08 | Take pencil | "Take pencil" | There is no such item in current location message | Message displayed successfully | |  
| 09 | Go to halls and complete challenge | "yes" | It should increase grades and score | Challenge completed and both attributes increased | | 
| 10 | Go to café and complete challenge | "Yes" | Caffeine is not good for you message | Message displayed successfully | |   
| 11 | Go to pub and buy score without coins | "Buy score" | There is no enough coins in wallet message | Message displayed successfully | |   
| 12 | Go to pub and buy score with coins | "Buy Score" | Score increased by 5% | Message displayed successfully | |   
| 13 | Show map | "map" | Text map is printed | Map displayed successfully | |   
| 14 | Turn off music | "music" | Music turned off message | Music was turned off | |   
| 15 | Go to café and collect coins  | "wallet" | No coins in this location message | Wrong message displayed | The wallet command, even though is restricted to location, is not restricted to challenge |   
| 16 | Go again after completing challenge to café and collect coins  | "wallet" | No coins in this location message | Message displayed successfully as expected | | 
| 17 | Go to second challenge in lab  | Input answers as "c" and "d" | One question answered correctly | Message displayed successfully | |   
| 18 | Type a wrong command | "look" | Random spelling check message | Message displayed successfully | | 
| 19 | Quit the game  | "quit" | Quits the game and prints goodbye message | Quits the game with success | |    
| 20 | Go to graduation and win the game by taking diploma  | "take diploma" | Music and winning popup window | Message displayed successfully | |  
    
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
   
![Example Game](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/App21-06%20Game/game_1.png)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/App21-06%20Game/game_2.png)

## Programming Issues (20 marks for 10 issues)
1. While implementing the take command required to create two new HashMaps but those were not restricted to locations.
2. Creating the option to choose between players, was throwing null exceptions. I had to research on static methods to fix this.
3. Creating a music background feature only works with .wav files and required to learn from Clip and other classes to make it work. 
4. Consistent design between classes was also a difficulty.
5. Enabling different challenges in each location.
6. Using a specific player pre-defined score and grade.
7. Creating a swing window that was centred to the middle.
8. Creating a long description that would change between locations and challenges.
9. Challenge selections were often long and confuse. I used a switch to simplify.
10. Making the game quit when lost or won.

## Application Evaluation (10 Marks for 5 improvements)
1. The scanner can be improved to recognise that no new input has been done, instead of doing the last command.
2. The game could have more challenges that use more often the items picked up by the user.
3. The game could get a better graphical design and a GUI implementation in the future.
4. Currently, the game can only play music from the programmer computer's which throws exceptions when tried to play a JAR distribution in another computer.
5. Improve Story Class, that contains the plot for the game, to be easier to read to other programmers in order to maintain the code.