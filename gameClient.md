This part is about creating a game on the directed weighted graph the game name is the pokemons game.
On the game we have agents and pokemons and the agents needs to catch as many pokemon as possible the more the agents catch the score go higher 
the game is managed by a server and the communication with it is done by the game client interface. the information is sent from the server in json configuration.
In this section we also created a graphical interface that can be read in detail on the page "graphic interface"

This section is divided into the following classes:

1.CL_Pokemont:each pokemon has edge,value,type,Point3D pos,distance from the closest agent and the agent who came in his direction.
The functions of this class are getDist  that return the distance from the closest agent,setDist,setAgent that the the agent that comming in his direction,getAgent,get_edge and set_edge that the pokemon is on,getLoction that return the Point3D where the pokemon is,getType will return in which direction of the edgec need to go to eat this Pokemon,getValue,equals that equal pokemons by location,comperTo that returns which Pokemon has a greater value and function that gets pokemon and update this pokemon with the other pokemon extra fields.
 
2.CL_Agent-

3.Arena-the fields of this class are __gg(directed_weightet_graph),_agents,_pokemons.

4.MyClient-the fields of this class are _win(MyFrame),_ar(Arena),gameTime,id and scenario_num.
in this class we hava the following functions-
setId-Updates the ID to the number that received 
setScenario_num-set the number of the level
init-This function creates the graph from the Jason that received from the server, places the agents next to the high value Pokemons and also creates 
  the GUI.
run-call to the function init and then start the game.As long as the game is running this function calls the moveAgants function.
nextNode-Checks each agent which Pokemon to go by the value of the Pokemon,his distance and the agent's speed.
MoveAgent-Moves the Pokemon by call to move function and checks that each agent has a Pokemon (If another agent took him the Pokemon because he's closer)
  
5.Ex2-In this class is the main that runs the game .he check if a OD and number of leel has been received in  the CMD,if not the start window opend.

6.Point3D-the class represents the origin point:[0,0,0].The fields of this class are x,y,z.
The functions of this class are get x,y,z,distance,equals and toString.

7.Range-each Range have _min,_max.
The functions of this class are isEmty(if the range is empty),get_max,get_length,set_Max,get_min,set_min,getPortion and fromPortion

8.Range2D-his class represents a 2D Range, composed from two 1D Ranges.
The functions of this class are getPortion and fromPortion.

9.Range2Range-This class represents a simple world 2 frame conversion (both ways).
The functions of this class are world2frame and getFrame.