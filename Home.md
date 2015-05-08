Welcome to the FlyingPryglsPalace wiki!

# Description
We are creating a wizard arena game inspired by Atari's arcade game Combat. 
The game consists of two player controlled wizards battling eachother in a small "arena".
Each wizard can shoot projectiles at eachother. There are two types of projectiles: A fireball and a frostball. Each player can switch between the two as they like. The fireball will deal 15 damage, while the frostball deals 10 damage, but slows the movement speed of the opponent.    
There are also obstacles, in the shape of flames, spawned randomly on the map which players can use to both their advantage and disadvantage. A powerup will spawn randomly on the map. If picked up by a player, it will increase that player's movement speed. The buff stacks, so that the movement speed will increase each time a powerup is picked up. When picked up, a new instance of the powerup will spawn.   
Walking into an obstacle, will decrease your health and remove your powerup, but it will also remove the slow effect from being hit by a frostball. Players can also shoot fireballs through the obstacles to increase the speed of the fireball. Frostballs will remove the obstacles. Removing an obstacle will spawn a new one at a random location. There will always be ten obstacles.  
The goal of the game is to get the other player to reach 0 health. Both players start with 100 health.  

# System description

1. MainClass is where everything else is put to use. Files a stored in the Game Container using void init(gamecontainer),
Inputs, such as keypresses, are listened to through the void update(gamecontainer, delta), where animations are also controlled. 
Everything that needs to be drawn is called in the void render(gamecontainer, graphics) function, and collision between all the objects
in the game is run through the void collision(player, obstacle), and pcollision(player, powerup) functions.

2. Player Class is where all the data needed to create a controllable player is allocated. I.e. its X and Y positions, its sprites, animations an so forth.

3. Projectile Class is using Player coordinates to know in which direction it should shoot. It takes images, duration (integers used to determain how often, 
and for how long each sprite should be drawn in the renderer)It also takes input through keypresses, enabling a player to shoot and switch between two different kind of weapons. 

4. Obstacle Class is alot like the Projectile Class. It gets an random position from a random Integer function, and check for player position ( to avoid collision upon spawn )
before an instance of it is added to the ArrayList located in main, and afterwards drawn in the renderer. It damages the player upon impact and restores the players movement speed to default.

5. Powerup Class also checks for collision with player. Unlike the Obstacle Class, the Powerup adds a more movement speed to a given player. There can only spawn
1 obstacle at a time. 
 
## Controls
Each player can move up, down, left, right and all diagonal directions.

Player 1:
 
**Move up:** Arrow key up  
**Move down:** Arrow key down  
**Move right:** Arrow key right  
**Move left:** Arrow key left.  
**Move diagonally:** Mix of two arrow keys, e.g. arrow key right and arrow key up to move diagonally up while moving right.     
**Fire projectile:** Right control.  
**Choose Frostball:** Numpad key 1.  
**Choose Fireball:** Numpad key 2.  

Player 2:   
**Move up:** W  
**Move down:** S  
**Move right:** D  
**Move left:** A  
**Move diagonally:** Mix of two WASD keys, e.g. D and W to move diagonally up while moving right.   
**Fire projectile:** Space  
**Choose Frostball:**  1.  
**Choose Fireball:**  2.   

## UML Diagram

![](http://i.imgur.com/udeTGSU.png)