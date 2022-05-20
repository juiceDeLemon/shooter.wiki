# Welcome to the shooter wiki!

_Please note that this project is still in beta._

# Player
The player is a triangle.

## Movement

You can use WASD to move the player (W = forward, A = left, S = backwards, D = right) <br>
The player's direction would not change. 

Use the mouse to control the player's direction. <br>
The direction is a `float` value. It will not round off to an `int`.

## Shooting

You can press SPACE to shoot one bullet. Each press shoots one bullet only. <br>
(If you hold the space bar, it will still only shoot one bullet.)

By using the algorithm: <br>
x += cos(direction)*speed <br>
y += sin(direction)*speed, <br>
it moves in the direction `direction`. <br> <br>
The direction is controlled with the mouse. (Player)

# Enemies
The enemies are circles.

## Spawning

The enemies spawn at a random rate between 35 - 50. <br>
There are 12 spawn points, each in a different location throughout the edge of the screen, distributed evenly. <br>
It will choose a spawn point and choose a direction to move, respective to the the spawn point. <br>
The angle will vary ± 35 degrees.

## Movement
By using the a similar algorithm with the bullet: <br>
x += cos(direction)*speed <br>
y -= sin(direction)*speed, <br>
it moves in the direction `direction`. <br>

## Getting hit
If an enemy got hit by a bullet, the bullet and the enemy will both die.

@name-take-n

