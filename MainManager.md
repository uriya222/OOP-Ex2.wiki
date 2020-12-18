# Main Manager
## what is MainManager 
this is a container that:
* connect to the game server 
* contain all the little containers (such as graph pokemon list agent hash...) for easy access

## commands
   
   ```java
MainManager();//empty constructor for integration
MainManager(int scenario); //constructor by level
MainManager(game_service game); //constructor by pointer to game
boolean startup(int level); //startup command for integration
gameInfoInterface getGameInfo(); //return the game info object
boolean addAgent(int start_node); //adding agent to the list of agent, and to the server
HashMap<Integer,AgentsInterface> getAgentList(); //return Hashmap of the agents
List<PokemonInterface> getPokemonList(); //return list with all the pokemons
String getServerGameInfo(); //return the server info
directed_weighted_graph getGraph(); //return the graph
void ConvertGeoToEdge(); //convert all location in the list of pokemons to edge data
long chooseNextEdge(int id, int next_node); //this method choose the next destination to to the agents
game_service getGame(); //return game_service object of the server
long timeToEnd(); //return time to end of the game
long lastMove(int id); //return the time of the choose next edge of the given agent
long getLast_move(); //return the time of the choose next edge of the server
void move(); //this method telling the server to make a move and update the client
long getLast_update(); //return the last update to the client by move command 
long startGame(); //start the game command to the server return the time started
long StopGame(); //stop the game
boolean isRunning(); //return if running
boolean login(long id); //send the server the id

   ```
## the idea behind
the idea is to make it easy to control the game and to get the needed information to other classes.  
so we gave the main manager the ability to connect to the server (by game_service interface),  
and the ability to store his objects for faster calculations.
