# Algorithm overview  
The main computational algorithm is the algorithm which links the agents to the pokemons they need to engage and decides the route for each agent.  
The final algorithm is based on multiple algorithms with different purposes.

## Initialization
When connecting to a server, we will choose the initial positions of the agents to be as close as possible to the "heaviest" pokemons (the pokemons with the highest scores.  
The agents will be placed at the beginning of the edges on which the pokemons spawned. 

## Finding the best path
when we want to calculate the distance from an agent to a pokemon we will find the shortest path from the agent to the pokemon.  
Finding the shortest path will use the _Dijkstra_ algorithm.  

Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph, which may represent, for example, road networks.  

For a given source node in the graph, the algorithm finds the shortest path between that node and every other.[7]: 196–206  It can also be used for finding the shortest paths from a single node to a single destination node by stopping the algorithm once the shortest path to the destination node has been determined. For example, if the nodes of the graph represent cities and edge path costs represent driving distances between pairs of cities connected by a direct road (for simplicity, ignore red lights, stop signs, toll roads and other obstructions), Dijkstra's algorithm can be used to find the shortest route between one city and all other cities. (from [wikipedia](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm))

## assigning pokimones
When assigning agents to pokemons we first calculate time it will take each agent to catch each pokimon.  
The time is claculated like so:  
We take the approxsimate time to end the current path (considering current speed and edges weights)  
We find the fastest route from the end of the current path to the source of the pokemon's edge  
We add the approximate time of the route to the time of the current path  
The time calculated is the approximate time the agent will catch the pokemon.  

we loop throgh the unassigned pokemons (pokemons that no agent is engaged with) and calculate the approximate time for each agent to catch it.  
The agent with the lowest time is assigned the pokemon and all the pokemon on it's edge are assigned with him as well.

