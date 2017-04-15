Welcome to the GAUSS wiki!

# Syntax
GAUSS uses a custom syntax for drawing which goes as follows: `$DRAW` to mark the beginning of a frame `$CLEAR` *(optional)* to clear the screen of existing text, followed by `${COLOR}` where *COLOR* is the colour you wish to use, then `${TYPE&LENGTH}` where *TYPE* is the pixel type, and *LENGTH* is the number of columns to draw in the chosen colour. Finally the frame should end with `$ENDDRAW` to signify that all characters drawn after this point are normal text and should be drawn in their default colour (usually white or black). All the information needed to draw your own frames can be found below including an index of variables and example code.

# Commands & Variables
GAUSS uses static bindings to determine how to act. A list of them can be found below.

`$DRAW`: placed before the script, used to signify the beginning of a script.

`$CLEAR`: placed at the beginning of the script, used to clear the shell of everything output before the script began.

`${COLOUR}`: used to set the colour of all pixels output after it, or until a new colour is set. Options are: *RED*, *GREEN*, *BLUE*, *PURPLE*, *YELLOW*, *CYAN*, *LGREY*, and *DGREY*.

`${TYPE&LENGTH)`: used to draw pixels of the specified type for the specified number of columns. Options for `TYPE` are: *P* (solid pixel), *LM* (light dot-mesh), and *DM* (dark dot-mesh). Options for `LENGTH` are: *1-83* (contiguous pixels, will wrap if exceeds line length.).

`${BREAK}`: used to signify all following pixels should be drawn on the next line down.

` `: inserts a blank "white-space" into the graphic.

# Drawing and saving a static graphic
Let's start with a basic example for drawing a single monochrome line. It should be said that GAUSS is meant to be used to draw in real time, so do not press enter after each command, rather they should be chained together to form a single line. First we'll need to signify the beginning of the script, so type the following:

`$DRAW `

include the space after. Now we should clear the screen of text to better see and align our image:

`$DRAW $CLEAR`

Now we need to choose a colour, how about blue?

`$DRAW $CLEAR${BLUE}`

We also need to specify the pixel type, and number of pixels to draw. Solid should do, and we'll make it 15 pixels long:

`$DRAW $CLEAR${BLUE}${P15}`

Now we need to signify the end of the script so that the rest of the terminal isn't drawn in blue afterward:

`$DRAW $CLEAR${BLUE}${P15} $ENDDRAW`

Go ahead and press enter, and you should now have something like this in your terminal:

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/line.png]]

While a good start this only allows you to do something very limited, so lets try a more complex script. This will display two lines, one that is green, and another below it that is half solid red, and half dark-mesh red:

`$DRAW $CLEAR${GREEN}${P15}${BREAK}${RED}${P7}${DM8} $ENDDRAW`

The result should look like this: 

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/twoline.png]]

Of course colour changes do not have to be saved for a new line, you can define a new colour at any point in the script:

`$DRAW $CLEAR${YELLOW}${P10}${BLUE}${P2}${PURPLE}${P3} $ENDDRAW`

This will draw 10 yellow pixels, followed by two blue ones, and three purple ones:

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/colour.png]]

Breaks are usually used for new lines, but pixels will overflow if the draw length exceeds the length of the line, so be careful!

`$DRAW $CLEAR${PURPLE}${P83} $ENDDRAW`

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/overflow.png]]

You might want to save a more complex script so that the image can be used later, so lets try saving a script that combines all of these previous scripts into one and writing it to a file by appending the echo command for output:

`$DRAW $CLEAR${BLUE}${P15}${GREEN}${P15}${BREAK}${RED}${P7}${DM8}${BREAK}${YELLOW}${P10}${BLUE}${P2}${PURPLE}${P3}${BREAK}${P83} $ENDDRAW > script.txt`

This will output in a form that cannot be read as normal text, but you can use *cat* to read the file directly and it will display the image.

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/cat.png]]

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/cat1.png]]

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/file.png]]

# Animation
While it is primarily used to draw static images in real time, the code can be *echo*'ed to a file in its raw format so that the image can be displayed on a machine without the GAUSS bindings. GAUSS can be combined with *cat* *sed* and *sleep* to easily create animations compatible with any Unix or Linux machine. There are two main methods to do this, the first is to script and save each frame individually, followed by using a shell script to *cat* each image in the right order. The second would be to script and save the entire animation as one image, and use sed to display the range of each frame. In either event the use of *sleep* in between each frame is highly recommended because the delay between the drawing of each frame is small enough that the animation would appear to pass in an instant on most if not all machines, and also adds more versatility as to how fast the animation is. If you want to see real-world examples of how to animate using GAUSS please see the demo animation under the /GAUSS/demo/ directory of this repository. You can also find the script used to make each frame of the animation in /GAUSS/frame\ scripts/demoX.txt.

demoB1.txt:

`$DRAW $CLEAR${BLUE}${P76}${BREAK}${P10}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM3}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P4}${RED}${DM3}${BLUE}${P43}${BREAK}${P10}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P4}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P42}${BREAK}${P10}${RED}${DM4}${BLUE}${P2}${RED}${DM3}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P42}${BREAK}${P10}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P4}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P42}${BREAK}${P10}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM3}${BLUE}${P2}${RED}${DM3}${BLUE}${P1}${RED}${DM3}${BLUE}${P2}${RED}${DM3}${BLUE}${P43}${BREAK}${P76}${BREAK}${P29}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM3}${BLUE}${P3}${RED}${DM3}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM4}${BLUE}${P15}${BREAK}${P29}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P1}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P14}${BREAK}${P29}${RED}${DM1}${BLUE}${P1}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P1}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P14}${BREAK}${P29}${RED}${DM2}${BLUE}${P5}${RED}${DM2}${BLUE}${P2}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P2}${RED}${DM3}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P3}${RED}${DM1}${BLUE}${P14}${BREAK}${P29}${RED}${DM1}${BLUE}${P7}${RED}${DM1}${BLUE}${P3}${RED}${DM3}${BLUE}${P3}${RED}${DM1}${BLUE}${P2}${RED}${DM1}${BLUE}${P2}${RED}${DM3}${BLUE}${P1}${RED}${DM4}${BLUE}${P15}${BREAK}${P76} $ENDDRAW`

demoB1 raw:

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/data.png]]

demoB1 frame:

[[https://github.com/tiaghun/GAUSS/blob/master/example%20images/hello.png]]