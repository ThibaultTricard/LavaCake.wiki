# Creating a Window

LavaCake proposes its own window manager for Windows OS. 
To be able to use it you need to include Window.h

and then create a new instance of the Window class using the following command : 

`LavaCake::Framework::Window window(title, Xposition, Yposition, width, height);`

* title : the name of your app.
* Xposition : the position in X of the upper left corner of the app.
* Yposition : the position in Y of the upper left corner of the app.
* width : the width of your app.
* height : the height of your app

Then you can call window.show() to print the windows on the screen.

To know if your window has been closed by the user you can refer to the window.m_loop parameter.
m_loop is true when the window is alive, and set to false when the windows is killed.

A typical code to do a render using the LavaCake window manager should look like this : 


```
#include "LavaCake/Window.h"

int main() {

	LavaCake::Framework::Window window("Creating a Window", 0, 0, 500, 500);
	window.Show();

        //initialization

	while (window.m_loop) {
	
	//render loop

	}
}
```
