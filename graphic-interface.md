In the second part of the project we created a graphical interface so we can see the course of the game.
Running the game by the JAR file first opens a window where you can insert an ID and a number level after entering the data another window will open where you can see the Pokemon and Agents graph.

To do this we used several classes:
1.frameStart:this class is to creat a frame to the Entrance window.the frameStart constructor get String s,MyClient n,Thread client ,creat startPanel by seand him MyClient and his thread.

2.panelStart implements ActionListener :In this class we implement the function paintComponent where we add the text windows to get an ID and level number and the function  actionPerformed Listens to the game start button as soon as this button is pressed this function takes the level number and the ID number updates them at the client received and activates the client's nuisance.

3.MyFrame-this class is to creat a frame to the game board,she have field of MyPanel.
 
4.MyPanel-In this class all the drawing of the game window is done.It has the functions  updateFrame thar ????????
and also the functions paintComponent which includes within it call to the functions-drawBackgrounds that add the imges to the panel,drawPokemons
drawAgents and drawGraph that call to help functions drawEdge and drawNode

5.panelTimer:class the creat a panel.this panel contain the  time left until the end of the game.Use this class while creating the game board



![](https://github.com/avihugoren/OOpEx2/blob/master/wiki_images/open.PNG)


![](https://github.com/avihugoren/OOpEx2/blob/master/wiki_images/game.PNG)
The game board-on the left the timer and on the right the agent values.
The orange Pokemon is a Pokemon that is eaten from a large node key  to a small one and the green one is from a small node key to a large one.