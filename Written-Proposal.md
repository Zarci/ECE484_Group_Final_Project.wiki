# ECE484 Final Project Proposal

## Group Members: Chris Lallo, Blake Rile, Caroline Van Neste, Mark Copeland

### Introduction

We will be implementing a version of pinball using a cardboard frame. Specifically, the theme of our game will be based on the Celtic Football Club. The objective of our game is to use the "flippers" and hit the ball into the goal to score points. There will be obstacles on the field that obstructs the path of the soccer ball (marble) causing a loss in points.

---

### Components

Below are the individual components of the project, which are divided amongst the group.

---

### Concept Art
![](https://github.com/Zarci/ECE484_Group_Final_Project/blob/main/img/pinball%20v2.png)
---

### Theme

* The play area will be painted green (like grass) and a goalie box & penalty box will be denoted with white paint marker lines
* The flippers will be redesigned as "cleats" and 3D printed for strength

### Flippers

The flippers will be driven by servo motors and triggered by push button potentiometers on the side of the pinball machine. Ensuring that the servo motors can withstand enough torque to launch the balls will be challenging.

### Plunger

The plunger will be purely mechanical and spring loaded with rubber bands.

---

### Moving Defenders / Goalie

For the jackpot, the player is expected to score a goal at the back of the machine while having to dodge other stationary players and a moving "goalie" that is inside the goal. The ball will be then returned to the ball return and they will begin their free game as per the rules of the jackpot. This aspect of the build will have two key components: the hardware side and the software side. The hardware component will include the actuators that will move the goalie back and forth, the ball return from the goal, the "players" blocking the goal, and all related sensors that will indicate when the ball has hit or entered a given area. The software side will include the movement of the goalie and getting the sensors to communicate to the master microprocessor for score keeping, jackpot, and audio cues based on where the ball hits/goes.

---

### Audio

Throughout the game, several different sounds will be outputted to the user. For example, when the player initially launches the ball, they will hear the crowd roaring. As the game goes on, crowd cheers will be heard. I will accomplish this by reading audio files from a prepared micro-SD card attached to an Arduino with a micro-SD adaptor. Audio will be outputted through speakers located in the corners of the play field.

### On-Field Systems

On-field systems are part of the primary user experience. The play field will be populated with several pop-up players. As goals are scored, more and more defenders will be raised onto the playing field using servo motors. A pop-up referee will also be introduced onto the play field at a certain number of goals. Hitting either of these will send signals to the LED system, resulting in unique flashing lights around the field. Hitting the referee with a ball will result in the reversal of the player's flipper controls. This will be accomplished using two thinly separated pieces of copper tape. When struck with a metal ball, a path of conductivity will be created, allowing a signal to be sent to the main system.

#### Goalie & Defenders Flip up art.

![](https://github.com/Zarci/ECE484_Group_Final_Project/blob/main/img/flipup_graphic.png)


---

### LED Strip

The LED strip will be placed along the sides of the playfield and will have multiple uses while the game is being played.

* At all times when an "Game Event" isn't currently taking place, every other light will be alternating the Celtic's colors (Green/white)
* [Game Event]: When a goal is scored, the lights will display a "celebration" effect
* When the ball is shot out of the launcher, a led follow effect will take place, simulating it's launch
* [Game Event]: Referee is hit - RED Card - Lights go red for some delay
* [Game Event]: Defenders are hit
* [Game Event]: Goalie is hit
* & more to add in development

### LCD

The LCD will display the player's score, which will be affected by the following:

* Hit any object (player) on the field: score is subtracted & amount is dependent on state of game
* Score a goal

## Timeline

Our project timeline is modeled below in a Gannt chart.

![image](https://github.com/Zarci/ECE484_Group_Final_Project/assets/118037135/018ea89d-c3fd-4fc6-829b-d6140a31cb37)
![image](https://github.com/Zarci/ECE484_Group_Final_Project/assets/118037135/4a6080b7-5653-4423-8e49-9d5bfb619b0a)
