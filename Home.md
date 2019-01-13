Pacman Game
Author : Yael Hava and Naama Hartuv.
The goal of the game: the player will eat all the fruit on the board while accumulating a maximum score.
About the game: in this game the player wants to get a maximum score, on order to do that he need to eat the fruits on the board. But he needs to be careful, there are guests that can eat him and can cause lose points. In addition, there are some other Paceman's that also wants to eat the fruits, they can't make you lose points, but they can eat also fruits and then you couldn’t reach the fruits points. if the player wants, he can eat also the other Paceman's and reach more points.
How to play: to start the game the user needs to upload the board game. In order to do that he need to click the "Load" button and choose the board game the he wants to play with.
After upload the game, the board game will look like that. for example:

![](https://github.com/yaelhava/PackmanFinalGame/blob/master/%D7%A8%D7%90%D7%A9%D7%95%D7%A0%D7%94.jpg)

Now, for the player there are two options for playing the game:
•	Human game: first the player will decide where he wants to place his player on the screen. Now he will need to choose the "Run" bouton for play this game. 
In this game the player controls the movement of his player with a click mouse. Where he will click, that’s the direction that the player will keep going. In this way the player will eat fruits and run from ghosts as he wishes. 

•	Automatic system game: in this game the only thing that the player will control is where to placemark his players point start. After he placemark the points start he will run the "Run Algo" bouton and then the system will run at herself as the algorithm works:

![](https://github.com/yaelhava/PackmanFinalGame/blob/master/%D7%A9%D7%A0%D7%99%D7%99%D7%94.jpg)

The algorithm
At first you can see in the diagram below hoe we plane the algorithm:

The algorithm calculates the best way to eating fruits without run to blocks. the algorithm works base to Dijkstra algorithm (you can see explain in https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm ), who calculate the shortest road from some point in the graph to his target. In our game the source will be the player and the target will be the fruit how is the closest to him. (actually, to calculate this, we will do the opposite and make the fruit to be the source so in dis way we can decide which is the closest fruit to our player).
The calculate will need the roads between each two points how isn’t interest with the blocks that on the graph. After we gets all the roads, we can tell what is the fastest way to get to the target. 
For example, in the picture below we can see that between 'a' to '2' we have road but between 'a' to '9' the road will not calculate.
  




![](https://github.com/yaelhava/PackmanFinalGame/blob/master/%D7%A9%D7%9C%D7%99%D7%A9%D7%99%D7%AA.png)



After we have the best way to go from player to fruit, the player will run according to the points road and do it for each fruit until all the fruit will ends or the time of game will end. 

In the end of the game you can see your score game in the SQL table and see the comparatively with other players.
Enjoy! 😊 

