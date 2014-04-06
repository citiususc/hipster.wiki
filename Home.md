<br/>

![Hipster](https://github.com/pablormier/hipster/raw/development/src/main/doclava/custom/assets/hipster-template/assets/images/header-logo.png)

Hipster is a heuristic java search library that allows you to implement and solve search problems with ease. It provides reusable implementations of well-known AI search algorithms to solve a wide variety of problems in Java.

### How to use Hipster

The easiest way to start coding with Hipster is using maven to configure a new project with the Hipster dependencies. Just paste the following snippet in the main pom.xml:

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

### Basic usage

Hipster comes with different problem examples that illustrate how Hipster can be used to define a search problem. These problems are a basic Shortest Path Graph search problem, the Maze problem, the Eight Puzzle problem and the N-Queens problem.
