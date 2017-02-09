Welcome to the TetrisGame wiki!

# Preliminary requirments
-tetris requirements

-There shall be 6 different types of blocks

-all blocks shall be able to rotate left.

-all blocks shall be able to rotate right

-blocks shall fall at a rate of 1 row/sec * the current level

-the level count shall increment after every 10 lines cleared

-a line shall be cleared if ever segment of a given row has a cells occupied

-a row shall be 10 cells wide

-the board shall be 18 cells tall

-the game board shall be 10 x 18 characters

-the game shall be represented using standard ascii characters

-block cells shall be represented by the ascii character '#'

-blocks shall fall at an inital rate of 1 row per second

-the fall rate shall increase at as the level increases

-the fall rate shall be equal to (1 * current level) rows per second

-new blocks shall be generated randomly

-a new block shall be generated at the top centrer of the game board

-a new block shall be generated in a random orientation

-a new block shall be generated as soon as the previous block has "landed"

-points shall be awarded per block landed at a rate of 5 points per block * the current level

-points shall be awarded per line cleared at a rate of 100 ^(num lines cleared)