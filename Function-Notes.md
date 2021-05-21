# Custom functions
Each function will be more defined than the included comments in the gui.pde file. Note that functions defined in the pop-up window are not included in this section. Refer to the pop-up window wiki page for more information for those. 

## Function list
### 1. setup() and draw() brief overview
In setup, the window is sized to 720x540, with the default font set to Arial. Buttons are all initialized with their respective properties, as well as the single input textfield and two display textareas. the StringList animals and the StringList degrees are both lists used to keep track of animal collar ids and recorded angles of when the animals are located. While the values are not necessarily practical, these functions can be easily adapted to record different data. 

### 2. Export(), window(), Logs(), Angles(), Reset()
Here's an example of Export(). More documentation is included in the other sections of the wiki, but essentially export is doing simple file I/O to create a text file of the degree angles recorded. The purpose of export is to demo the ease of exporting data, whatever it may be. 
```
void Export()
  /*
  * Exports values stored in StringList degrees into a text file separated by 
  * lines. 
  */
  {
  if (degrees.size() > 0) //Making sure list not 0
    {
    for (int i = 0; i < degrees.size(); i++) //All items in list
      {
      output.println(degrees.get(i)); //Write to each line in file
      }
    output.flush();
    output.close();
    exit(); //this is optional; exit() closes the GUI
    }
  }
```
Window() is slightly more complicated. The issues with Window() are documented in the issues section of the wiki, but Window() code is written to where the window only opens if the count variable is in a certain range. Without this, when the GUI is launched from Processing, the Window() function runs automatically, which causes both the main GUI window and the secondary window to launch on startup. The count variable fixes this issue.
```
void Window()
 /*
  * Opens a pop-up window. Pop up window properties are controlled in the class
  * located at the bottom of the sketch. See GitHub issues page for issues with
  * resizing the popup window.
  */
  {
  count += 1; //See GitHub issues page
  if (count == 2)
    {
    if(win == null) win = new PWindow();
    count = 1;
    }
  }
```
The rest of the functions are fairly straightforward and well documented in the sketch file. They essentially clear any StringLists storing data and reset textfields, areafields, and drawArrow to their default values. 

### 3. INPUT(String raw_angle)
```
/*
 * Takes input from user and updates animal and degree list with radian angles.
 * 
 * Args:
 *     String raw_angle: raw angle in radians
 */
    {
      //deg_angle used for arrow
      float rad_angle = Float.valueOf(raw_angle);
      deg_angle = int((180/3.14) * rad_angle);

      //updating animal and degree lists
      updateAnimals(deg_angle);
      updateDegrees(deg_angle);
    }
```
Input registers whenever the user types in a number into the textfield and hits the "Enter" key. This string value is converted into a float, whose converted value is then stored in the degrees list as well as the animals list. This assumes the user is entering in either integers or floats. If anything else is entered, Processing 3 does run into issues in the console, but the performance of the GUI is unaffected. This issue is documented in the issue section of the GitHub.

### 4-5. updateDegrees(Integer degree) and updateAnimals(Integer degree)
```
void updateAnimals(Integer degree)
/*
 * Updates animals list with hypothetical animal id. Not implemented yet.
 *
 * Args:
 *     Integer degree: degree value of angle
 */ 
    {
      animals.append("Animal ID found at " + String.valueOf(degree));
      update_text = String.join(", ", animals);
    }

void updateDegrees(Integer degree)
/*
 * Updates degree list with degree value.
 *
 * Args:
 *     Integer degree: degree value of radian.
 */
    {
     degrees.append(String.valueOf(degree));
     update_degtext = String.join(", ", degrees);
    }
```
These functions append the StringList degrees and animals with the values entered by the user. The textarea is also updated by joining each term in the StringList by using the .join() method with a space. 

### 6. drawArrow(int cx, int cy, int len, int angle)
```
public void drawArrow(int cx, int cy, int len, float angle)
/*
 * Updates arrow that points in the direction of the animal.
 *
 * Args:
 *     int cx: initial x position.
 *     int cy: initial y position.
 *     int len: length of arrow.
 *     float angle: angle to rotate arrow.
 */
  {
    pushMatrix();
    translate(cx, cy);
    rotate(radians(angle));
    line(0,0,len, 0);
    line(len, 0, len - 8, -8);
    line(len, 0, len - 8, 8);
    popMatrix();
  }
```
The drawArrow function takes in a starting x and y for the arrow, a length, and an angle to rotate the arrow by. The specific usage of popMatrix() and pushMatrix is complicated, so the explanation is better left to the Processing 3 documentation. ([(Source post here)](https://forum.processing.org/one/topic/drawing-an-arrow.html))

### 7. runningTimer()
```
public void runningTimer()
/*
 * Timer that runs in the top right corner. Runs off OS system clock.
 */
  {
    int s = second(); 
    int m = minute(); 
    int h = hour(); 
    fill(255);
    text("System time: " + h + ":" + m + ":" + s, 550,25);
  }
```
runningTimer() is a simple clock that takes in the internal clock of the system and displays the time. It does not display zeros correctly at the moment, but does correctly display the time. 
