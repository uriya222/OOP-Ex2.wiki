# agent algorithms for catching pokemons
## what is area algorithms (Area_Algo)
 a private method that fits only for scenarios 11,20,23 and doing the following:
1.  choose the best start position of any agent-by calculating a lot of variables.
2.  start the game with Area_Algo

### the main idea of Area_Algo:

   first of all its dividing the graph to 3 different areas and allocate each area to a different agent.  
   the stages for this algo per agent:  
   1. choose pokemon inside your zone  
   2. find the shortest path between the agent and the source node of the pokemon  
   3. go there(if he is already there skip on this stage)  
   4. go to the node destination of the pokemon wheres you eat it  
   5. go back to stage 1  

## what is dijkstra algorithms (diacstra_algo)
a private method that fits the rest of the scenarios(but could be used at all levels), and doing the following:
1. choose the best start pos of any agent-by calculating a lot of variables.
2. start the game with diacstra_Algo

### the main idea of diacstra_Algo:
   the stages for this algo per agent:
   1. choose pokemon that have been not chosen yet
   2. find the shortest path between the agent and the source of the pokemon
   3. go there(if he is already there skip on this stage)
   4. go to the destination of the pokemon wheres you eat it
   5. go back to stage 1

`note: both algoritmns match pokemon to agent wisely (each agent get a different pokemon)`

## how to use
use `area_algo(MainManager main)` to start the area algo  
use `diacstra_algo(MainManager main)` to start the dijkstra algo  
use `random_algo(MainManager main)` to start the random algo  
all of the pass a pointer to MainManager 