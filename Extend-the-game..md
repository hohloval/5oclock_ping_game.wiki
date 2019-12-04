There are many different ways to extend Ping. It can be cosmetic or functional. Here is an example of each.
# Cosmetic
A straightforward way to extend the cosmetics of the game is to make it more colorful. 
## Change boundary colors
Randomly change the color of the upper and lower bounds as the ball hits them.
* Send the ``upper_bound`` and ``lower_bound`` objects to the ``Ball`` object in the ``main`` file.
* Add a ``random_color`` method to the ``Boundaries`` class.
* Call this method on the ``upper_bound`` and ``lower_bound`` in the two cases where the ball collides with the boundaries in the ``move`` method of the ``Ball``.

![](https://media.giphy.com/media/UvVszlnQTE3FoxAi4x/giphy.gif)
# Functional
Adding difficulty to the game is one way to change how the game plays.
## Change paddle height.
Give the player the ability to change the height of the paddle.
* Make two methods in the ``game`` class.
  * ``increase_paddle_height`` : increases paddle height by 10.
  * ``decrease_paddle_height`` : decreases paddle height by 10.
* Add ``up`` and ``down`` buttons in the ``menu`` class. Set the ``on_click`` methods to ``increase_paddle_height`` and ``decrease_paddle_height`` respectively.
* In the ``draw_menu`` method in the ``main`` class, add a rectangle which will be a physical representation of the in-game paddle according to the current ``paddle_height``. 

![](https://media.giphy.com/media/gi9dIn2HoRimt57zJ7/giphy.gif)



