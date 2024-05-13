# ECE484 Final Project Report

## Group Members: Chris Lallo, Blake Rile, Caroline Van Neste, Mark Copeland

### Introduction

Our group implemented a version of pinball using a cardboard frame. The theme of this game was centered around the Celtic Football Club. Given a soccer theme, the player's goal is to launch the soccer ball (a metal ball) into the goal, avoiding defenders and the goalie on the play field. Hitting these obstructions results in a loss of points, while scoring goals awards them.

Below are images of the entire pinball game (left), as well as the underside of the play field (right). For a picture highlighting the relevant components of the design, see the [appendix](https://github.com/Zarci/ECE484_Group_Final_Project/wiki/Final-Report#appendix).

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/810a6765-e1dd-4360-a01b-92ed8cbd95cb" height=35% width=35%>
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/a4c4c02a-a182-45f3-bc2d-9cc220de8f5c" height=35% width=35%>
</p>

---

### Play Field Overhaul

-- BLAKE --
Maybe include original sketches / mock-ups, as well as an image of the field after you laser cut it if you have it

---

### On-Field Systems

The on-field systems include the movement of the defense (goalie and defenders), hit detection, and the overarching game system.

#### Game System

The design of the overarching game system consisted of communicating data between two Arduino Unos (which handle stepper motor logic) and an Arduino Mega (which handles game logic, hit detection, audio, and display).

The Arduino Mega plays specific sounds depending on which objects on the field are hit and plays songs otherwise. Additionally, if a goal is scored, the user earns 100 points and a goal. If the goalie is hit, the user loses 15 points. If the defenders are hit, the user loses 10 points. These changes are recorded on an I2C liquid crystal display (LCD), as shown in the image below.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/8e98eeb9-2e07-46d8-82e5-a5d922c99edc">
</p>

When the first goal is scored, the Arduino Mega sends a signal to the first Arduino Uno, handling the goalie's stepper motor. This signal tells the Arduino Uno to begin running the stepper motor and to raise the servo that the goalie is attached to when safe to do so. When the third goal is scored, the same process is applied to the second Arduino Uno, handling the defender's stepper motor and servo.

#### Movement of Defense

The movement of each set of defenders is controlled by a stepper motor, which runs a conveyor belt. The conveyor belt moves a servo with a wooden figure attached across the play field. The movement of the defense was achieved with the **AccelStepper** library, allowing for non-linear movement of the stepper motor, crucial for avoiding stalling. When initially prompted to move, the stepper motor slowly homes toward a safety switch, mounted on the rear of the play field. When this switch is activated, an interrupt triggers to set this as the new zero position. Next, the stepper runs a fixed number of steps to the end of its rail. Then, it returns to its previously-set zero position. Finally, the motor will slowly home in the same direction until the switch is activated again, allowing the process to repeat. By setting a new zero position every time the motor completes a cycle, any inaccuracies in the motor are avoided.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/blob/main/Media/Defense.gif">
</p>

#### Hit Detection

Hit detection was used on the play field to trigger events (audio, pop-ups, etc.). This system was implemented through the use of two perpendicular layers of copper tape. One layer was injected with 5 volts, while the other layer was attached to a digital input on the Arduino Mega through a 330 
Ω pull-down resistor. An interrupt was then attached to this pin, and a non-yielding debounce was applied to avoid triggering events multiple times per hit. When the metal ball came in contact with both layers of tape, the 5 volt signal flowed to the digital input for reading.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/bc27814a-adad-4761-a211-2fe9530344fa">
</p>

---

### Ball Return

When a ball falls behind the flippers, the player will press a button to return it back into the launcher. This is done using a 5 volt solenoid connected to a 5V pin and a digital pin for sending signals, a button to initiate the solenoid, and PVC piping the route the ball back to a slot above the ball launcher. Below is a pin layout of the solenoid (left) and a Fusion 360 CAD schematic of the piping system (right).

<p align="center">
<img src="https://core-electronics.com.au/media/wysiwyg/tutorials/aidan/Solenoid-Fritz-2.png" height=50% width=35%>
<img src="https://github.com/Copelama/Pinball-Project/blob/1a8d7e734f6154061553635fb4373f85e86b5ada/FinalProjectAssets/Screenshot%202024-05-13%20010738.png" height=35% width=35%>
</p>

---

### Audio

Throughout the game, several different sounds are played. When the user launches the ball into the goal, an announcer screams "GOAL!" When the ball strikes either the goalie or the defenders, the crowd makes a disappointed sound. Finally, when no game events are being fired, several different chants and songs from Celtics football games are played. This is achieved using a **DF Player Mini Audio Codec**, which reads MP3 files from a MicroSD card.

The DF Mini was attached to a 3 watt speaker via **SPK_1** and **SPK_2** and powered by 5 volts through **VCC**. It was then controlled serially through the **RX** and **TX** pins, which simply route to digital outputs on the Arduino Mega. Below is a pin layout (left) and an image (right) of this device.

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