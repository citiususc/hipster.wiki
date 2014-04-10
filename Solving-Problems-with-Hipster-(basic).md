Generally, there are different ways of modeling and solve problems automatically. One common way of solving problems consists in dividing the whole problem in a **discrete state space** where a solution can be represented as a sequence of **actions** that leads from a **initial state** of our problem to the **goal state** which represents the solution of our problem. For example, imagine a Sudoku and pay attention in the way in which we use to think and solve it. We start with a board with some numbers and empty tiles. This is our initial state of the sudoku problem. Each time we put a new valid number that satisfy the rules of the game, we move from the current state to a new valid state which is closer to the solution. For each state, we evaluate the possibilities we have and then we select and place a number in a tile, that is, we perform an action in the current state of the game that leads to a new state, a new configuration of the sudoku. We keep placing numbers until we reach the goal state, that is, a completely filled board.

![States for the Sudoku problem](https://raw.githubusercontent.com/pablormier/hipster/master/src/main/doc/sudoku.png?token=1433810__eyJzY29wZSI6IlJhd0Jsb2I6cGFibG9ybWllci9oaXBzdGVyL21hc3Rlci9zcmMvbWFpbi9kb2Mvc3Vkb2t1LnBuZyIsImV4cGlyZXMiOjEzOTc0ODkyMDR9--b59052dd7b3050be9064966d967f8fc724b174c2)

As you can see, we start with a initial state (board with some numbers), we apply a sequence of valid actions (a new number in the board) until we reach the goal state (the filled board). In general, we can define a state space search problem using these components:

* **States**: a search problem is divided into states. The search process goes from state to state until it finds a path (a sequence of states) that leads from the initial state to the goal state. For example, a search in a maze can be modeled as a set of states, where each state is a tile of the maze that can be empty or not. The search then goes from tile to tile until it finds a path of empty tiles to escape the maze. In the case of a graph, each state is a vertex of the graph and a path between two vertices is just a sequence of vertices.
  * **Initial state**: the state where the search starts in.
  * **Goal state**: the state that represents the goal configuration of the problem we are trying to solve.

* **Actions**: the actions are the possible options that can be done in a particular state. For example, in the case of the sudoku, each action is the number and the place where we can put a possible valid number.

* **Transition model**: it models how to navigate through states, that is, the effects of applying an action to a particular state to obtain a **successor** state.

A more detailed and very good explanation can be found in the _"Artificial Intelligence: A modern approach"_ book.

### Graph shortest path example
The easiest way to understand the basic concepts is working with graphs. A graph is a structure studied in Graph Theory which consists of basically a set of vertex and edges connecting them. Graphs are widely used in lot of fields to model problems. Note that although is very easy to work with graphs in Hipster, Hipster does not force you to define or adapt your search problem in terms of graphs. Instead, it uses some general functions to operate with the concepts of your problem in terms of actions, states and nodes.

Let's build a simple directed weighted graph in Hipster to illustrate how to search the shortest path between two vertices using the action state model. A [directed (weighted) graph](http://en.wikipedia.org/wiki/Directed_graph) is a graph whose edges have a direction and a weight associated with them. Consider the following example from [Wikipedia](http://en.wikipedia.org/wiki/Shortest_path_problem):

![Shortest Path Graph Example](http://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Shortest_path_with_direct_weights.svg/512px-Shortest_path_with_direct_weights.svg.png)

Suppose the goal is to find the shortest path between A and F. As you can see, there are different paths to reach F, namely: 1) `A->B->D->F`, 2) `A->C->E->D->F` and 3) `A->B->C->E->D->F`. Each path has a different cost. For example, the cost of the first path is `4 + 10 + 11 = 25`, the second path `2 + 3 + 4 + 11 = 20` and the third path `4 + 5 + 3 + 4 + 11 = 27`. Thus, the shortest path is the second one with a cost of 20.

Let's see how to solve this problem  with Hipster. Hipster provides a way to build simple graphs through the `GraphBuilder` class. However, **Hipster is NOT a graph library**. If you need advanced features, we encourage you to use a specialized library for graphs. There are many options out there, for example [JGraphT](http://goo.gl/ynAZVS) or [JUNG](http://goo.gl/NOmCdB) are good options if you need special graph algorithms and visualization capabilities. Hipster provides an adapter to work with these graph libraries.

```java
HipsterDirectedGraph<String,WeightedEdge> graph =
   GraphBuilder.<String,WeightedEdge>newDirectedGraph()
     .from("A").to("B").withEdge(WeightedEdge.create(4.0d))
     .from("A").to("C").withEdge(WeightedEdge.create(2.0d))
     .from("B").to("C").withEdge(WeightedEdge.create(5.0d))
     .from("B").to("D").withEdge(WeightedEdge.create(10.0d))
     .from("C").to("E").withEdge(WeightedEdge.create(3.0d))
     .from("D").to("F").withEdge(WeightedEdge.create(11.0d))
     .from("E").to("D").withEdge(WeightedEdge.create(4.0d));
```

Once created, we can use this graph to define our search problem in terms of actions and states:

* `TransitionFunction<A,S>`: it says how can we navigate from state to state (S) using actions (A). Our states in this case are the vertices of the graph, and the edges are the actions that can be applied to each state.
* `CostFunction<A,S,C>`: evaluates the cost (C) of applying an action (A) to a state (S) to go to a new state. For example, the cost of going from A to B is 4.0. Note that since actions are generic, in most cases you can define an action with the associated cost and therefore `CostFunction` only has to return the associated value of the action. As you can see, costs are generic too. However, most of the time you don't
need to work with special costs, just with doubles. For example, to facilitate the creation of search
problems, `ProblemBuilder` component assumes that costs are Double, so you have to provide a 
`CostFunction<A,S,Double>`.

These are the main components we need to define in order to find any shortest path in our example graph. 
Each component can be implemented by extending each interface. Note that actions and states are generic. In this example, we are considering that states are Strings and actions are the edges of the graph, in this case WeightedEdges which hold a double value.

The `TransitionFunction` implementation would look like this:

```java
TransitionFunction<WeightedEdge,String> tf = new TransitionFunction<WeightedEdge, String>() {
        @Override Iterable<Transition<WeightedEdge, String>> transitionsFrom(String sourceState) {
            // Generate a set of successors
            Set<Transition<WeightedEdge, String>> succ = new HashSet<Transition<WeightedEdge, String>>();
            for (WeightedEdge edge : graph.outgoingEdgesFrom(sourceState)) {
                succ.add(Transition.create(edge, graph.targetVertexOf(edge)));
            }
            return succ;
        }
    }
```
As you can see, the transition function returns an iterable of `Transitions` that contain the action (`WeightedEdge`) applied and the new successor state (a String vertex) for a given state. To compute the successors, we just need to check the outgoing edges connected with the current state (these are our actions) and get the vertex connected on the other side of the edge (which represents the successor state).
For example, if we call `tf.transitionsFrom("C")` it will return a set with one `Transition`, where 
the action is the `WeightedEdge` with the value 3.0 and the state is "E".

![Transition example from C to E](https://raw.githubusercontent.com/pablormier/hipster/master/src/main/doc/transition-example.png?token=1433810__eyJzY29wZSI6IlJhd0Jsb2I6cGFibG9ybWllci9oaXBzdGVyL21hc3Rlci9zcmMvbWFpbi9kb2MvdHJhbnNpdGlvbi1leGFtcGxlLnBuZyIsImV4cGlyZXMiOjEzOTc1ODAxMzN9--7ff03ddc5942e69998efeefe54cbc817dd463346)

We also need a function to evaluate a transition. Since we are using WeightedEdges with the cost, the `CostFunction` is trivial:

```java
CostFunction<WeightedEdge,String,Double> cf = new CostFunction<WeightedEdge,String,Double>() {
    @Override Double evaluate(Transition<WeightedEdge,String> t){
        // Just get the value of the edge
        return t.getAction().getValue();
    }
}
```
That's it. Now, we can create a Hipster Problem with these elements and apply an algorithm to find the shortest path:

```java
InformedSearchProblem<WeightedEdge,String> p =
  ProblemBuilder.create()
      .initialState("A")
      .goalState("F")
      .defineProblemWithExplicitActions()
	     .useTransitionFunction(tf)
	     .useCostFunction(cf)
	     .build();

// Search the shortest path with Dijkstra's algorithm and print it
System.out.println(Hipster.createDijkstra(p).search());
```
`output: Search Result {Search time=536.2 μs, total iterations=7, solution=[A, C, E, D, F]}`

This is not the only way to model a problem in Hipster. Hipster provides different degrees of abstraction so you can implement your problem at different levels. For example, some problems can be described easily using actions and states whereas in other problems actions are implicit and you just want to implement a function that goes directly from state to other states without worrying about actions. **You can read more about modeling problems [here](https://github.com/pablormier/hipster/wiki/Components-for-building-a-problem-(basic)).**