# Hello welcome to the OneBirection Github Wiki.
Here Phillip will try to run you down his process for when he does a bunch of stuff.


# Building a level 
Let start with this. So to build a level, first we want to think about what makes this level different from the base game. 
How about we have a level that has two different balls? That sounds like a great idea! 
Each level can be considered it's own "state" so lets create a new 'State' to implement our level, we'll call it Level1State.java 

## Level1State.java
Since this is a 'State' the level should extend State.java.
The State class is an abstract class that specifies everything a level should have. 
Look at State.java and familiarize yourself with it's methods and members, we'll go into more detail what each 
thing does in a second.
In the meanwhile, copy this code down.
```java
package com.example.breakout.States;

import android.graphics.Canvas;
import android.graphics.Paint;
import android.view.MotionEvent;

import com.example.breakout.BOGameController;

public class Level1State extends State{

    public Level1State(BOGameController gc) {
        super(gc);
    }

    public void draw(Canvas mCanvas, Paint mPaint)
    {
        // does nothing for now
    }

    public void run() {
        // does nothing for now
    }

    public void update() {
        // does nothing for now
    }

    public boolean onTouchEvent(MotionEvent motionEvent) {
        // does nothing for now
    }

}
```
Lets talk about a few things here first the constructor 
```java
public Level1State(BOGameController gc) {
        super(gc);
    }
```
This constructor only calls State's constructor (thats what super does) and takes in a reference to our BOGameController.
The reason we do this is because the game controller has members that each state should share such as a the screen width / height, the media player, and the context object that controls which state the game currently is on. If you haven't look at the BOGameController class and look at what members it has. 
The next function is 
```java
public void draw(Canvas mCanvas, Paint mPaint)
    {
        // does nothing for now
    }

    public void run() {
        // does nothing for now
    }

```
These two functions are unique because they are _threaded_ functions. This means they are called every frame. the draw() function's purpose is to draw everything associated with this level onto the canvas, meanwhile the run() function should handle any update logic that the level might need (for example, you might want balls to spawn every 30 seconds or so. This should be done in the run() function). Finally we have 
```java
public boolean onTouchEvent(MotionEvent motionEvent) {
        // does nothing for now
    }

```
This function handles what should happen when the user touches the screen while the level is being played. Usually all this will do is move our paddle, but the world is your oyster! \
\
Cool, so now that we got that out of the way, lets start coding. \
Lets first start by defining some members unique to this State. We said earlier that we want two balls
to appear in this level, therefore lets add a member variable called ball2 and in it's constructor lets also construct ball2.

```java
public class Level1State extends State{

    BOBall ball2;

    public Level1State(BOGameController gc) {
        super(gc);
        ball2 = new BOBall(gc.mScreenX, gc.paddle);\
        ball2.sprite = BitmapFactory.decodeResource(gc.resources.getResources(), R.drawable.ball);
        ball2.reset();
    }
...
``` 
Note, the BOBall constructor expected the x-dimension of the screen as well as a reference to the paddle object we use to hit the ball! However, since these two things are members of our GameController gc (as they are shared among all states) we can easily just reference it like this! Also note we initialize the sprite and reset the ball position to give it an initial velocity. \ 
\
Next we need to draw the level. Unless we have special requirements for the level layout, usually it's sufficient to just call the GameRunningState's draw function, which already draws the default level for us. 
```java
package com.example.breakout.States;

import android.graphics.Canvas;
import android.graphics.Paint;
import android.view.MotionEvent;

import com.example.breakout.BOBall;
import com.example.breakout.BOGameController;

public class Level1State extends State{

    BOBall ball2;

    public Level1State(BOGameController gc) {
        super(gc);
        ball2 = new BOBall(gc.mScreenX, gc.paddle);
        ball2.reset();
    }

    public void draw(Canvas mCanvas, Paint mPaint)
    {
        new GameRunningState(gc).draw(mCanvas, mPaint);
        ball2.draw(); 
    }

```
What I do here is create a new GameRunningState object than call it's draw method with the two parameters. I don't know if its super efficient to do this, in fact it might be terrible. But for now it serves our purpose. Also note we drew in our second ball as well! \
\
Next lets take a look at run. Go ahead and copy the code from GameRunningState for now, as we know the two will behave somewhat similarly 

```java
 public void run() {

        update();
        gc.media.start();
        gc.media.setLooping(true);

        // Now the bat and ball are in
        // their new positions
        // we can see if there have
        // been any collisions
        detectCollisions();

    }
```
Note this code will give you errors atm. But I hope that it's pretty self explanatory what this code does. It first calls the update function, starts the music and loops through it. (although wait, why the fuk is this here?? If you're reading this. fix this. We don't need to loop through the music every frame) then it should constantly be checking for collisions. 
Now lets look at update(). For update() the code should update the positions of BOTH the balls and the paddles. Then it should call the block update function. Note that the block update function takes one ball as a parameter, but we have two, thus the function should be called for both balls. It also checks if the player had won the game. 
```java
public void update() {
        // does nothing for now
        gc.ball.update(gc.FPS);
        gc.paddle.update(gc.FPS);
        ball2.update(gc.FPS);

        for(int i = 0; i < gc.blocks.size(); i++)
        {
            gc.blocks.get(i).update(gc.ball); // if collided with ball
            gc.blocks.get(i).update(ball2);
        }
        gc.won = wonGame();
    }
```
Once again you'll get some errors because some functions havent been implemented yet. 
Finally, the onTouchEvent can be the exact same as the GameRunningState's onTouchEvent because the paddle behavior hasn't been changed by this level. 

```java
public boolean onTouchEvent(MotionEvent motionEvent) {
        return new GameRunningState(gc).onTouchEvent(motionEvent);
    }
```

Alright next because we're real lazy, go ahead and steal the checkWon(), wonGame(), and detectCollisions() function from GameRunningState. 
There is probably a better way to do this, because god is writing this wiki repetative. 

At the end of the day, your code should look like this : 

```java
package com.example.breakout.States;

import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.RectF;
import android.util.Log;
import android.view.MotionEvent;

import com.example.breakout.BOBall;
import com.example.breakout.BOGameController;

public class Level1State extends State{

    BOBall ball2;

    public Level1State(BOGameController gc) {
        super(gc);
        ball2 = new BOBall(gc.mScreenX, gc.paddle);
        ball2.reset();
    }

    public void draw(Canvas mCanvas, Paint mPaint)
    {
        new GameRunningState(gc).draw(mCanvas, mPaint);
    }

    public void run() {
        update();
        gc.media.start();
        gc.media.setLooping(true);

        // Now the bat and ball are in
        // their new positions
        // we can see if there have
        // been any collisions
        detectCollisions(gc.ball);
        detectCollisions(ball2);
    }

    public void update() {
        // does nothing for now
        gc.ball.update(gc.FPS);
        gc.paddle.update(gc.FPS);

        for(int i = 0; i < gc.blocks.size(); i++)
        {
            gc.blocks.get(i).update(gc.ball); // if collided with ball
        }
        gc.won = wonGame();
    }

    public boolean onTouchEvent(MotionEvent motionEvent) {
        return new GameRunningState(gc).onTouchEvent(motionEvent);
    }

    private boolean wonGame() {
        for(int i = 0; i < gc.blocks.size(); i++)
        {
            if(gc.blocks.get(i).getDeadStatus() == false)
                return false;
        }
        return true;
    }

    public void checkWon() {
        /*
        checks if all the blocks have been destroyed and plays the sound effects appropreately
         */
        // Check to see if the player won
        if(gc.won) {
            gc.context = new GameWonState(gc);
            gc.won = false;
        }
    }

    private void detectCollisions(BOBall ball) {
        // Has our ball hit the paddle?
        if(RectF.intersects(gc.paddle.collider, ball.getCollider())) {
            // realistic bounce
            ball.getCollider().bottom = gc.paddle.collider.top + (float).01; // shhhhh. We're making it so the ball isn't constantly colliding
            ball.blockBounce(gc.paddle.collider);
            ball.incrementSpeed(50);
        }

        //handle walls

        // bottom wall
        if(ball.getCollider().bottom >= gc.mScreenY) {

            if (gc.lives > 0) {
                gc.lives--;
                Log.d("Lives:", "" + gc.lives);

                gc.context = new GameWaitingState(gc);
                // user just lost a life and the game isn't over in this part of the statement
                // pause the game so player can get their bearings

                // Phillip Note: I moved the code here into the draw() method in order to
                // display game over text so that draw didn't just immediately overwrite it

            }
            if(gc.lives == 0){ // Fun scoping issue.
                gc.context = new GameOverState(gc);

            }
        }

        // Top wall
        if(ball.getCollider().top < 0) {
            ball.getCollider().top = 0;
            ball.reverseYVelocity();
        }

        // Left Wall
        if(ball.getCollider().left < 0) {
            ball.getCollider().left = 0;
            ball.reverseXVelocity();
        }

        // Right wall
        if(ball.getCollider().right > gc.mScreenX) {
            ball.getCollider().right = gc.mScreenX + 10;
            ball.reverseXVelocity();
        }
    }

}
```

Note though, there has been a small change in run()
```java
public void run() {
        update();
        gc.media.start();
        gc.media.setLooping(true);

        // Now the bat and ball are in
        // their new positions
        // we can see if there have
        // been any collisions
        detectCollisions(gc.ball);
        detectCollisions(ball2);
    }
```
Now we're making it so the collisions are detected for both the main ball, and our special member ball. \
\
So in theory this should work, but fuck I didn't actually play test this. Lets test this. 
As a temp test, go to our GameWaitingState and on the onTouchEvent() function change the line 'gc.context =  new GameRunningState(gc)' to 'gc.context = new Level1State(gc);' \
\ 
You should see we now have two balls! 

So this code isn't perfect, but I hope it displays the idea well enough on how you should be thinking of modifying the game. Also this makes level selection easier and now we can literally just do ' context = new OurLevel(gc) ' or something like that. \
\
Heres the completed code for reference.
```java
package com.example.breakout.States;

import android.graphics.BitmapFactory;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.RectF;
import android.util.Log;
import android.view.MotionEvent;

import com.example.breakout.BOBall;
import com.example.breakout.BOGameController;
import com.example.breakout.R;

public class Level1State extends State{

    BOBall ball2;

    public Level1State(BOGameController gc) {
        super(gc);
        ball2 = new BOBall(gc.mScreenX, gc.paddle);
        ball2.sprite = BitmapFactory.decodeResource(gc.resources.getResources(), R.drawable.ball);
        ball2.reset();
    }

    public void draw(Canvas mCanvas, Paint mPaint)
    {
        new GameRunningState(gc).draw(mCanvas, mPaint);
        ball2.draw(mCanvas, mPaint);
    }

    public void run() {
        update();
        gc.media.start();
        gc.media.setLooping(true);

        // Now the bat and ball are in
        // their new positions
        // we can see if there have
        // been any collisions
        detectCollisions(gc.ball);
        detectCollisions(ball2);
    }

    public void update() {
        // does nothing for now
        gc.ball.update(gc.FPS);
        gc.paddle.update(gc.FPS);
        ball2.update(gc.FPS);

        for(int i = 0; i < gc.blocks.size(); i++)
        {
            gc.blocks.get(i).update(gc.ball); // if collided with ball
            gc.blocks.get(i).update(ball2); // if collided with ball
        }
        gc.won = wonGame();
    }

    public boolean onTouchEvent(MotionEvent motionEvent) {
        return new GameRunningState(gc).onTouchEvent(motionEvent);
    }

    private boolean wonGame() {
        for(int i = 0; i < gc.blocks.size(); i++)
        {
            if(gc.blocks.get(i).getDeadStatus() == false)
                return false;
        }
        return true;
    }

    public void checkWon() {
        /*
        checks if all the blocks have been destroyed and plays the sound effects appropreately
         */
        // Check to see if the player won
        if(gc.won) {
            gc.context = new GameWonState(gc);
            gc.won = false;
        }
    }

    private void detectCollisions(BOBall ball) {
        // Has our ball hit the paddle?
        if(RectF.intersects(gc.paddle.collider, ball.getCollider())) {
            // realistic bounce
            ball.getCollider().bottom = gc.paddle.collider.top + (float).01; // shhhhh. We're making it so the ball isn't constantly colliding
            ball.blockBounce(gc.paddle.collider);
            ball.incrementSpeed(50);
        }

        //handle walls

        // bottom wall
        if(ball.getCollider().bottom >= gc.mScreenY) {

            if (gc.lives > 0) {
                gc.lives--;
                Log.d("Lives:", "" + gc.lives);

                gc.context = new GameWaitingState(gc);
                // user just lost a life and the game isn't over in this part of the statement
                // pause the game so player can get their bearings

                // Phillip Note: I moved the code here into the draw() method in order to
                // display game over text so that draw didn't just immediately overwrite it

            }
            if(gc.lives == 0){ // Fun scoping issue.
                gc.context = new GameOverState(gc);

            }
        }

        // Top wall
        if(ball.getCollider().top < 0) {
            ball.getCollider().top = 0;
            ball.reverseYVelocity();
        }

        // Left Wall
        if(ball.getCollider().left < 0) {
            ball.getCollider().left = 0;
            ball.reverseXVelocity();
        }

        // Right wall
        if(ball.getCollider().right > gc.mScreenX) {
            ball.getCollider().right = gc.mScreenX + 10;
            ball.reverseXVelocity();
        }
    }

}


```