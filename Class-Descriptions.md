# Class Descriptions
Here you will find descriptions of the various classes in our program.
## MainMenu <a name="mainmenu"></a>
`MainMenu(game: Game, size: tuple)`

The class that represents Ping's main menu. This is the first thing the user sees. It displays the title and instantiates multiple [Buttons](https://github.com/hohloval/5oclock_ping_game/wiki/Class-Descriptions/#button). It is initialized with a [Game](https://github.com/hohloval/5oclock_ping_game/wiki/Class-Descriptions/#game) object and a tuple of two integers `width` and `height`.
### Main Attributes
- `_buttons`: A list of `Button` objects to be displayed on the screen.
- `_game`: A `Game` object that can be edited or executed using the buttons.
- `_surface`: A pygame `Surface` where all the visuals will be drawn.
- `_high_score`: An integer read from `high_score_value.txt` used to display the current high score.
### Main Methods
- `display`: Called by `main.py` to display the main menu and check for user input.
- `_draw_menu`: Internal method used to actually draw the menu buttons and text to `_surface`.

## Game <a name="game"></a>
`Game(size: Tuple[int], goal: int)`

A class which represents the game of Ping. This class creates and manipulates actor objects which represent parts of the game (player paddles, ball, scoreboard) and displays them to the screen.
### Main Attributes
- 2 `HumanPlayer` objects (representing player 1 and player 2)
- 2 `ScoreBoard` objects (one for each player)
- `Ball` object
- `start_message` ,`pause_message`, and `game_over_message` Message objects
- `high_score` object
- `screen` object representing the game screen
- Various size attributes (Screen size, start position, x and y boundaries)
- `_actors` representing a list of all the in game actors
### Main Methods
- `on_execute`: The main loop for the game which updates and draws all game objects to the screen. This loop runs until the game ends, or the user exits
- `on_move`: Moves every object in the game if the game is not paused. 
- `return_to_menu`: Resets the players' score and exits the loop in `on_execute`
- `new_round`:  Resets the stage and positions of all the objects in the game for a new round.

## Actor <a name="actor"></a>
`Actor(x: int, y: int, width: int, height: int, y_bound: int, game: Game)`

This class represents a general object on the game screen. The Game class does not instantiate this object directly, rather it instantiates subclasses of this object. This class should act as a guide for creating a game object class.
### Main Attributes
- Position (`_x` and `_y` are the coordinates of the actor)
- Dimensions (`_width` and `_height` are the dimensions of the actor)
- `_color` the color of the actor
- `_speed` the speed of the actor
### Main Methods
- `move`: Abstract method which updates the actors position on the screen
- `draw`: Draws the actor onto the screen, should be overridden if needed

## Subclasses of Actor <a name="subclasses"></a>
### HumanPlayer 
This class represents the human player and their paddle.
***New Attributes***
- `_score` contains the score the player

***New Methods***
- `reset_pos`: Resets the position of the paddle to the middle (y coordinate) of the screen
- `move`: given a direction, changes the paddles position accordingly
- `change_score` increases the `_score` attribute by the given change

### AIPlayer
This class has been left un-implemented, but you can give it a try! Check out the [Extending the Game](https://github.com/hohloval/5oclock_ping_game/wiki/Extend-the-game.) page.
This class is supposed to represent the computer opponent, it would have attribute and methods similar to `HumanPlayer` but it would have a move method not based on player input.

### Ball
`Ball(x: int, y: int, y_bound: list[int] , x_bound: list[int], game: Game)`

This class represents the ball.
***New Attributes***
- Change in position (`_dx` and `_dy`) represent the amount of pixels the ball travels each frame in a given direction

***New Methods***
- `move` updated to change the `_dx` and `_dy` if the ball collides with an object. These are determined randomly if the ball hits a paddle, but if it hits the top and bottom, the signs of the variables are flipped
- `draw` is updated to draw a circle instead of a rectangle
- `check_collision` checks if the ball would collide with an object if it moves according to the `_dx` and `_dy` values.
- `new_direction` given a range, it returns random `_dx` and `_dy` values. 

### Boundaries
This class represents the upper and lower boundaries of the stage. They are just rectangles on the top and bottom of the screen.

### Message
`Message(x: int, y: int, width: int, height: int, y_bound: int, game: Game, text: str, is_shown: bool)`

***New Attributes***
- `_text` the text that the message displays
- `_is_drawn` whether the message is supposed to be drawn or not

***New Methods***
- `set_drawn` sets whether the text is supposed to be drawn or not
- `draw`updated to draw text

### ScoreBoard
`x: int, y: int, width: int, height: int, y_bound, player: Union[HumanPlayer, AIPlayer], game: Game)`

***New Attributes***
- `_score` the score of the player attached to this scoreboard
- `_player` the player that this scoreboard is keeping track of

***New Methods***
- `draw` updated to render text

## HighScore <a name="highscore"></a>
`HighScore(center_x: int, center_y: int, font_size: int, color: Tuple, curr_surface: pygame.Surface, score_file: str)`

A class which represents a high score. It can write and read from a file, as well as draw itself onto a Pygame surface.
### Main Attributes
- Position: the center of the high score text, given by `_center_x` and `_center_y`
- `_font_size` the size of the font
- `_score_file` the file where the score is to be kept
- `_high_score` the current high_score
### Main Methods
- `draw`: draws the high score to the game screen
- `store_score`: stores the current high score to the specified file
- `get_score`: reads the current high score from the specified file

## Button <a name="button"></a>
`Button(x: int, y: int, colour: tuple, width: int, height: int, label: str, on_click: Callable)`

A class that represents a button. The button is initialized with an x coordinate, y coordinate, colour, width, height, label, and a callback function. When displayed on screen, it's a rectangle drawn with its upper left corner at the given x and y coordinate.
### Main Attributes
- `_x`: An integer representing the rectangle's x coordinate.
- `_y`: An integer representing the rectangle's y coordinate.
- `_colour`: A tuple storing the RGB value of the button's colour. It contains three integers from 0 to 255.
- `_width`: An integer representing how wide the rectangle is.
- `_height`: An integer representing how tall the rectangle is.
- `_label`: A string representing what text will show on the rectangle.
- `on_click`: A callback function that runs every time the user clicks the button.
### Main Methods
- `draw(surface: Surface)`: Draws the button's rectangle with its label on the given Pygame `Surface`.
- `get_rect`: Returns the Pygame `Rect` object that this button represents.

# UML Diagram <a name="diagram"></a>
Here is a UML diagram which shows the interaction between each of the classes.

Click [here](https://i.imgur.com/e6LGD53.jpg) to open in a separate tab.
![Imgur](https://i.imgur.com/e6LGD53.jpg)