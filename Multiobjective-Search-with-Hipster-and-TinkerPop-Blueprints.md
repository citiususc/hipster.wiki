This advanced example explains how to perform a general [multiobjective search](http://en.wikipedia.org/wiki/Multi-objective_optimization) with Hipster over a property graph using the [TinkerPop Blueprints API](https://github.com/tinkerpop/blueprints). In a multiobjective problem, instead of optimizing just a single objective function, there are many objective functions that can conflict each other. The goal then is to find all possible solutions that are nondominated, i.e., there is no other feasible solution better than the current one in some objective function without worsening some of the other objective functions [1].

![Graph with two weights](images/multiobjective-graph.png)

Let's take an example using the weighted graph represented above. Note that each edge is labelled with two values `(c1, c2)` instead of just one. Thus, the cost of a path is defined as the sum of the first value of each edge and the sum of the second value of each edge in the path, and the goal is to find all optimal nondominated paths from `v1` to `v6`, minimizing both values. For example, the path `v1->v4->v6` has a cost of `(2,1)+(4,8)=(6,9)`, whereas the cost of the path `v1->v2->v6` is `(7,1)+(2,1)=(9,2)`. Which path is better? the first one has 6 for the first value, which is better than the second path, but it has 9 for the second value, which is worse than the value of 2 of the second path. Thus, both paths are nondominated with respect to each other. However, the path `v1->v4->v5->v6` has a total cost of `(6,4)`, which is better than the path with a cost of `(6,9)`. Hence, this new path dominates the previous one. Now, we are going to see how can we find all optimal nondominated paths in the graph using [TinkerPop Blueprints](https://github.com/tinkerpop/blueprints) and Hipster.

### Components of the problem

First, we need to prepare the graph of the example. We've generated and uploaded the graph for this example to GitHub Gist, so we only need a few lines to import it with Blueprints:

```java
Graph g = new TinkerGraph();
GraphMLReader.inputGraph(g, new URL("https://gist.githubusercontent.com/pablormier/5d52543b4dcae297ab14/raw/multiobjective-graph.graphml").openStream());
```
Now we need to prepare the components of our search problem. The problem can be prepared using the [ProblemBuilder](https://github.com/citiususc/hipster/blob/development/hipster-core/src/main/java/es/usc/citius/hipster/model/problem/ProblemBuilder.java) class that allows us to define step-by-step all the components we need. The general structure of this problem can be defined using the following code:

```java
Hipster.SearchProblem p =
          ProblemBuilder.create()
            .initialState(initialState)
            .defineProblemWithExplicitActions()
            .useActionFunction(actionFunction)
            .useTransitionFunction(transitionFunction)
            .useGenericCostFunction(costFunction, binaryOperation)
            .build();
```
There are four functions that we need to define to configure our search problem: `actionFunction`, `transitionFunction`, `costFunction` and `binaryOperation`.

**Action Function**: the action function returns the applicable actions of a given state. In this case, the actions are the outgoing edges of a given vertex, and the states of our problem are the vertices of the graph. For example, for `v1` there are three actions (edges) that lead to vertices `v2`, `v3` and `v4`. In order to implement the function, we have to implement the interface `ActionFunction` which has a method `actionsFor` that computes the possible actions for a concrete state of the search:

```java
ActionFunction<Edge,Vertex> actionFunction =
                new ActionFunction<Edge, Vertex>() {
                    @Override
                    public Iterable<Edge> actionsFor(Vertex state) {
                        // Return the outgoing edges of the given state (vertex)
                        return state.getEdges(Direction.OUT);
                    }
                };
```
**Transition Function**: this function computes the result of applying an action to a state to obtain a new successor state. The transition function, together with the action function, define how the graph is traversed. In this case, the transition function does not need to compute anything; it just returns the destination vertex of the edge, that is, given an action (edge x->y) and a state (x) returns (y). Here is the implementation:

```java
ActionStateTransitionFunction<Edge, Vertex> transitionFunction = 
                new ActionStateTransitionFunction<Edge, Vertex>() {
                    @Override
                    public Vertex apply(Edge action, Vertex state) {
                        return action.getVertex(Direction.IN);
                    }
                };
```
We have the components that define the way we *traverse* our problem, but we still need the components to compute, compare and aggregate costs. In order to represent our weighted edges with two values, we define a class `Cost` with two numbers:

```java
class Cost implements Comparable<Cost> {
        private double c1;
        private double c2;

        public Cost(double c1, double c2) {
            this.c1 = c1;
            this.c2 = c2;
        }

        @Override
        public String toString() {
            return "Cost{" +
                    "c1=" + c1 +
                    ", c2=" + c2 +
                    '}';
        }

        @Override
        public int compareTo(Cost o) {

            // this cost dominates 'o'
            if (c1 <= o.c1 && c2 <= o.c2){
                if (c1 < o.c1 || c2 < o.c2){
                    return -1;
                }
            // 'o' dominates this cost
            } else if (o.c1 <= c1 && o.c2 <= o.c2){
                if (o.c1 < c1 || o.c2 < c2){
                    return 1;
                }
            }
            // this cost and 'o' are nondominated
            return 0;
        }

        @Override
        public boolean equals(Object o) { /* autogenerated */ }

        @Override
        public int hashCode() { /* autogenerated */ }
    }
```
So far so good. Now we can define costs, but we still need the components to evaluate a cost of an edge and to aggregate the costs. Since we are working with custom costs, we use the method `useGenericCostFunction` of the `ProblemBuilder` instead of the `useCostFunction` that assumes simple double values. The method `useGenericCostFunction` expects a function an implementation of a `CostFunction` that evaluates actions, and a `BinaryOperation` that defines how we aggregate costs. 

Let's start with the **CostFunction** implementation:

```java
    CostFunction<Edge, Vertex, Cost> costFunction = 
            new CostFunction<Edge, Vertex, Cost>() {
                @Override
                public Cost evaluate(Transition<Edge, Vertex> transition) {
                    Double cost1 = Double.valueOf(transition.getAction().getProperty("c1").toString());
                    Double cost2 = Double.valueOf(transition.getAction().getProperty("c2").toString());
                    return new Cost(cost1, cost2);
                }
            };
```
The cost function takes a transition (action->state) and evaluates and returns the cost of the transition. The good thing is that the graph we've loaded at the beginning of the tutorial has two properties for each edge, namely `c1` and `c2`, with the values of each part of the cost. Thus, we only need to build a `Cost` instance by parsing these properties and return the cost.

Finally, we have to define how can we work with our custom costs. From one side, we need to define how can we add two costs, so `(1,3)+(2,3)=(3,6)`. But we also define the identity element for the operation, which in this case is `(0,0)`, and the maximum value of our costs, which is `(Double.POSITIVE_INFINITY, Double.POSITIVE_INFINITY)`.

The binary function `f` computes the aggregation of the costs:
```java
BinaryFunction<Cost> f = new BinaryFunction<Cost>() {
    @Override
    public Cost apply(Cost a, Cost b) {
        return new Cost(a.c1 + b.c1, a.c2 + b.c2);
    }
};
```
The identity element:
```java
Cost identity = new Cost(0d, 0d);
```
And the maximum value:
```java
Cost max = new Cost(Double.POSITIVE_INFINITY, Double.POSITIVE_INFINITY);
```
With these three elements, we can finally build our **BinaryOperation**:
```java
BinaryOperation<Cost> bf = new BinaryOperation<Cost>(f, identity, max);
```

That's all. We can now complete the definition of our search problem and solve it using an implementation of a multiobjective shortest path label setting algorithm (`MultiobjectiveLS` algorithm) [2] [3] :

```java
Hipster.SearchProblem p =
          ProblemBuilder.create()
            .initialState(g.getVertex("v1"))
            .defineProblemWithExplicitActions()
            .useActionFunction(actionFunction)
            .useTransitionFunction(transitionFunction)
            .useGenericCostFunction(costFunction, binaryOperation)
            .build();

System.out.println(Hipster.createMultiobjectiveLS(p).search(g.getVertex("v6")));
```
And here is the output:

```
Total solutions: 2
Total time: 32,47 ms
Total number of iterations: 8
+ Solution 1: 
 - States: 
	[v[v1], v[v4], v[v5], v[v6]]
 - Actions: 
	[e[e3][v1-(2, 1)->v4], e[e7][v4-(3, 2)->v5], e[e9][v5-(1, 1)->v6]]
 - Search information: 
	WeightedNode{state=v[v6], cost=Cost{c1=6.0, c2=4.0}, estimation=Cost{c1=0.0, c2=0.0}, score=Cost{c1=6.0, c2=4.0}}
+ Solution 2: 
 - States: 
	[v[v1], v[v2], v[v6]]
 - Actions: 
	[e[e1][v1-(7, 1)->v2], e[e5][v2-(2, 1)->v6]]
 - Search information: 
	WeightedNode{state=v[v6], cost=Cost{c1=9.0, c2=2.0}, estimation=Cost{c1=0.0, c2=0.0}, score=Cost{c1=9.0, c2=2.0}}

```
As you can see, there are two optimal nondominated paths in the graph, one with a total cost of `(6,4)` and the other one with a cost of `(9,2)`.

### Conclusions
This tutorial shows an example of how to search optimal multiobjective shortest paths in a graph using Hipster with the TinkerPop Blueprints API. The good thing about using Blueprints is that this example can be also used with any kind of graph databases that supports the Blueprints API, such as [Titan DB](https://github.com/thinkaurelius/titan/wiki/Blueprints-Interface) or [Neo4j](https://github.com/tinkerpop/blueprints/wiki/Neo4j-Implementation). 
However, multiobjective search problems are in general hard to solve and there can exist an exponential number of nondominated paths even in small-sized graphs. Thus, in many cases, faster sub-optimal local search strategies are generally a better approach to solve these kind of problems.

This example is included in the `hipster-examples` module. [Check it out](https://github.com/citiususc/hipster/blob/development/hipster-examples/src/main/java/es/usc/citius/hipster/examples/BlueprintsGraphMultiobjectiveSearch.java).

1. Ehrgott, Matthias. *Multicriteria optimization*. Vol. 2. Berlin: Springer, 2005.
2. Martins, Ernesto Queiros Vieira. "On a multicriteria shortest path problem." *European Journal of Operational Research* 16.2 (1984): 236-245.
3. Martins, Ernesto de Queros Vieira, and J. L. E. Santos. "The labelling algorithm for the multiobjective shortest path problem". *Departamento de Matematica, Universidade de Coimbra, Portugal, Tech. Rep. TR-99/005* (1999).



