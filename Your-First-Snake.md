# Your First Snake!

## Creating the Snake Project From Template (Eclipse)
Go to the most recent [release](https://github.com/m516/SnakeApp/releases) of SnakeGame.  It contains a pre-built Eclipse project that contains the SnakeApp library, all necessary classes, and a test snake,  Unzip it and open Eclipse.  Open the project by navigating to file -> Open Existing Project, and Snake away!


## Creating the Snake Project From Scratch

To start your first snake without the template project, you must download the most recent executable JAR file located in the [Releases](https://github.com/m516/SnakeApp/releases) tab.  Check to see if it works by double-clicking it.  It should open a window with a dark-gray background.

While downloading, run Eclipse, Netbeans, or any other Java editor. The following instructions will show you how to start developing snakes in Eclipse, but most popular Java editors should work similarly.
Create a new project and name it appropriately.  For the sake of clarity, I named my new project SnakeGame as shown in the picture below: ![Creating your project](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/02.PNG)

Drag the JAR file you downloaded over to the project: 

![JAR file in the project](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/08.PNG)

Create a library containing the JAR file.  Right-click the project and click Build Path => Add Library.  Create a new library and name it something relevant.  

![Creating the new library](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/06.PNG)

Add the JAR file to it and exit the library editor.

![Adding the JAR file](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/09.PNG)

Create a new class that will initialize the application.  I named mine Runner.java.  It only needs the following code to start the application:

```java
    import snakeApp.AppManager;
    public class Runner {
    	public static void main(String[] args) {
    		AppManager.init();
    	}
    }
```

If everything works, the application should look similar to this:
![It works!](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/13.PNG)

Create a new class that will eventually add the snakes to the application.  To manage snakes, it must implement the `snakeApp.SnakeConfigurationManager` interface.  I named my class AppConfig.
![Creating the snake configuration manager](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/15.PNG)

Within the `Runner` class, add this new line of code after initializing the AppManager: `AppManager.setSnakeConfigurationManager(new AppConfig());`
That will add a new `AppConfig` instance to the application manager.

## Programming Your First Snake
Create a new snake class in the same way you created the other classes.  I named my Snake class TestSnake.  Snakes must extend the `Snake` abstract class, which contains dozens of methods that help users to avoid obstacles and find fruit.

Here is the source code for TestSnake:

```java
    import snakeApp.*;
    public class TestSnake extends Snake {
    	int direction = 0;
    	int timer = 0;
    	LocI target=new LocI(1,1);
    
    	@Override
    	public int move() {
    		timer--;
    		if(timer <= 0){
    			target = findFruit();
    			timer = target.distanceEstimate(getHead());
    		}
    		//Are conditions favorable?
    		boolean isRight 	= target.getX()>getHead().getX() && canGoRight();
    		boolean isLeft 		= target.getX()<getHead().getX() && canGoLeft();
    		boolean isUp 		= target.getY()<getHead().getY() && canGoUp();
    		boolean isDown 		= target.getY()>getHead().getY() && canGoDown();
    		if(isRight) return RIGHT;
    		if(isLeft) return LEFT;
    		if(isUp) return UP;
    		if(isDown) return DOWN;
    		//Okay, the conditions are not favorable, so make the best of it
    		for(int i = 0; i < 4; i ++){
    			if(isGood(getNextHeadPos(i))) {
    				return i;
    			}
    		}
    		return LEFT;
    	}
    	/**
    	 * Finds a fruit
    	 * @return the fruit closest to the snake
    	 */
    	private LocI findFruit(){
    		LocI h = getHead();
    		int s = Math.max(Arena.getXSize(), Arena.getYSize());
    		for(int i = 1; i < s; i ++){
    			for(int j = 0; j < i; j ++){
    				//Check horizontal
    				int y = h.getY()+i;
    				int x = h.getX()+j;
    				if(isFruit(x,y))return new LocI(x,y);
    				x = h.getX()-j;
    				if(isFruit(x,y))return new LocI(x,y);
    				y = h.getY()-i;
    				x = h.getX()+j;
    				if(isFruit(x,y))return new LocI(x,y);
    				x = h.getX()-j;
    				if(isFruit(x,y))return new LocI(x,y);
    				//Check vertical
    				y = h.getY()+j;
    				x = h.getX()+i;
    				if(isFruit(x,y))return new LocI(x,y);
    				x = h.getX()-i;
    				if(isFruit(x,y))return new LocI(x,y);
    				y = h.getY()-j;
    				x = h.getX()+i;
    				if(isFruit(x,y))return new LocI(x,y);
    				x = h.getX()-i;
    				if(isFruit(x,y))return new LocI(x,y);
    			}
    		}
    		return new LocI(1,1);
    	}
    	@Override
    	public String name() {
    		return "Super Snake";
    	}
    }  
```

Its name appears as "Super Snake," it finds the nearest fruit with the `findFruit()` method, and escapes corners where possible.  Here is a screenshot of my Eclipse window at this point: ![Finished Snake Code](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/18.PNG)

To add a snake to the application, switch back to AppConfig.java.  In the `addSnakes()` method, write this line of code:

```java
    AppManager.addSnake(new TestSnake());
```

Call `AppManager.addSnake(Snake s);` again to add more snakes.

If everything works correctly, your application may look something like this:

![Finished!](https://raw.githubusercontent.com/m516/SnakeApp/master/DocumentationPictures/20.PNG)


