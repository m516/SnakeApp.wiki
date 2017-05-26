# Your First Snake!

To start your first snake, you must need to download the most recent executable JAR file located in the [Releases](https://github.com/ThePowerRule/SnakeApp/releases) tab.  Check to see if it works by double-clicking it.  It should open a window with a dark-gray background.

While downloading, run Eclipse, Netbeans, or any other Java editor. The following instructions will show you how to start developing snakes in Eclipse, but most popular Java editors should work similarly.

## 1. Creating the Snake Project
Create a new project and name it appropriately.  For the sake of clarity, I named my new project SnakeGame as shown in the picture below: ![Creating your project](https://github.com/ThePowerRule/SnakeApp/blob/master/DocumentationPictures/02.PNG)

Drag the JAR file you downloaded over to the project: 

![JAR file in project](https://github.com/ThePowerRule/SnakeApp/blob/master/DocumentationPictures/08.PNG)

Create a library containing the JAR file.  Right-click the project and click Build Path => Add Library.  Create a new library and name it something relevant.  

![Creating the new library](https://github.com/ThePowerRule/SnakeApp/blob/master/DocumentationPictures/06.PNG)

Add the JAR file to it and exit the library editor.

![Adding the JAR file](https://github.com/ThePowerRule/SnakeApp/blob/master/DocumentationPictures/09.PNG)

Create a new class that will initialize the application.  I named mine Runner.java.  It only needs the following code to start the application:

    import snakeApp.AppManager;
    public class Runner {
    	public static void main(String[] args) {
    		AppManager.init();
    	}
    }

If everything works, the application should look similar to this:
![It works!](https://github.com/ThePowerRule/SnakeApp/blob/master/DocumentationPictures/13.PNG)

Create a new class that will eventually add the snakes to the application.  To manage snakes, it must implement the `snakeApp.SnakeConfigurationManager` interface.  I named mine AppConfig.
![Creating the snake configuration manager](https://github.com/ThePowerRule/SnakeApp/blob/master/DocumentationPictures/15.PNG)

