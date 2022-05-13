This report for ECE 387 (Embedded Systems) is for the final project, which was to design a children's toy and prototype it.  For my toy, I chose to implement a version of the [Bop It](https://hasbrogaming.hasbro.com/en-us/product/bop-it-electronic-game:308B6AC0-BBE7-4211-AFFD-EF0E953E5080) toy by Hasbro.

## How the Game Works

Bop It is a relatively simple game to play.  The player must perform one of four actions when prompted by the game, and if they wait too long or perform the wrong action, the game ends.  At the end of the game, the number of actions the player successfully performed becomes their score.

The four different actions that can be produced by the game are:
- "Bop It" - for this action, the player must press the red button on the left of the game
- "Pull It" - for this action, the player must press the blue button on the right of the game (this is intended to be a pulling action, but I wasn't able to find a mechanism that allowed for that)
- "Twist It" - for this action, the player must twist the potentiometer to the left or right (opposite of its current direction)
- "Turn It" - for this action, the player must flip the device over 180 degrees in their hands (so the "Pull It" button will be in the left hand, instead of the right hand)

See the **Demonstration** section for a video showing the game in action.

## Design Details

The Bop It toy that I built consists of two breadboards sandwiched together with components on both sides, to simulate the handheld original toy.

![Device being held](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/device_held.jpg)

There are 6 main components of the design, with each performing its own function.
1. Arduino Mega
2. "Bop It!" button
3. "Pull It!" button
4. "Twist It!" potentiometer
5. 16x2 LCD screen
6. MPU6050 gyroscope unit

Each of these are detailed in their own section below.  To better understand how all of the components are laid out on the boards, the following images show how the various components connect to the Arduino and each other.

![Front of device](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/device_front.jpg)

The following two images have the LCD removed for visibility, and have the data connections to the Arduino marked so they are easier to follow on both sides of the device.  Connections marked in blue are the buttons, those in green are the LCD data lines, those in yellow are the gyroscope data lines, and those in purple are the potentiometer data lines.

![Front of device - no LCD](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/device_front_no_lcd.jpg)

![Back of device](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/device_reverse.jpg)

The following sections detail the specific components, their functionality, and their connectivity back to the Arduino Mega.

### Arduino Mega

The Arduino Mega serves as the brain for the toy, and it handles all of the logic for the game, including generating random actions, checking if the correct action has been performed, and tracking the score for the game so far.

![Arduino Mega](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/arduino_mega.jpg)

#### Random Number Generation

To ensure the order of actions requested by the game is not identical each time the game is played, a different random seed is needed each time the game starts.  To generate this random seed, I used the Arduino-recommended method [here](https://www.arduino.cc/reference/en/language/functions/random-numbers/randomseed/), which involves performing an analog read on an unconnected pin.  Since an analog read will produce a value from 0 to 1023, I read from two different pins in the game and multiply their values together (to produce many more potential seed values).

### "Bop It!" Button

The "Bop It!" button (the red one on the left side of the board) is the button that needs to be pressed when the "Bop It!" action appears on the LCD screen.  It activates when pressed, and must be released before it will trigger again.  It is also debounced to prevent a single button press triggering multiple press actions.  This press/release action is required to avoid a single button press triggering multiple actions (which could result in the game failing since the following actions will mark the "Bop It!" button as an incorrect input).

It is connected to digital pin 41 on the Arduino Mega.

![Bop It button](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/bop_it_button.jpg)

### "Pull It!" Button

The "Pull It!" action is intended to be a pulling action, which would be similar to the "Bop It!" button but require that a button be triggered by pulling a component, rather than pushing it.  However, I wasn't able to find any mechanisms to make this happen, so I ended up replicating the functionality of the "Bop It!" button in this button.  On my toy, the "Pull It!" button is the blue button on the right side of the board.  Like the "Bop It!" button, it is debounced and requires the player to release the button before it will register another press to avoid triggering multiple actions at once.

It is connected to digital pin 43 on the Arduino Mega.

![Pull It button](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/pull_it_button.jpg)

### "Twist It!" Potentiometer

The potentiometer on the right of the device serves as the action point for the "Twist It!" action.  The values from the potentiometer are broken down into two "zones" for the game logic, which are represented by analog values less than or equal to 512 and those greater than 512.  For the "Twist It!" action, the potentiometer must be twisted into the zone it is *not* currently in (so if it's twisted left, it must be twisted right more than halfway, and vice versa).

It is connected to analog pin A8 on the Arduino Mega.

![Twist It potentiometer](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/potentiometer.jpg)

### 16x2 LCD Screen

The LCD screen is used as the primary user interface for the game.  During the game, the LCD displays the actions that the user must perform, and after the game ends, it displays the user's score.

One complication for the LCD is that it is upside down to the user when the device has been turned (per the "Turn It!" action), so I had to use the LCD library's ability to store custom characters to create upside-down versions of existing characters.  Since the library can only store 8 custom characters, I had to limit the number of total characters in the action words to make sure I could flip all of the necessary characters.  Some characters, like S or O, are the same upside-down as right-side up, so they didn't need to be flipped, increasing the total character count.

The LCD is connected to pins 22-34 on the Arduino Mega.

![LCD screen](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/lcd.jpg)

### MPU6050 Gyroscope Unit

The gyroscope (I used the [MPU6050](https://www.amazon.com/dp/B0151GI5VI)) is used to detect 180-degree rotations of the device within the game.  On the hardware level, the gyroscope detects acceleration and rotation (I only use rotation), and reports it to the Arduino.  Using the MPU6050 library (see the **Libraries and References Used** section for details), I converted the input packets to quaternion rotations (4-dimensional vectors that represent 3-dimensional rotations in space, see [here](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation) for more details) and then to yaw/pitch/roll angles (like an aircraft would use).  Since I wanted rotation around the Z axis (the axis extending directly up from the device) to perform the turns, I used the yaw value to determine how far the device had been spun.

The gyroscope communicates with the board on I2C, so it is connected to the SCL and SDA lines on the Arduino Mega.

![Gyroscope](https://github.com/chrisblutz/ece387-final-individual/blob/master/Images/gyroscope.jpg)

## Design Process

To design the device, I integrated one of the components at a time, determining the best way to achieve the functionality for that piece (e.g., a button or potentiometer) before integrating it into the logic for the game.  For the gyroscope, since I'd never worked with a gyroscope before, I wrote a few testing programs to get a feel for how the gyroscope operates and how I could use the various data points it sends to determine when specific rotations have been performed.

Additionally, the device was initially built using long jumper wires, which made it easy to swap things in and out, but made it very hard to actually play the game (as the wires would get in the way).  So after I had finalized the logic and layout of the game, I replaced all of the jumper wires with wires that laid flat on the breadboards, making the whole device much more manageable in the hand.

## Demonstration

Please see [this video](https://youtu.be/6KFlCF8bOq8) for a demonstration of the gameplay for the toy.  The video shows a full game from start to finish, with the game ending when I pressed an incorrect button.

## Libraries and References Used

For the buttons, potentiometer, and LCD, I used a combination of ECE 387 labs from earlier this semester (mostly for circuit design) and the [LCD library](https://www.arduino.cc/reference/en/libraries/liquidcrystal/) built in to Arduino to control the LCD screen.

For the gyroscope, I used [this library](https://www.arduino.cc/reference/en/libraries/mpu6050/) by ElectronicCats.  It provides an interface to the raw data from the gyroscope and to the DMP (digital motion processor) on board the chip.  I used the examples provided by the library author [here](https://github.com/ElectronicCats/mpu6050/blob/master/examples/MPU6050_DMP6/MPU6050_DMP6.ino) as a starting point for my gyroscope code.

## How Is It Different?

The Bop It toy that I built uses a few similar features to the original, but a feature of my toy that is not present on the original toy is a gyroscope, which can be used to determine the orientation of the device at any given point.  This adds complexity both to the design and to the game itself.  From a design standpoint (more information can be found in the *Design Details* section above), the gyroscope allows the toy to know its rotational position at all times, and it allows it to determine when it has been rotated a certain amount (180 degrees for the "Turn It!" action).

From a gameplay perspective, the "Turn It!" action requires the player to re-learn the position of the buttons.  In the standard game, players can learn the positions of the different action buttons, levers, slides, etc.  With the rotational action, the buttons end up in multiple different orientations, which can throw off this muscle memory, requiring more focus by the player to identify where the action buttons are at any point in time.