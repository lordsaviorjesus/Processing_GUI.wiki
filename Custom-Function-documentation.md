# Custom functions
Each function will be more defined than the included comments in the gui.pde file. Note that functions defined in the pop-up window are not included in this section. Refer to the pop-up window wiki page for more information for those. 

## Function list
### 1. setup() and draw() brief overview
In setup, the window is sized to 720x540, with the default font set to Arial. Buttons are all initialized with their respective properties, as well as the single input textfield and two display textareas. the StringList animals and the StringList degrees are both lists used to keep track of animal collar ids and recorded angles of when the animals are located. While the values are not necessarily practical, these functions can be easily adapted to record different data. 

### 2. Export(), window(), Logs(), Angles(), Reset()
Each of these functions is responsible for running code when the button is pressed. Reset, Angles, and Logs all simply erase the corresponding data associated with their button name. 

### 3. INPUT(String raw_angle)
Input registers whenever the user types in a number into the textfield and hits the "Enter" key. This string value is converted into a float, whose converted value is then stored in the degrees list as well as the animals list. This assumes the user is entering in either integers or floats. If anything else is entered, Processing 3 does run into issues in the console, but the performance of the GUI is unaffected. 

### 5. updateDegrees(Integer degree) and updateAnimals(Integer degree)
These functions append the StringList degrees and animals with the values entered by the user. The textarea is also updated by joining each term in the StringList by using the .join() method with a space. 

### 6. drawArrow(int cx, int cy, int len, int angle)
The drawArrow function takes in a starting x and y for the arrow, a length, and an angle to rotate the arrow by. The specific usage of popMatrix() and pushMatrix is complicated, so the explanation is better left to the Processing 3 documentation. ([(Source post here)](https://forum.processing.org/one/topic/drawing-an-arrow.html))

### 7. runningTimer()
runningTimer() is a simple clock that takes in the internal clock of the system and displays the time. It does not display zeros correctly at the moment, but does correctly display the time. 
