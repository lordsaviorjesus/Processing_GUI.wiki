# Welcome and ControlP5 Crash Course
This is the start of the documentation for Processing 3, ControlP5, and the custom functions used in the GUI. This first post will cover all of the basics of how ControlP5 works, as it does the majority of the heavy lifting for the GUI in Processing 3. The documentation is available for ControlP5, but some of it is poorly documented and sparsely explained. The ultimate purpose of this section is to give a crash course on ControlP5.

## Initializing ControlP5 Variables
Buttons, textareas, textfields, and other variables in ControlP5's library have to be defined differently than standard Processing 3 variables. This is an example of how to create a button, but the process is virtually the same for any other tool defined in ControlP5. The first step is to define it like a typical variable:

```
 ControlP5 my_button; 
```

In setup(), most variables must also be defined as an instance of itself, like so:

```
void setup()
    {
    my_button = new ControlP5(this);
    }
```

Think of this variable as an object; in order to modify it, we apply methods to change its behavior. Official documentation of the different methods available to ControlP5 objects can be found [here](http://www.sojamo.de/libraries/controlP5/). Some basic ones are demonstrated here:
```
 void setup()
     {
     my_button = new ControlP5(this);
 
     my_button.addButton("Test")
     .setPosition(100,100) //Method that changes the position
     .setSize(100,100)     //Method that changes the size
     ;
     }
```
Note that you can repeat the method on one line. The method per line style is optional. To add a button handler that runs code when the button is pressed, a function with the name defined in .addButton must be added outside the setup loop. Here is an example of adding a handler to the test button we wrote:
```
 void Test()
     {
     println("The test button was pressed");
     }
```
The way ControlP5 works makes it so this function runs any code in that function whenever the button we labeled as "Test" is pressed. This example was done for a button, but the same process applies to almost all of the objects in ControlP5. It's also important to note that more buttons can be added by repeating the addButton method with our original button. Essentially, my_button.addButton("New_button") will create a new button called, "New_button".

Now that the basics of ControlP5 have been covered, further documentation will include all specific functions created and made, how to use them, and what modifications can be made to each.



