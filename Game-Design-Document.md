## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of the game is for the user to move/switch maze walls within a maze in order to prevent monsters (that enter the maze) from leaving. The user can either block the monsters or simply distract them before time is up.
* moving/switching the walls means simply choosing a wall and it will move either horizontally or vertically (depending on the direction it's facing) and it will simply move as many spaces as is available. So no new walls are being added.

#### Gameplay Mechanics
* As a starting point, the player will choose "play" from the main menu, the game will begin with a timer counting down, and the user will switch the walls until EITHER time is up, and no monsters have escaped; OR a monster escapes before time us up, and the player loses. The player will have a certain number of moves (currently undecided on how many moves/how the number is decided) that they can use to switch the walls. An addition I want to definitely have is the fact that when monsters "hit" a wall 3 times, they will either break (it disappears) or move it
* This would be a single player game; not social.
* Currently, I am undecided on what specific additions I will add, but a few ideas are more difficult monsters (faster, have powers), villagers in the maze that the player needs to protect, powerups in the maze that can help monsters or the player, or maybe even making a bigger maze. (unlikely any of these are going to happen)
* There is also one main rule to the game = the user cannot directly block the entrances or exit(s).

#### Level Design
* I did not originally plan on making this a level based game since each maze would be randomly generated along with the number/type of monsters, and (from what I think) if the player solves one maze, it wouldn't mean that each other maze (of a similar difficulty/type) would be 100% solvable.
* However one thing that I wanted to implement would be different "modes" in which different things like the powerups, villagers, reducing the move limit, and the new monster types would be introduced. Currently, I'm unsure of how that will be done, but it's an idea.
* I'm not opposed to the idea of making levels; I just think it's difficult to think of so many levels in a short time and design them all.


[Back to top ^](#)

---

### Technical

#### Scenes
Main menu, actual game screen, pause screen, "check on your village" screen (which would only exist if I had villagers), tutorial screen (either a tutorial game or a list of rules?)

#### Controls/Input
The user would tap on walls to move them.

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
  * "monster" class = made for creating monsters, their random generation, and their ability
  * maze class = made for creating the actual maze, the random generation of a new maze each time new game is played, creating walls and their ability to move, creating the limit where the user cant directly block entrance/exit 
* SKS
  * actual maze, monsters, movable walls

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]
* finishing playable maze with monsters
* creating time limit, move limit
* creating random generation of monsters
* finish monster's ability

#### Week 1
_planing your game_
* Confirm final design of game (modes, how it looks, how it should work fully) [1/2 days]
* finishing choosing assets for the graphics, options for mazes [2 days max]
* start creating mazes
  * start with creating a basic maze (using grid array, nil values to turn walls on/off), create other sets of mazes w/out any abilities yet[2 days]

#### Week 2
_finishing a playable build_
* maze basics

ANYTHING ABOVE THIS IS BASICALLY A LIE DO NOT LISTEN

#### Week 3
* continue building the MVP of the game with only the monsters going through the maze and the user able to block [5 days]
  * DONE finish creating generating no ability mazes (1 day)
  * connect code to graphics --> creating a visible maze with color sprite, touchable walls (1.5 days)
  * start and HOPEFULLY finish the "moving of walls" (2.5 days)
  * start creation of monsters => create image for monsters (dots) + connect them to code v basic [<1 day]


#### Week 4
* Finish remaining work for monster basics = basic abilities to move & turn [2 days to start with basics] + to be able to hit a wall and be blocked [1 day for basics]
* clean any starting monster/maze basics bugs
* Start monsters AI of pathfinding (3 days)

UPDATE BELOW
* start random generation for + monster spawn rate [1 more day to finish)


#### Week 5
_starting the polish_
* begin + finish monster ability [4 days]
* main menu & pause screen [1 day]
* work through game (user tests) & fix any bugs/potential problems (finish final fixes) [5 days]

#### Week 6
_submitting to the App Store_
* prepare to submit to app store, polish pitch, app store submission
[Back to top ^](#)