Shiffany
Shiffany was designed to be a passive snake with the main objective of surviving the longest amongst all the other snakes on the game board. The code was written keeping this primary objective in mind.

The approach used by Shiffany was as follows:

Check if you are at a corner, because if you are, then you will only have one viable move—make that move.
Compute the path to both your tail and the closest piece of food on the board.
If you are hungry and there exists a path to the closest piece of food, make the best move to get closer to the food.
If you are not hungry or there doesn’t currently exist a path to the food, check to see if there is a path to your tail, if there is, then make the best move to get closer to your tail.
If there isn’t a path to your tail, make a move in the direction with the most “promise.”
Algorithms and strategies used by Shiffany:

A* search: used to compute an efficient directed path from your current head location to the nearest piece of food, and also to your tail.
Flood fill: used to compute the amount of “promise” moving in a particular direction presents you with – both of the entire board and also a limited number of squares accessible from your head.
Tail trimming: under certain circumstances, there may not be a path to your tail; however, there may be a path to an enemy snake’s tail. To avoid getting stuck, you can mark the squares where the enemy’s body is as walkable if, by the time you reach that square, the snake’s body would have disappeared from that location.
Appending fake heads: one of Shiffany’s secret weapons. Every snake gets fake heads appended in every direction it could move. The flood fill takes these fake heads into account, helping you avoid dangerous wall death situations and getting yourself stuck.