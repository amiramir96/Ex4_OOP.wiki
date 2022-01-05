## the diff game of this programme
1. MainProcess <br>
2. GUI drawer <br>
3. Executers <br>

#### MainProcess thread
the main file, which runs the algorithm that decides how to allocate pokemon to agent. <br>
this thread is sync with the Client class which always in contact with the server. <br>

#### GUI drawer
repaint the window game more than 30 times in seconds( a.k.a - 30 fps), so the user will have the feelings of "smooth picture". <br>
this class is Syncronized with the client <br>

#### Executers 
the MainProcess create in the start of the game, list of Executers with the size of the agents ingame (1~4 always). <br>
each of this executers is implementing Runnable, and for each Executer, the MainProcess - opens a thread. <br>
the Executer class is completly disjoint from the Agent class, and its details, its gets from MainProcess inputs and GameData fields. <br>
the Executer thread is running for very short time with every "Run()" command since its "Run()" function is only an IF command that take a decision whether to send or not to the server a command for the next edge of its own Agent. <br>
<br>
in practice: every 100 milisecond, each of the Executers threads is switching to run, and then the MainProcess is waiting for JOIN of all of them.<br>
this mechanic helps for two major principles:<br>
1. consistency of the algorithm (for each agent "sendNextEdge" command is sending every Constanct time, minimal is once every 100ms)<br>
2. move command is sending for every 100ms, and there is no "too many"-sendNextEdge command, not overFlow because the Executers managing it for ea Agent List of tasks <br>

