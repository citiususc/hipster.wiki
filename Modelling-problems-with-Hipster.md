Generally, there are different ways of modelling and solve problems automatically. One common way of solving problems consists in dividing the whole problem in a **discrete state space** where a solution can be represented as a sequence of **actions** that leads from a **initial state** of our problem to the **goal state** which represents the solution of our problem. For example, imagine a Sudoku and pay attention in the way in which we use to think and solve it. We start with a board with some numbers and empty tiles. This is our initial state of the sudoku problem. Each time we put a new valid number that satisfy the rules of the game, we move from the current state to a new valid state which is closer to the solution. For each state, we evaluate the possibilities we have and then we select and place a number in a tile, that is, we perform an action in the current state of the game that leads to a new state, a new configuration of the sudoku. We keep placing numbers until we reach the goal state, that is, a completely filled board.

![States for the Sudoku problem](https://raw.githubusercontent.com/pablormier/hipster/master/src/main/doc/sudoku.png?token=1433810__eyJzY29wZSI6IlJhd0Jsb2I6cGFibG9ybWllci9oaXBzdGVyL21hc3Rlci9zcmMvbWFpbi9kb2Mvc3Vkb2t1LnBuZyIsImV4cGlyZXMiOjEzOTc0ODkyMDR9--b59052dd7b3050be9064966d967f8fc724b174c2)

As you can see, we start with a initial state (board with some numbers), we apply a sequence of valid actions (a new number in the board) until we reach the goal state (the filled board). 
Most of the time, we find that there are many actions that we can select for a given state, and each action leads to a different path. Actually, there may exist multiple different sequence of actions (paths) to reach the goal, some of which are shorter than others. Therefore, we need a new concept, **Nodes**, which
encapsulate states to provide additional information such as the cost of the path, the action used to reach the current state, etc. Nodes contain also a pointer to the parent node which allow us to reconstruct the full path of the search, that is, the states and actions we used to reach the current state.

* **State**: a search problem is divided into states. The search process goes from state to state until it finds a path (a sequence of states) that leads from the initial state to the goal state. For example, a search in a maze can be modeled as a set of states, where each state is a tile of the maze that can be empty or not. The search then goes from tile to tile until it finds a path of empty tiles to escape the maze. In the case of a graph, each state is a vertex of the graph and a path between two vertices is just a sequence of vertices.
* **Action**: the actions are the possible options that can be done in a particular state. For example, in the case of the maze, if we are in a particular tile (state), we may go up, down, left or right depending on if the tiles are empty or not. Each action leads to a different tile.
* **Node**: conceptually, nodes are the structure that captures the information of the path during the search, such as the state, the cost of the path, etc. Each node has a pointer to the previous node that is used to reconstruct a path.

A more detailed and very good explanation can be found in the "Artificial Intelligence: A modern approach" book. Next, we describe these components in detail and how can be implemented with Hipster.

### Graph shortest path example
The easiest way to understand the basic concepts is working with graphs. A graph is a structure studied in Graph Theory which consists of basically a set of vertex and edges connecting them. Graphs are widely used in lot of fields to model problems. Note that although is very easy to work with graphs in Hipster, Hipster does not force you to define or adapt your search problem in terms of graphs. Instead, it uses some general functions to operate with the concepts of your problem in terms of actions, states and nodes.

Let's build a simple directed weighted graph in Hipster to illustrate how to search the shortest path between two vertices using the action state model. A [directed (weighted) graph](http://en.wikipedia.org/wiki/Directed_graph) is a graph whose edges have a direction and a weight associated with them. Consider the following example from [Wikipedia](http://en.wikipedia.org/wiki/Shortest_path_problem):

![Shortest Path Graph Example](http://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Shortest_path_with_direct_weights.svg/512px-Shortest_path_with_direct_weights.svg.png)

### Using Hipster to find the shortest path of a graph
Hipster provides the necessary "pieces" and algorithms to solve this kind of problems by searching over a set of discrete states. As we've seen so far, we have a initial state, a goal state, a set of actions that we can apply in each state, transitions between states that "move" the search applying actions to states to "transit" towards new states. 

Now, let's build with Hipster the graph of the previous example using Hipster. For this purpose, Hipster provides some simple interfaces and classes to build basic graphs. However, **Hipster is NOT a graph library**. If you need advanced features, we encourage you to use a specialized library for graphs. There are many options out there, for example [JGraphT](http://goo.gl/ynAZVS) or [JUNG](http://goo.gl/NOmCdB) are good options if you need special graph algorithms and visualization capabilities. Hipster provides an adapter to work with these graph libraries.

```java
HashBasedHipsterDirectedGraph<String,Double> graph = HashBasedHipsterDirectedGraph.create();
graph.from("A").to("B").withEdge(4.0d);
graph.from("A").to("C").withEdge(2.0d);
graph.from("B").to("C").withEdge(5.0d);
graph.from("B").to("D").withEdge(10.0d);
graph.from("C").to("E").withEdge(3.0d);
graph.from("D").to("F").withEdge(11.0d);
graph.from("E").to("D").withEdge(4.0d);
```

Once created, we can use this graph to define our search problem in terms of actions and states. To do this, we have to define the components of the search problem, which are:
* `TransitionFunction<A,S>`: it says how can we navigate from state to state (S) using actions (A). Our states in this case are the vertices of the graph, and the edges are the actions that can be applied to each state.
* `ActionFunction<A,S>`: provides a way to compute the actions that can be applied to a state to navigate to a different state. For example, there are two edges (actions) from A: one leads to vertex B and the other one to vertex C.
* `CostFunction<A,S>`: evaluates the cost of applying an action to a state to go to a new state. For example, the cost of going from A to B is 4.0.

These are the main components we need to define in order to find any shortest path in our example graph. 
Each component can be implemented by extending each interface. Note that actions and states are generic. In this example, we are considering that states are Strings and actions are edges of the graph with a value. 

```java
TransitionFunction<String,Edge> tf = new TransitionFunction<String,Edge>() {
    @override String apply(Edge action, String state){
        return graph.getTarget(action)
    }
}
```

Suppose the goal is to find the shortest path between A and F.

For example, we can reach the state D from different paths, one from A->B->D and other from A->C->E->D and other from A->B->C->E->D. Thus, we can have multiple nodes with the same state but with different information.