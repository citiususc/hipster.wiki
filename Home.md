<br/>

![Hipster](https://github.com/pablormier/hipster/raw/development/src/main/doclava/custom/assets/hipster-template/assets/images/header-logo.png)

Hipster is a heuristic java search library that allows you to implement and solve search problems with ease. It provides reusable implementations of well-known AI search algorithms to solve a wide variety of problems in Java.

### How to use Hipster

The easiest way to start coding with Hipster is using maven to configure a new project with the Hipster dependencies. Just paste the following snippet in the main pom.xml:

##### Stable releases

Hipster is still under active development and the API is subject to changes. Meanwhile, you can start playing with the latest development snapshot.

##### Snapshots (latest development build)

````xml
    <repositories>
        <repository>
            <id>snapshots</id>
            <name>CITIUS Snapshots</name>
            <url>http://tec.citius.usc.es/nexus/content/repositories/snapshots/</url>
        </repository>
    </repositories>

    <dependencies>
       ...
       <dependency>
          <groupId>es.usc.citius.lab</groupId>
          <artifactId>hipster-all</artifactId>
          <version>0.0.1-SNAPSHOT</version>
       </dependency>
    </dependencies>
````

Alternatively, you can download the latest jar library here:

### Quick Example

Here is a quick example of how to search a shortest path in a graph with Dijkstra's algorithm:

```java
// Create a simple weighted directed graph with Hipster
HipsterDirectedGraph<String,WeightedEdge> graph =
   GraphBuilder.<String,WeightedEdge>newDirectedGraph()
     .from("A").to("B").withEdge(WeightedEdge.create(4.0d))
     .from("A").to("C").withEdge(WeightedEdge.create(2.0d))
     .from("B").to("C").withEdge(WeightedEdge.create(5.0d))
     .from("B").to("D").withEdge(WeightedEdge.create(10.0d))
     .from("C").to("E").withEdge(WeightedEdge.create(3.0d))
     .from("D").to("F").withEdge(WeightedEdge.create(11.0d))
     .from("E").to("D").withEdge(WeightedEdge.create(4.0d));

// Search the shortest path with Dijkstra's algorithm and print the result
System.out.println(Hipster.createDijkstra(GraphProblem.from("A").to("B").in(graph)).search());
```
But that's not all!. Hipster comes with different problem examples that illustrate how Hipster can be used to solve a wide variety of problems such as the eight puzzle problem, N-Queens problem, etc.

### What's next?

If you want to learn how to solve a problem by searching with Hipster, check the wiki to [learn the basics](https://github.com/pablormier/hipster/wiki/Solving-problems-with-Hipster) and the JavaDoc documentation. There are also a few implemented examples here.