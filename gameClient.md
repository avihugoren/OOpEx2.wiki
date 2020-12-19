This part is about creating a game on the directed weighted graph the game name is the pokemons game.
On the game we have agents and pokemons and the agents needs to catch as many pokemon as possible the more the agents catch the score go higher 
the game is managed by a server and the communication with it is done by the game client interface. the information is sent from the server in json configuration.
In this section we also created a graphical interface that can be read in detail on the page "graphic interface"

This section is divided into the following classes:

1.CL_Pokemont:each pokemon has edge,value,type,Point3D pos,distance from the closest agent and the agent who came in his direction.
The functions of this class are getDist  that return the distance from the closest agent,setDist,setAgent that the the agent that comming in his direction,getAgent,get_edge and set_edge that the pokemon is on,getLoction that return the Point3D where the pokemon is,getType will return in which direction of the edgec need to go to eat this Pokemon,getValue,equals that equal pokemons by location,comperTo that returns which Pokemon has a greater value and function that gets pokemon and update this pokemon with the other pokemon extra fields.
 
2.CL_Agent-each agent have id,pos,speed,current edge,current node,directed weighted graph,myPokemon(the pokemon he going towards),oldPokemon(to identify
when he switch pokemon),value thats the value of all the pokemon this agent ate,calculatedNextNode the next node key this agent going to.
the functions of this calss are setCalculatedNextNode ,getCalculatedNextNode,setMyPokemon set the pokemon this agent is going towards, getMyPokemon,update that recieive jason string of an agent from the server and update this agent with values insted of creating a new one,getSrcNode return the the key of the node that the agent is on,setMoney set the value of the agent,setNextNode checks if the agent is moving right now if no return false,setCurrNode set the node of the agent,getID,getLocation return the geo location of the agent,getValue,getNextNode if the agent is moving return the node key that the agent is moving towards if its not moving return -1,getSpeed return the speed of the agent,setSpeed set the speed of the agent,get_curr_edge,getOld,setOld,  

3.Arena-the fields of this class are __gg(directed_weightet_graph),_agents(list of the agent that are on the graph),_pokemons(list of all the pokemons that on the graph).
the functions of this class are setPokemons that get list of pokemos that created from the json that the server send if this pokemon is alredy in the list of the arena just update its extra fields that i added if its not in the arenda so add it as is,setAgents that gets list of agent that created from a json that the server send if this agent is alredy in the arena just update its fields (speed value..),setGraph,getAgents return the list of the agent in the arena,getPokemons return the list of the pokemons that in the arena,getGraph,getAgents static function that gets graph and jsonString  of agents and create list of all the agents that are in the json,json2Pokemons static function thats get json string of pokemons and created list of all the  Cl_pokemons that are in string,updateEdge get pokemon and graph and update the edge of the pokemon according to its geo location,isOnEdge get geo location p and get location of src and dest nodes calculate if  p is on the edge between src and dest return true false otherwise,isOnEdge get geo location p and 2 keys of nodes and a graph return true if p is on the edge between s and d false otherwise,isOnEdge get geo location p and edge e type and directed graph g check if the type of the pokemon suitable for the edge
 if type is -1 dest needs to be smaller then src if type is 1 dest needs to be bigger then src if type is suitable calculate if  p is on the edge between src and dest,   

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