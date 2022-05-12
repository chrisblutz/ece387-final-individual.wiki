This report for ECE 387 (Embedded Systems) is for the final project, which was to design a children's toy and prototype it.  For my toy, I chose to implement a version of the [Bop It](https://hasbrogaming.hasbro.com/en-us/product/bop-it-electronic-game:308B6AC0-BBE7-4211-AFFD-EF0E953E5080) toy by Hasbro.

## Design Details

The Bop It toy that I built consists of two breadboards sandwiched together with components on both sides, to simulate the handheld original toy.

<PICTURE - HELD TOY>

There are 6 main components of the design, with each performing its own function.
1. Arduino Mega
2. "Bop It!" button
3. "Pull It!" button
4. "Twist It!" potentiometer
5. 16x2 LCD screen
6. MPU6050 gyroscope unit

Each of these are detailed in their own section below.  To better understand how all of the components are laid out on the boards, the following images show how the various components connect to the Arduino and each other

<PICTURE - FRONT CIRCUIT DIAGRAM>

<PICTURE - BACK CIRCUIT DIAGRAM>

### Arduino Mega

The Arduino Mega serves as the brain for the toy, and it handles all of the logic for the game, including generating random actions, checking if the correct action has been performed, and tracking the score for the game so far.

### "Bop It!" Button

The "Bop It!" button (the red one on the left side of the board) is the button that needs to be pressed when the "Bop It!" action appears on the LCD screen.  It activates when pressed, and must be released before it will trigger again.  It is also debounced to prevent a single button press triggering multiple press actions.  This press/release action is required to avoid a single button press triggering multiple actions (which could result in the game failing since the following actions will mark the "Bop It!" button as an incorrect input).

It is connected to digital pin 41 on the Arduino Mega.

<PICTURE - BOP IT BUTTON>

### "Pull It!" Button

The "Pull It!" action is intended to be a pulling action, which would be similar to the "Bop It!" button but require that a button be triggered by pulling a component, rather than pushing it.  However, I wasn't able to find any mechanisms to make this happen, so I ended up replicating the functionality of the "Bop It!" button in this button.  On my toy, the "Pull It!" button is the blue button on the right side of the board.  Like the "Bop It!" button, it is debounced and requires the player to release the button before it will register another press to avoid triggering multiple actions at once.

It is connected to digital pin 43 on the Arduino Mega.

<PICTURE - PULL IT BUTTON>

### "Twist It!" Potentiometer


### 16x2 LCD Screen


### MPU6050 Gyroscope Unit


## Demonstration

The following video demonstrates the gameplay for the toy:

<VIDEO>

## Libraries and References Used



## How Is It Different?

The Bop It toy that I built uses a few similar features to the original, but a feature of my toy that is not present on the original toy is a gyroscope, which can be used to determine the orientation of the device at any given point.  This adds complexity both to the design and to the game itself.  From a design standpoint (more information can be found in the *Design Details* section above), the gyroscope allows the toy to know its rotational position at all times, and it allows it to determine when it has been rotated a certain amount (180 degrees for the "Turn It!" action).

From a gameplay perspective, the "Turn It!" action requires the player to re-learn the position of the buttons.  In the standard game, players can learn the positions of the different action buttons, levers, slides, etc.  With the rotational action, the buttons end up in multiple different orientations, which can throw off this muscle memory, requiring more focus by the player to identify where the action buttons are at any point in time.