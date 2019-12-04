There are many different ways to extend Ping. It can be cosmetic, functional or simply convenience. Here are some example for a few of them:
# Cosmetic
A straightforward way to extend the cosmetics of the game is to make it more colorful. 
## Change boundary colors
Randomly change the color of the upper and lower bounds as the ball hits them.
* Send the **upper_bound** and **lower_bound** objects to the **Ball** object in the **main** file.
* Add a **random_color** to the **Boundaries** class.
* Call this method on the **upper_bound** and **lower_bound** in the two cases where the ball collides with the boundaries in the **move** method of the **Ball**.
# Functional
Adding difficulty to the game is one way to change how the game plays.
## Give the player the ability to change the height of the paddle.
