## Narrative structure
Being an arcade puzzle game, Tetris features no background storyline, and instead focuses on its gameplay.

## Gameplay
The objective of the game is to stack several falling blocks to fill horizontal lines in order to eliminate them.

The blocks, also called _tetrominos_, are each made out of four square blocks, and come in seven different shapes, each with its own color: the red I block, the blue O block, the green T block, the cyan S block, the orange Z block, the yellow J block, and the purple L block. The player is able to control one tetromino at a time, with the subsequent one appearing at the top of the screen once the previous one is placed down. They will also be able to rotate the blocks as they are falling, 90º anti-clockwise at a time, and make them fall faster for any amount of time if they so choose. The blocks fall at a uniform speed that gets faster as the player progresses through the game.

When a row is filled, those blocks will disappear and the ones above it will move down. Game over is achieved when the stack reaches the top of the screen and blocks can't fall. When that happens, the player is able to insert a coin to continue playing.

The gameplay is bounded in a 10x20 tile grid, or playfield, outside of which blocks can't be moved, placed, or appear. If a block can't rotate because of a wall, it will be pushed away from it, and if it can't rotate at all, it will keep its position.

![image](https://user-images.githubusercontent.com/99959458/156882219-2d28eb1e-a418-4178-82f6-a76ae2d38691.png)

The game is divided into several rounds, the objective of which is to clear a certain number of rows. As the player clears more rounds, this number will increase, or a new gimmick will be introduced. These gimmicks include: a starting formation of blocks, single-tile blocks appearing on top of the stack each time a certain amount of tetrominos are placed down without a line being cleared, and the stack moving upwards whenever a certain amount of tetriminos are placed down. When a round is cleared, all blocks are removed, and the next round will start.

In singleplayer mode, stats appear on the right of the screen, showing several colored bars which grow as tetrominos of that color are used. In multiplayer mode, the stats screen is replaced by another playfield, and players compete to get a higher score than their opponent.

The game features a scoring system. One main component of it is a rainbow-colored gauge that will fill up as rows are cleared by one stage (or bar) every 4 cleared rows, up to 9 bars. The score will increase according to these rules:
* Each time a tetromino is placed down, a bonus will be awarded, following this formula: _s=d(r(r+h))_, where s is the score the player will gain upon dropping the block, d will take the value of 2 if the block is dropped using the fast fall mechanic, or 1 otherwise, r is the number of bars on the rainbow meter, plus 1, and h is the row the tetromino is placed on, minus 1 (if placed on the bottom row, h would be 0). Note that the maximum value of r(r+h) is 250. 
* Every time rows are cleared, the score will increase, depending on the number of rows cleared at a time: 50 for 1 row (single), 150 for 2 rows (double), 400 for 3 rows (triple), and 900 for 4 rows (tetris).
* Each time a round is cleared, a bonus is added to the score, based on the amount of empty rows above the block stack, following this formula: _p=5n(n+1)_, where p is the number of points the score will go up by, and n is the number of rows. 
* In multiplayer mode, when one of the players clears a round faster than the other, 2000 points will be added to their score.

The game also features a difficulty setting, consisting in it starting at a later round, with a bonus added to the score if the player chooses the harder options: choosing _easy_ gives no bonus, _medium_ adds 20000 points, and _hard_ awards 40000 points.

## Level analysis
As stated previously, the goal of each round is to clear a specified amount of rows. The speed in which blocks fall increases as the game goes on. In addition, some rounds have a gimmick that acts as an obstacle for the player:
* Starting formation of blocks: the round begins with a set configuration of blocks that players need to work around.
* Single-tiled blocks appear: after a number of tetrominos have been placed, a 1x1 grey block will appear directly on top of the stack, at the left-most or second left-most position. Clearing a line will reset the counter for this number.
* Stack moves upwards: each time an amount of tetrominos have been placed down, an empty line will appear below the stack, and everything else will be moved up by one row.

![image](https://user-images.githubusercontent.com/99959458/156891012-54935bb7-77d2-4ce8-87a2-5b8494dc3ae5.png)

Round|Rows required|Gimmick|Specifications
---|---|---|---
1|5|No gimmick|Easy mode starting round
2|10|No gimmick|
3|12|No gimmick|
4|10|Starting formation of blocks|Normal mode starting round. Formation: 8-block-tall column on each side of the playfield
5|13|Starting formation of blocks|Formation: 10 blocks distributed around the bottom of the playfield
6|16|Starting formation of blocks|Formation: a triangle in the bottom middle of the playfield
7|12|Single-tiled blocks appear|Hard mode starting round. Frequency: one block per 8 tetrominos
8|15|Single-tiled blocks appear|Frequency: one block per 5 tetrominos
9|18|Single-tiled blocks appear|Frequency: one block per 3 tetrominos
10|12|Stack moves upwards|Frequency: one line per 8 tetrominos
11|15|Stack moves upwards|Frequency: one line per 6 tetrominos
12|18|Stack moves upwards|Frequency: one line per 3 tetrominos
13|12|Starting formation of blocks|Formation: 2 triangles, one on each side
14|15|Starting formation of blocks|Formation: 6 blocks in a hexagon-like shape
15|18|Starting formation of blocks|Formation: 4 short diagonal lines
16|12|Starting formation of blocks|Formation: letters spelling the 1st place high score initials
17|15|Starting formation of blocks|Formation: letters spelling the 2nd place high score initials
18|18|Starting formation of blocks|Formation: letters spelling the 3rd place high score initials
19|12|Single-tiled blocks & block formations|Formation: same as in round 4. Frequency: one block per 8 tetrominos
20|15|Single-tiled blocks & block formations|Formation: same as in round 5. Frequency: one block per 6 tetrominos
21|18|Single-tiled blocks & block formations|Formation: same as in round 6. Frequency: one block per 3 tetrominos
22|12|Stack moves upwards & block formations|Formation: same as in round 4. Frequency: one line per 8 tetrominos
23|15|Stack moves upwards & block formations|Formation: same as in round 5. Frequency: one line per 6 tetrominos
24|18|Stack moves upwards & block formations|Formation: same as in round 6. Frequency: one line per 3 tetrominos
25|12|Single-tiled blocks & stack moves upwards|Frequency: one block and one line per 8 tetrominos
26|15|Single-tiled blocks & stack moves upwards|Frequency: one block and one line per 6 tetrominos
27|18|Single-tiled blocks & stack moves upwards|Frequency: one block and one line per 3 tetrominos

After round 27, the number of rows needed to clear a round and the gimmicks loop through rounds 16-27's.

## Controls
The player is able to insert a coin by pressing the space bar, move the tetrominos left and right using the left and right arrows, make them fall faster using the down arrow, and rotate them using the Z key. Blocks can't be moved upwards. The player is also able to navigate through menus with the arrow keys, and select an option with the Z key.