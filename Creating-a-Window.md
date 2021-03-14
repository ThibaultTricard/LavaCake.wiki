# Creating a Window

LavaCake use glfw3 as a window manager.
glfw is wrapped in the Window class : 

to create a window use the following command :

`LavaCake::Framework::Window window(title, width, height);`

* title : the name of your app.
* width : the width of your app.
* height : the height of your app.

The windows should open itself after that

To know if your window is still alive call the function window.running().
this function return true when the window is alive, and false when the windows must be killed.

To refresh the Window call window.updateInput()

A typical code to do a render using the LavaCake window manager should look like this : 


```
#include "LavaCake/Window.h"

int main() {

	LavaCake::Framework::Window window("Creating a Window", 500, 500);

        //initialization of the renderering


	while (window.running()) {
	window.updateInput();

	//render loop

	}
}
```
