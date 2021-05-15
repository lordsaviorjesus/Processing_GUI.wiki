# Pop-Up Window
The pop-up window created in the GUI is the most unintuitive part of the GUI, so some extra time will be dedicated to outlining some main notes. 

## Code from gui.pde
Some code from the source file will be referenced to make explaining easier. 
```
class PWindow extends PApplet 
{
  PWindow()
  {
    super();
    PApplet.runSketch(new String[] {this.getClass().getSimpleName()}, this);
  }
```
The technical explanation is best explained [here](https://forum.processing.org/two/discussion/24842/how-to-create-another-window-in-one-sketch) and [here](https://forum.processing.org/two/discussion/comment/72574/#Comment_72574). This code essentially sets up the window.

Past this point, the new window is treated exactly the same as the original window. Defining variables, setup(), draw(), and other functions all follow the same creation process.

One thing to note is the exit() function listed at the end:
```
void exit()
    {
    dispose();
    win = null();
    }
```
This makes it so that when the secondary window is closed, the entire GUI does not shut down as well. 