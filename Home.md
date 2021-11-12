How do you win? 

 You win by dodging the asteroids and trying not to be hit by them, you also have to get at least 50 points to win.

How do you lose? 

 By getting hit by the asteroid, it will show you a black background with words saying that you lost and it will also show how many points you have.

How do you play the game/ controls? 

 Firstly - there will be screen saying, 'what is your name?'
 Secondly - Type your name, nickname, username in the typing bar.
 Thirdly - There will be another screen that will come that says 'what level you want bro?' Easy, Medium, Hard, Asian.
 Fourthly - Type in what level you want in the typing bar: Easy, Medium, Hard, Asian.
 Fifthly - After you type what level you want to play, the game will start.
 Sixthly - Your controls are w,a,s,d. W is up, A is left, S is down, D is right.
 Seventhly - When the game starts, try not to crash into the asteroids with your Jet/Spaceship
 Eighthly - If you do touch the asteroid you lose and a black background will show up saying: "Shame Bruh You Trash, your score was" '(what ever score you got)'.
 Ninthly -  to replay the game or restart, press the refresh button and it will let yo go back to the Screen saying 'what is your name?'.

What variables/ constants will you need?  

 Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed



gameRun = true // this is for running game and game over 

Array  

Enemies (hold multiple objects for enemy info) 

Object  

enemy/asteroid

Enemy variables 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

Events 

KeyW // runs keyPressed function  

KeyA // runs keyPressed function 

KeyS // runs keyPressed function 

KeyD // runs keyPressed function 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

// if gameRun is false then display endgame score and username 

playerMove 

// if keypressed == true (eg W_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 


drawEnemies 

//forEach loop through enemies array and draw using colorRect function 


moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 



colorRect 

// draws rectangle gets x,y,w,h, color  

 
List of variables you will need (copy paste from your code but simplify = no numbers written in) 

Evaluation:  

Describe 2 relevant implications 

Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.   
Aesthetic = ensuring that the program looks clean and has no glitches when played.
 

explaining 2 relevant implications 

Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.  
Aesthetics = The user can play the game without any sprites missing and the movement of the player is key in the game.
  

Addressing 2 relevant implications 

Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed. 
Aesthetics = I have made that all the canvas's and sprite work well together, i made when the spaceship touches the asteroid the game stops and shows the endscreen. To replay the game you must refresh the page.

discussing how the information from planning, testing and trialling of components assisted in the development of a high-quality outcome. 

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage. The version control was helpful as I did lose some of my code somehow but that part was in an older version so I was able to go back and get it and incorporate it back into the current file.   
