# BOGameController
Alright, so the BOGameController you can think of as a collection of variables that every BOGame instance shared. To put in perspective think about a standard game like Mario. In every level of Mario, there are things that shared between levels such as the score, the number of lives, the actual Mario sprite, the enemies, so on and so forth. If we were to code Mario, then all of these things (and more) are stored in the BOGameController for easy access. The actual methods of BOGameController aren't super important besides onCreate() so lets look at that. 

```java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Code adapted from our Java text.
        // Comment here just to please Gabby ;)

        Display display = getWindowManager().getDefaultDisplay();
        Point size = new Point();
        display.getSize(size);
        resources = this; // set the resources so other classes can grab them.


        mBOGame = new BOGame(this, this, size.x, size.y);

        //initailize sound effects
        media = MediaPlayer.create(this, R.raw.game_soundtrack);

        media_won = MediaPlayer.create(this, R.raw.you_won);

        media_lost = MediaPlayer.create(this, R.raw.game_over);
        setContentView(mBOGame);

        Log.d("DEBUG: ", "CREATE");

        context = new GameInitState(this);
    }
```

So its pretty much the same as the Pong code (which I want to note here that some of you complained about not understanding this code without reading this chapter despite my many insistances that you do so....). We first start by creating a new BOGame instance. This is essentially the 'game' aspect of our project, and will be the main object that the user interacts with. After onCreate() has finished running, we will be giving the _control flow_ over to BOGame, meaning that no function in BOGameController will run anymore, it will now mainly be functions called from BOGame. 
\
\
After we do this, we just initialize some members that can be initialized here (although we should probably do more), and we set the content view to BOGame. All this means is that we aren't using the default android view to render our app. We will overwrite it in mBOGame. 
Finally, we set our context. The _context _ of our program is essentially what state we are in. States will be important once we talk about BOGame, but essentially states form the main backbone of our code and is what allows us to code different behavior depending on what state we are in. Currently, the context is in the GameInitState (which is the state that plays the title animation, then transitions to GamePauseState). 
\
\
Anyways to summarize this Object 
* Initializes the BOGame 
* Initializes whatever nonsense is needed
* Stores member variables that are shared across all levels 
* changes the state via context to the GameInitState

# BOGame
The BOGame object is the heart of our app. It's what initializes many of our sprites (although we should move this) and sets up the game to be played. Although there are many methods here, the 3 that are the most important are: 
\
run(), draw(), and onTouchEvent().
\
\
These methods are _threaded_ methods meaning they will be called every single frame update. This allows us to do things like move the paddle, move the paddle, check for game wins and so on and so forth. It's also what allows our state machine to function like it does. Let's take a look at the draw() method to demonstrate this. 

```java
private void draw() {
        /*
            This function takes nothing as a parameter and returns nothing.
            all it does is modify our mCanvas object and draws our playing
            area.
         */
        if(holder.getSurface().isValid()) {
            mCanvas = holder.lockCanvas();

            gc.context.draw(mCanvas, mPaint);

            if(DEBUGGING) {
                printDebuggingText();
            }

            holder.unlockCanvasAndPost(mCanvas);

        }
    }
```
The purpose of the draw() method is to draw all our game objects onto the screen. However, we note that this code doesn't seem to do any of that! All it does is call gc.context.draw(). 
\
\
This is where inheritance and our state machine come into play. We said earlier that the context object held what state we are in. Right now we are in the GamePauseState (as the GameInitState transitions to the GamePauseState immediately after the title). Therefore, this bit of code is going to call GamePauseState's draw method due to inheritance! Lets take a look at the GamePauseState.
```java
public class GamePauseState extends State {

    public GamePauseState(BOGameController gc) {
        super(gc);

    }

    public void draw(Canvas mCanvas, Paint mPaint) {
        // draw the pause menu if pause state and running
        gc.myLayout.draw(mCanvas, mPaint); // draw the background over the blocks.
        gc.menu.draw(mCanvas, mPaint);
    }

    public void run() {
        // What should pause do while the game is running?
    }

    public void update() {
        // does nothing for now, but can be used as a 'listener' later
    }

    public boolean onTouchEvent(MotionEvent motionEvent) {
        switch(motionEvent.getAction() & MotionEvent.ACTION_MASK) {

            case MotionEvent.ACTION_DOWN: //placed finger on screen
                if(gc.firstStart){
                    gc.firstStart = false;
                    gc.context = new GameWaitingState(gc); // TODO: temp, once we get our gametitlestate working we can remove.
                    return true;
                }
                gc.context = new GameRunningState(gc);

        }
        return true;
    }
}
```
As we can see from the code, GamePauseState's draw() method draws the background then the pause menu! Notice that when you start the game after the intro screen this is what you see. Although this looks like a static image, remember draw() is a threaded function, so really this pause menu is being drawn every single time the frame update. Anyways, as one can see. This is whats being called to draw in our pauseMenu. I want to stress this again, BOGame's draw() method itsself isn't doing any of this. Its calling the context's draw method to actually do shit. 
\
\
Alright, now think about what you the player does once you see the pause screen, well we tap the screen and the game starts playing yes? What causes this however... Well, going back to BOGame, we note the onTouchEvent() method. 
\
This method gets called any time the user touches the screen. 
Lets look at BOGame's onTouchEvent() method.
```java
@Override
    public boolean onTouchEvent(MotionEvent motionEvent) {

        return gc.context.onTouchEvent(motionEvent);
    }
```
Well that was short. Once again we simply see what state we are in and call that states onTouchEvent method. Right now  we are in the GamePauseState, therefore that is the method that will be called. Let us look at said method. 

```java
public boolean onTouchEvent(MotionEvent motionEvent) {
        switch(motionEvent.getAction() & MotionEvent.ACTION_MASK) {

            case MotionEvent.ACTION_DOWN: //placed finger on screen
                if(gc.firstStart){
                    gc.firstStart = false;
                    gc.context = new GameWaitingState(gc); // TODO: temp, once we get our gametitlestate working we can remove.
                    return true;
                }
                gc.context = new GameRunningState(gc);

        }
        return true;
    }
```
ignore that if(gc.firstStart)... block. It is temp code that I will remove later. But note directly after that! We are changing the state we are in! gc.context = new GameRunningState() puts us into the GameRunningState. Therefore, back in BOGame, whenever we see gc.context.<method>. It will be using a different version of them! (which is called every frame because they are threaded remember! This is why when you tap, the transition between states is instantaneous because the SECOND the state changes, draw(), run(), and onTouchEvent() will call the new states version of these functions). 
\
\
Speaking of which let's take a look on how our code has changed in this new state, and how its reflected in the game. 
\
Here is GameRunningState's draw() method. 
```java
public void draw(Canvas mCanvas, Paint mPaint) {
        // draw nothing while game is running?
        // lock the canvas and ready to draw

        // Order matters. This should be drawn before the ball and paddle.
        gc.myLayout.draw(mCanvas, mPaint);
        // Choose a color to paint with
        mPaint.setColor(Color.argb
                (255, 255, 255, 255));

        gc.pauseButton.draw(mCanvas, mPaint);
        drawGameObjects(mCanvas, mPaint);

        mPaint.setTextSize(gc.fontSize);
        checkWon();

        int scoreSize = gc.fontSize / 2;
        mPaint.setTextSize(scoreSize);



        mCanvas.drawText("Score: " + gc.score,gc.mScreenX / 55,gc.mScreenY / 9, mPaint); // TODO: move this to UI class?
        mCanvas.drawText("Lives: " + gc.lives,gc.mScreenX / 55,gc.mScreenY / 20, mPaint);
    }
```
Note that now we aren't just drawing our pauseMenu, but we're drawing the pause button, the game objects (paddle, ball, and blocks), we are printing out the scores and lives and so on. And we can see this change. The minute we tap on the pause menu during the GamePauseState, it updates to GameRunningState, which changes the draw method to draw in our new things! Although on reflection I think we actually go to GameWaitingState... but hey look at that code now, you should understand whats going on ;). So that is esseentially what a state is. It's a collection of threaded functions that 'do things'. What these things are is dependent on what we want the state to represent about our app. We can also see that state transitions make a powerful tool in terms of encapsulation and code reuse. The encapsulation part is really important because there is only one context object, it garentees that these states are mutually exclusive and will never step on each other's toes. 
\
\
Heres what our current state machine looks like (in terms of this exercise)
```java
_____________________                 _____________________                        _____________________________
|  GameInitState()   |   ALWAYS      |   GamePauseState()  |   on player touch     |     GameRunningState()    |
|                    | ------------> |                     |  ------------------>  |                           |
|____________________|               |_____________________|                       |___________________________|
                                      Draws the Pause Menu                     Draws our Blocks and paddle and shit
```
\
\
Okay, so as the title says this is a brief discussion of the code. I didn't take about all of it, however you should have a better idea of how the code execution works. Try look at the run() function now, and I will tell you the run() function will be called every frame update as well. See if you can tell what the run() function does at these two states and see if the game reflects that... 