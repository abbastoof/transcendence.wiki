# Game Rules
* Game length **max 5 mins**
* Or **11 points** to win
* If it’s tied at 5 minutes, sudden death. Ball speeds up.
* Who has more points in the end
* Ball comes from the center, random angle, range 100 degrees for each side, can be refined later. Direction based on who lost the previous rally. First serve direction can be a coin flip
* If player quits, automatic loss, _decide score later_
* Nice to have: Serving if you win the rally, animated line shows which angle the serve would go, and you have to hit the serve button when you have the correct angle

# Gameplay Loop:
### Player Input Handling:
1. **Discuss how player input (keyboard or mouse) will be captured and processed to control paddle movement**
* Keyboard only.
* Event listener in client. Movement after keypress handled in client and new position is sent to server.

2. **Determine how to handle simultaneous input from both players, especially in online multiplayer mode**

### Game State Management:
1. **Define the structure of the game state, including paddle positions, ball position, scores, and game timer.**
* Position of paddles
* Position of the ball
* Velocity and angle of the ball
* Time left in the game
* Score
* Length of the ball rally (the longer it takes, ball speeds up slightly?)

2. **Discuss how the game state will be updated and synchronized between the server and clients**
* clients only send the user events
* server would have two threads for each client, one for listening events from player, other for sending game state to the client
* research how to detect lag from clients
* **UDP or TCP?**
* * with udp we can just send and hope for the best and send the next. If we do 30fps it doesn’t matter if couple packages are lost
* * with tcp we would have to have a loop system where we attempt to send something, if it’s not successful, we update game state and attempt to send the new state
* * with udp we have to implement our own lag detection, research more into it. Udp only for realtime stuff, tcp for database stuff
* we can just update client when it receives packages, if package is lost, then it’s lost, boohoo.

### Collision Detection:
1. **Decide on the collision detection algorithm for detecting collisions between the ball and paddles, as well as boundaries.**
* We only care about the edges of the ball, and one side of the paddle, which is a plane. If one point of the ball has same x coord as the collision plane of paddle and y axis match, it’s a collision. 
* Check collisions every frame
* Check if Y-axis of one point of the ball matches with the y axis of the wall/collision plane
2.**Determine how collisions will affect the ball's trajectory and velocity.**
* Wall collisions can be “normal” and relative to the angle.
* Collision with the paddle could work as if the paddle was curved, closer to edge the collision is, the angle gets more extreme towards that side of the paddle. Decide the range for the angle difference.
* The more off centre the ball hits, the faster it gets?

### Game Over Handling:
1.**Determine what actions are taken when the game ends, including displaying the winner, updating player statistics, and resetting the game for a new match.**
* Server sends game result to the database (score, time, longest rally?)
* When we get ok from database server, game session on the server is destroyed
* Client shows end result and winner, any other stats if we need/want to show

# Data Needed to Start the Game:
### Player Initialization:
1. **Define how players are initialized and assigned to each paddle, including local and online players.**
* In online 1vs1, client is always controlling the left side player
* Client can "flip" the view for “player two”.
* Player one and two can be decided randomly in casual games
* In local play, player one plays left side of the keyboard, player two the right

2. **Discuss how player aliases or identities are managed, especially in online multiplayer mode_**
* Client can display player names on the screen during play.

### Game Setup Parameters:
1. **Determine any configurable parameters for the game setup, such as paddle speed, ball speed, and game duration**
* find the sweet spot for default values regarding paddle and ball speed, on server side things can be easily adjustable
* No need to let the users configure stuff, at least not yet
* Paddles are in the middle when game starts
* End of each rally, leave paddles as they are, don’t return them to the middle

2. **Discuss how these parameters are communicated between the server and clients to ensure consistency.**
* Client will only receive game state, no need to know anything else
* Server will receive clients new position.

# Actions After Ending the Game:
### Updating Player Statistics:
1. **Decide how player statistics, such as win/loss records, total games played, and average scores, are updated after each match.**
2. **Discuss how this information is stored and retrieved from the database.**

### Game Result Storage:
1. **Determine how game results, including match outcomes and player scores, are stored in the database for historical records.**
2. **Discuss any additional metadata to be saved with each game result, such as timestamps or game duration.**

### Handling Game Rematches:
1. **Discuss the possibility of allowing players to rematch after a game ends and how this is facilitated in the game flow.**
2. **Determine if any additional actions are required, such as resetting game parameters or updating player states.**
