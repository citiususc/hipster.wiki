Generally, there are different ways of modelling and solve problems automatically. One common way of solving problems consists in dividing the whole problem in a **discrete state space** where a solution can be represented as a sequence of **actions** that leads from a **initial state** of our problem to the **goal state** which represents the solution of our problem. For example, imagine a Sudoku and pay attention in the way in which we use to think and solve it. We start with a board with some numbers and empty tiles. This is our initial state of the sudoku problem. Each time we put a new valid number that satisfy the rules of the game, we move from the current state to a new valid state which is closer to the solution. For each state, we evaluate the possibilities we have and then we select and place a number in a tile, that is, we perform an action in the current state of the game that leads to a new state, a new configuration of the sudoku. We keep placing numbers until we reach the goal state, that is, a completely filled board.

![States for the Sudoku problem](https://raw.githubusercontent.com/pablormier/hipster/master/src/main/doc/sudoku.png?token=1433810__eyJzY29wZSI6IlJhd0Jsb2I6cGFibG9ybWllci9oaXBzdGVyL21hc3Rlci9zcmMvbWFpbi9kb2Mvc3Vkb2t1LnBuZyIsImV4cGlyZXMiOjEzOTc0ODkyMDR9--b59052dd7b3050be9064966d967f8fc724b174c2)

As you can see, we start with a initial state (board with some numbers), we apply a sequence of valid actions (a new number in the board) until we reach the goal state (the filled board). In general, we can define a state space search problem using these components:

* **States**: a search problem is divided into states. The search process goes from state to state until it finds a path (a sequence of states) that leads from the initial state to the goal state. For example, a search in a maze can be modeled as a set of states, where each state is a tile of the maze that can be empty or not. The search then goes from tile to tile until it finds a path of empty tiles to escape the maze. In the case of a graph, each state is a vertex of the graph and a path between two vertices is just a sequence of vertices.
  * **Initial state**: the state where the search starts in.
  * **Goal state**: the state that represents the goal configuration of the problem we are trying to solve.

* **Actions**: the actions are the possible options that can be done in a particular state. For example, in the case of the sudoku, each action is the number and the place where we can put a possible valid number.

* **Transition model**: it models how to navigate through states, that is, the effects of applying an action to a particular state.

A more detailed and very good explanation can be found in the "Artificial Intelligence: A modern approach" book. Next, we describe these components in detail and how can be implemented with Hipster.

### Graph shortest path example
The easiest way to understand the basic concepts is working with graphs. A graph is a structure studied in Graph Theory which consists of basically a set of vertex and edges connecting them. Graphs are widely used in lot of fields to model problems. Note that although is very easy to work with graphs in Hipster, Hipster does not force you to define or adapt your search problem in terms of graphs. Instead, it uses some general functions to operate with the concepts of your problem in terms of actions, states and nodes.

Let's build a simple directed weighted graph in Hipster to illustrate how to search the shortest path between two vertices using the action state model. A [directed (weighted) graph](http://en.wikipedia.org/wiki/Directed_graph) is a graph whose edges have a direction and a weight associated with them. Consider the following example from [Wikipedia](http://en.wikipedia.org/wiki/Shortest_path_problem):

![Shortest Path Graph Example](http://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Shortest_path_with_direct_weights.svg/512px-Shortest_path_with_direct_weights.svg.png)

Suppose the goal is to find the shortest path between A and F. As you can see, there are different paths to reach F, namely: 1) `A->B->D->F`, 2) `A->C->E->D->F` and 3) `A->B->C->E->D->F`. Each path has a different cost. For example, the cost of the first path is `4 + 10 + 11 = 25`, the second path `2 + 3 + 4 + 11 = 20` and the third path `4 + 5 + 3 + 4 + 11 = 27`. Thus, the shortest path is the second one with a cost of 20.

Let's see how to solve this problem  with Hipster. Hipster provides a way to build simple graphs through the `HipsterGraphBuilder` class. However, **Hipster is NOT a graph library**. If you need advanced features, we encourage you to use a specialized library for graphs. There are many options out there, for example [JGraphT](http://goo.gl/ynAZVS) or [JUNG](http://goo.gl/NOmCdB) are good options if you need special graph algorithms and visualization capabilities. Hipster provides an adapter to work with these graph libraries.

```java
HipsterGraphBuilder.MutableHashBasedDirectedGraph<String, WeightedEdge<Double>> graph =
                HipsterGraphBuilder.newHashBasedDirectedGraph();

        graph.from("A").to("B").withEdge(WeightedEdge.create(4.0d))
             .from("A").to("C").withEdge(WeightedEdge.create(2.0d))
             .from("B").to("C").withEdge(WeightedEdge.create(5.0d))
             .from("B").to("D").withEdge(WeightedEdge.create(10.0d))
             .from("C").to("E").withEdge(WeightedEdge.create(3.0d))
             .from("D").to("F").withEdge(WeightedEdge.create(11.0d))
             .from("E").to("D").withEdge(WeightedEdge.create(4.0d));
```

Once created, we can use this graph to define our search problem in terms of actions and states:

* `ActionStateTransitionFunction<A,S>`: it says how can we navigate from state to state (S) using actions (A). Our states in this case are the vertices of the graph, and the edges are the actions that can be applied to each state.
* `ActionFunction<A,S>`: provides a way to compute the actions that can be applied to a state to navigate to a different state. For example, there are two edges (actions) from A: one leads to vertex B and the other one to vertex C.
* `CostFunction<A,S>`: evaluates the cost of applying an action to a state to go to a new state. For example, the cost of going from A to B is 4.0. Note that since actions are generic, in most cases you can define an action with the associated cost and therefore `CostFunction` only has to return the associated value of the action.

These are the main components we need to define in order to find any shortest path in our example graph. 
Each component can be implemented by extending each interface. Note that actions and states are generic. In this example, we are considering that states are Strings and actions are the edges of the graph, in this case WeightedEdges which hold a double value.

The `ActionStateTransitionFunction` implementation would look like this:

```java
ActionStateTransitionFunction<WeightedEdge,String,> tf = 
    new ActionStateTransitionFunction<WeightedEdge,String,>() {
        @override String apply(WeightedEdge action, String state){
            return graph.vertexConnectedTo(state, action);
        }
}
```

Now, we define the `ActionFunction` that lists all the possible actions for a given state. In this case, listing all the edges connected to a vertex:

```java
ActionFunction<WeightedEdge,String> af = new ActionFunction<WeightedEdge,String>() {
    @override Set<WeightedEdge> actionsFor(String state){
        return graph.outgoingEdgesFrom(state);
    }
}
```

Finally, since we are using WeightedEdges with the cost, the `CostFunction` is trivial:
```java
CostFunction<WeightedEdge,String,Double> cf = new CostFunction<WeightedEdge,String,Double>() {
    @override Double evaluate(ActionState<WeightedEdge,String> actionState){
        // Just get the value of the edge
        return actionState.getAction().getValue();
    }
}
```

That's it. Now, we can create a Hipster Problem with these elements and apply an algorithm to find the shortest path:

```java
InformedSearchProblem<WeightedEdge,String> p = Problem.create()
                              .withActions(WeightedEdge.class)
                              .withStates(String.class)
                              .setActionFunction(af)
                              .setTransitionFunction(tf)
                              .setCostFunction(cf)
                              .build();
// Search the shortest path with Dijkstra's algorithm and print it
System.out.println(Hipster.createDijkstra(p).search());
```

As you've seen, there may exist multiple different sequence of actions (paths) to reach the goal, some of which are shorter than others. Hipster uses different types of **Nodes** to handle the different paths during the search. Conceptually, nodes are the structure that captures the information of the path by decorating the states with additional information such as the cost of the path, the action used to reach the current state, etc. Nodes contain also a pointer to the parent node which allow us to reconstruct the full path of the search, that is, the states and actions we used to reach the current state.