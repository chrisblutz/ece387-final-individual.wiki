### Main Goal

The main goal of my individual project is to design and build a [*Bop It*](https://en.wikipedia.org/wiki/Bop_It)-style handheld game that has additional features to add complexity.

The main features I intend to implement, along with the associated *Bop It* command (if applicable), are:
- Button ("Bop It") - simple button that activates when pressed
- Button ("Pull It") - another button that requires something to be pulled to press it
- Potentiometer ("Twist It") - the potentiometer must be twisted fully to activate
- Gyroscope (no *Bop It* command) - the gyroscope will be used to detect the device in different orientations (for example, if the command "Flip Me Over" is given, the user must rotate the device 180 degrees)

Additionally, the device must generate random sequences to choose the next required activity, as well as means to communicate to the user which command should be performed.  Initially, this will take the form of an LCD display.

The device must also keep track of how many commands the user has completed correctly, and when user fails a command, it will use the LCD display to inform the user that the game has ended and show them the score.

### Additional Features

The following additional features could be added if I have time:
- The "Spin It" command (possibly as a rotary encoder to detect free rotation)
- The "Flick It" command (possibly as another potentiometer to detect rotation)
- The "Shake It" command (possibly as an accelerometer)