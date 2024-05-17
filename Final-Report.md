# ECE484 Final Project Report

## Group Members: Chris Lallo, Blake Rile, Caroline Van Neste, Mark Copeland

### Introduction

Our group implemented a version of pinball using a cardboard frame. The theme of this game was centered around the Celtic Football Club. Given a soccer theme, the player's goal is to launch the soccer ball (a metal ball) into the goal, avoiding defenders and the goalie on the playfield. Hitting these obstructions results in losing points while scoring goals awards them.

Below are images of the entire pinball game (left) and the underside of the playfield (right). For a picture highlighting the relevant components of the design, see the [appendix](https://github.com/Zarci/ECE484_Group_Final_Project/wiki/Final-Report#appendix).

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/810a6765-e1dd-4360-a01b-92ed8cbd95cb" height=35% width=35%>
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/a4c4c02a-a182-45f3-bc2d-9cc220de8f5c" height=35% width=35%>
</p>

---

### Play Field Overhaul

## On-Field Systems / Play Area

Our idea for the play area was to build a 'pop-up' reciprocating mechanism that would act as our goalie and defender. Below is a simple MS Paint mockup of what this should look like.

![flipup_graphic](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/6c0e9445-be05-4c46-8104-b0aefdbc5226)

Before describing how those are designed to work, we decided to move away from a cardboard play area and laser-cut a stronger one out of maple plywood. To do this, a DXF with the exact dimensions of the original cardboard play area is needed. You can find this file [here](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/blob/main/Design%20Files/pinball_playarea.dxf).

![image](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/0e1fc9c7-0ef4-4286-81b3-3e80c5c52f6a)

From here, We started planning where everything would be placed on the field. This would include the goalie, defenders, and goal. We then considered the 
appropriate distances from the goal to which they should be placed so the difficulty was balanced. Going to the Laser-cuter, we cut out slots for our people to pop out of. Below is an image before we painted and installed everything, ensuring everything fit.

![laser-cut](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/a0854ee6-3f83-4862-9ad1-caaf72695972)

The belt/track system would reciprocate the player's gantry along a predetermined path. This system needed a case that could be attached to the underside of the playfield. This was designed in AutoCAD to be 3D printed. This system had a synchronous timing belt wrapped around two timing pulleys, one attached to a stepper motor so that we could have precise control over the defender's movements.

![belt plate_annotated](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/c4afc376-08eb-4443-9cf2-3f6d82795d15)

Attached to the belt is a bracket that holds a servo. When rotated 90 degrees, the servo moves a flagpole-shaped piece of wood through the cutout slot and onto the play area. In the image below, notice how this bracket has a linear slot for the guide rail, so the "player" only moves in a straight line, preventing binding on the slot cut out of the play area.

![servomount v2](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/a71bf64b-e4d2-4d00-8919-b2d8d15dd236)

Guide Rail

![guiderail v2](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/049fdbbf-31d0-467a-b381-69dc49212d27)

Guide Bracket - Prevents the servo from twisting and falling when the Field is flipped over.

![guideBracket v3](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/7f6cba59-5b7a-4710-a475-21e6eb859afe)

Because the belts needed to be taught, contributing to the servo gantry tracking straight like previously mentioned. A spring was used on the belt to help do this, but the first version of this design for the Belt Track system kept bending. 3D printing became too malleable and unreliable after many uses. Below is an image of the first iteration of the design. Adding a wall that opposed these forces at 90 degrees to help prevent it from bending while also acting as a mounting point.

![beltPlate1 v2](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/c69fa5d9-a4cd-41e0-b8d9-f7f1b57dbcab)

When testing this system, It was found that the belt's stepper motor would slowly lose its positioning over time. This wouldn't work for our design because we didn't want to run into a situation where the "player(s)" would run into the limits of the cutout slot and bind up the stepper motor. We solved this by adding a limit switch to one of the sides of the slot; this way, we could detect when the servo ran into it (pressing it like a button), setting that position as zero. Then, since the distance to the other side (delta) was always the same, that delta could become a hard-coded value (in steps).

![b2](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/5b1ab199-73df-44bd-a77a-e1b849bee0ea)

### On-Field Systems

The on-field systems include the movement of the defense (goalie and defenders), hit detection, and the overarching game system.

#### Game System

The design of the overarching game system consisted of communicating data between two Arduino Unos (which handle stepper motor logic) and an Arduino Mega (which handles game logic, hit detection, audio, and display).

The Arduino Mega plays specific sounds depending on which objects on the field are hit and plays songs otherwise. Additionally, if a goal is scored, the user earns 100 points and a goal. If the goalie is hit, the user loses 15 points. If the defenders are hit, the user loses 10 points. These changes are recorded on an I2C liquid crystal display (LCD), as shown in the image below.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/8e98eeb9-2e07-46d8-82e5-a5d922c99edc">
</p>

When the first goal is scored, the Arduino Mega sends a signal to the first Arduino Uno, which handles the goalie's stepper motor. This signal tells the Arduino Uno to begin running the stepper motor and to raise the servo that the goalie is attached to when it is safe to do so. When the third goal is scored, the same process is applied to the second Arduino Uno, which handles the defender's stepper motor and servo.

#### Movement of Defense

The movement of each set of defenders is controlled by a stepper motor, which runs a conveyor belt. The conveyor belt moves a servo with a wooden figure attached across the playing field. The movement of the defense was achieved with the **AccelStepper** library, allowing for non-linear movement of the stepper motor, which is crucial for avoiding stalling. When initially prompted to move, the stepper motor slowly approaches a safety switch mounted on the rear of the playfield. When this switch is activated, an interrupt triggers to set this as the new zero position. Next, the stepper runs a fixed number of steps to the end of its rail. Then, it returns to its previously set zero position. Finally, the motor will slowly go in the same direction until the switch is activated, allowing the process to repeat. By setting a new zero position every time the motor completes a cycle, any inaccuracies in the motor are avoided.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/blob/main/Media/Defense.gif">
</p>

#### Hit Detection

Hit detection was used on the playfield to trigger events (audio, pop-ups, etc.). This system was implemented using two perpendicular layers of copper tape. One layer was injected with 5 volts, while the other layer was attached to a digital input on the Arduino Mega through a 330 
Ω pull-down resistor. An interrupt was then attached to this pin, and a non-yielding debounce was applied to avoid triggering events multiple times per hit. When the metal ball came in contact with both layers of tape, the 5-volt signal flowed to the digital input for reading.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/bc27814a-adad-4761-a211-2fe9530344fa">
</p>

---

### Ball Return

When a ball falls behind the flippers, the player presses a button to return it to the launcher. This is done using a 5-volt solenoid connected to a 5V pin and a digital pin for sending signals, a button to initiate the solenoid, and PVC piping to route the ball back to a slot above the ball launcher. Below is a pin layout of the solenoid (left) and a Fusion 360 CAD piping system (right) schematic.

<p align="center">
<img src="https://core-electronics.com.au/media/wysiwyg/tutorials/aidan/Solenoid-Fritz-2.png" height=50% width=35%>
<img src="https://github.com/Copelama/Pinball-Project/blob/main/FinalProjectAssets/PipingSystem.png" height=35% width=35%>
</p>

---

### Audio

Throughout the game, several different sounds are played. When the user launches the ball into the goal, an announcer screams, "GOAL!" The crowd makes a disappointed sound when the ball strikes either the goalie or the defenders. Finally, when no game events are fired, several chants and songs from Celtics football games are played. This is achieved using a **DF Player Mini Audio Codec**, which reads MP3 files from a MicroSD card.

The DF Mini was attached to a 3-watt speaker via **SPK_1** and **SPK_2** and powered by 5 volts through **VCC**. It was then controlled serially through the **RX** and **TX** pins, which simply routed to digital outputs on the Arduino Mega. Below is a pin layout (left) and an image (right) of this device.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/55139263-4036-47da-8a21-a0a613508aee">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/0ace3462-5a09-4dc8-984e-dceca84a0064">
</p>

---

### Video Demonstration

A short video demonstrating the aforementioned features can be found [here](https://www.youtube.com/shorts/AGOSfGL_rGc)

---

### Appendix

#### Detailed Underside View

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/9d094523-cb6b-4928-8444-dfea3a7c7979"
</p>

---

### References

* [DF Player Mini Documentation](https://wiki.dfrobot.com/DFPlayer_Mini_SKU_DFR0299)
* [AccelStepper Documentation](https://www.airspayce.com/mikem/arduino/AccelStepper/)
* [I2C LCD Library](https://github.com/johnrickman/LiquidCrystal_I2C)