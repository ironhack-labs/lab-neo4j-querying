![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Lab | Neo4j: Querying the Movies Dataset

### **Setup**

1.  **Load the dataset** (if not preloaded):

    -   Ensure you have `Movie`, `Person`, `Genre`, and relationships like `ACTED_IN`, `DIRECTED`, etc.
    -   Use `:play movies` in Neo4j Browser to load the sample dataset if needed.

## Exercises

### 1. Basic Node Retrieval

**Task**: List all movies released in the year **1999**. <br>
**Goal**: Practice filtering node properties.

MATCH (m:Movie)
WHERE m.released = 1999 
RETURN m.title AS Movie, m.released AS Year
ORDER BY m.title


### 2. Find a Person by Name

**Task**: Retrieve details for the person named **Keanu Reeves**. <br>
**Goal**: Query nodes by exact property match.

MATCH (p:Person)
WHERE p.name = "Keanu Reeves"
RETURN p.name AS Name, p.born AS Born

### 3. Find Actors in a Movie

**Task**: List all actors who acted in **The Matrix**. <br>
**Goal**: Traverse relationships from a movie to actors.

MATCH (m:Movie {title: "The Matrix"})<-[:ACTED_IN]-(a:Person)
RETURN a.name AS Actor


### 4. Directors of a Movie

**Task**: Find the director(s) of **The Matrix Revolutions**. <br>
**Goal**: Filter relationships by type (`DIRECTED`).

MATCH (m:Movie {title: "The Matrix Revolutions"})<-[:DIRECTED]-(d:Person)
RETURN d.name AS Director


### 5. Movies by Genre and Year

**Task**: Find all **Action** movies released after **2000**. <br>
**Goal**: Combine relationship traversal and property filtering.

MATCH (m:Movie)-[:GENRE]->(g:Genre {name: "Action"})
WHERE m.released > 2000
RETURN m.title AS Movie, m.released AS Year

### 6. Co-Actors of an Actor

**Task**: Find all actors who worked with **Tom Hanks** in any movie. <br>
**Goal**: Use variable-length patterns and deduplication (`DISTINCT`).

MATCH (a:Person {name: "Tom Hanks"})-[:ACTED_IN]->(:Movie)<-[:ACTED_IN]-(coActor:Person)
RETURN DISTINCT coActor.name AS CoActor


### 7. Movies with Multiple Relationships

**Task**: Find all people who either acted in or directed **Cloud Atlas**. <br>
**Goal**: Filter relationship types dynamically.

MATCH (m:Movie {title: "Cloud Atlas"})<-[:ACTED_IN|DIRECTED]-(p:Person)
RETURN p.name AS Person, type(r) AS Relationship


### 8. Shortest Path Between Actors

**Task**: Find the shortest path between **Tom Hanks** and **Meg Ryan** through co-acting. <br>
**Goal**: Use `shortestPath` and variable-length relationships.

MATCH (a:Person {name: "Tom Hanks"}), (b:Person {name: "Meg Ryan"}),
      p = shortestPath((a)-[:ACTED_IN*]-(b))
RETURN p AS Path, 
       [node IN nodes(p) | node.name] AS Actors


### 9. Aggregation with HAVING

**Task**: List actors who have acted in **at least 3 movies**. <br>
**Goal**: Use `WITH` and `HAVING`-like filtering.

MATCH (a:Person)-[:ACTED_IN]->(m:Movie)
WITH a, COUNT(m) AS movieCount
WHERE movieCount >= 3
RETURN a.name AS Actor, movieCount AS Movies
ORDER BY movieCount DESC

### 10. Complex Graph Pattern (Advanced)

**Task**: Find all directors who also acted in their own movies. <br>
**Goal**: Combine multiple relationships on the same node.

MATCH (d:Person)-[:DIRECTED]->(m:Movie)<-[:ACTED_IN]-(d)
RETURN d.name AS Director, m.title AS Movie

<!-- ### Bonus Challenge

Create a **recommendation query** that suggests movies based on shared genres and frequent collaborators of a user’s favorite actor (e.g., **Keanu Reeves**). -->

**Tips:**

-   Use `PROFILE` to analyze query performance.
-   Visualize results in Neo4j Browser for graph patterns.
-   Experiment with `OPTIONAL MATCH` for partial matches.
