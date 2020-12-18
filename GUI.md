# Graphical User Interface
## how the GUI work
the GUI is built on Jpanel and Jframe which are built in tools in java.  

* the GUI file in charge of starting the GUI and refresh rate - calling to myJframe
* myJframe is in charge on refresh and setting up the window of the game and calling myJpanel
* myJpanel is in charge of choosing the screen to display (main or graph) painting them and if needed start the game

## example of running game:
![](https://github.com/uriya222/OOP-Ex2/raw/master/gameAssets/GUI-start-Explained.png)
![](https://github.com/uriya222/OOP-Ex2/raw/master/gameAssets/GUI-Explained.png)

## debug tools
if you click on the screen it will show more debugging tools, such as:
* print where you clicked on the screen in screen space
* print where you clicked on the screen in graph space
* angles of the edges vector
* walking angle
* pokeball type
* pokeball value

## example of debug:
![](https://github.com/uriya222/OOP-Ex2/raw/master/gameAssets/debug-exmple.png)

## how to use
use `new GUI()` to let the GUI handle everything  
use `new GUI(MainManager main)` or `GUI(MainManager main, int refreshRateInMillis )` to pass working game to the GUI