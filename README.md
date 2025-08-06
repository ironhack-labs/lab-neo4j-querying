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
<!-- MATCH (m:Movie)
WHERE m.released = 1999
RETURN m.title AS Movie, m.released AS Year
ORDER BY m.title -->
<!-- 
this is a cool query! --> -->
<!-- MATCH (m:Movie)-[r]-(p:Person)
WHERE m.released = 1999
RETURN m.title AS Movie, m.released AS Year, type(r) AS Relationship, p.name AS Person
ORDER BY m.title -->


### 2. Find a Person by Name

**Task**: Retrieve details for the person named **Keanu Reeves**. <br>
**Goal**: Query nodes by exact property match.
<!-- MATCH (keanu:Person {name: 'Keanu Reeves'})-[r]-(related)
RETURN 
  type(r) AS RelationshipType,
  startNode(r).name = 'Keanu Reeves' AS IsOutgoing,
  related:Movie AS IsMovie,
  CASE 
    WHEN related:Movie THEN related.title
    ELSE related.name
  END AS RelatedEntity -->

### 3. Find Actors in a Movie

**Task**: List all actors who acted in **The Matrix**. <br>
**Goal**: Traverse relationships from a movie to actors.
<!-- MATCH (movie:Movie {title: 'The Matrix'})<-[:ACTED_IN]-(actor:Person)
RETURN 
  movie.title AS Movie, 
  movie.released AS Year, 
  actor.name AS Actor, 
  actor.born AS BirthYear
ORDER BY actor.name -->

<!-- this is a cool query! --> -->
<!-- MATCH (movie:Movie {title: 'The Matrix'})<-[:ACTED_IN]-(actor:Person)
OPTIONAL MATCH (actor)-[r]->(related)
WHERE type(r) <> 'ACTED_IN' OR related <> movie
RETURN 
  actor.name AS Actor,
  type(r) AS RelationshipType,
  CASE 
    WHEN related:Movie THEN related.title
    WHEN related:Person THEN related.name
    ELSE labels(related)[0]
  END AS RelatedEntity
ORDER BY actor.name, RelationshipType -->

### 4. Directors of a Movie

**Task**: Find the director(s) of **The Matrix Revolutions**. <br>
**Goal**: Filter relationships by type (`DIRECTED`).
<!-- MATCH (director:Person)-[:DIRECTED]->(movie:Movie {title: 'The Matrix Revolutions'})
RETURN 
  director.name AS Director,
  director.born AS BirthYear,
  movie.released AS ReleaseYear,
  movie.tagline AS Tagline -->
<!-- 
this is a cool query! -->

  <!-- MATCH (director:Person)-[:DIRECTED]->(movie:Movie {title: 'The Matrix Revolutions'})
MATCH (director)-[:DIRECTED]->(otherMovies:Movie)
RETURN 
  director.name AS Director,
  otherMovies.title AS OtherDirectedMovies,
  otherMovies.released AS Year
ORDER BY Year -->

### 5. Movies by Genre and Year

**Task**: Find all **Action** movies released after **2000**. <br>
**Goal**: Combine relationship traversal and property filtering.
<!-- no genre column -->


### 6. Co-Actors of an Actor

**Task**: Find all actors who worked with **Tom Hanks** in any movie. <br>
**Goal**: Use variable-length patterns and deduplication (`DISTINCT`).
<!-- MATCH (tom:Person {name: 'Tom Hanks'})-[:ACTED_IN]->(movie:Movie)<-[:ACTED_IN]-(coActor:Person)
WHERE coActor <> tom
RETURN movie.title AS Movie, 
       movie.released AS Year,
       collect(coActor.name) AS CoActors
ORDER BY movie.released -->

### 7. Movies with Multiple Relationships

**Task**: Find all people who either acted in or directed **Cloud Atlas**. <br>
**Goal**: Filter relationship types dynamically.
<!-- MATCH (person:Person)-[relation]->(movie:Movie {title: 'Cloud Atlas'})
WHERE type(relation) IN ['ACTED_IN', 'DIRECTED']
RETURN 
  person.name AS Person,
  type(relation) AS Role,
  movie.released AS ReleaseYear,
  CASE 
    WHEN type(relation) = 'ACTED_IN' THEN relation.roles
    ELSE '-'
  END AS CharactersPlayed
ORDER BY Role, Person -->

### 8. Shortest Path Between Actors

**Task**: Find the shortest path between **Tom Hanks** and **Meg Ryan** through co-acting. <br>
**Goal**: Use `shortestPath` and variable-length relationships.
<!-- MATCH (tom:Person {name: 'Tom Hanks'}), (meg:Person {name: 'Meg Ryan'})
MATCH path = shortestPath((tom)-[:ACTED_IN*]-(meg))
WITH path, relationships(path) AS rels
UNWIND rels AS rel
MATCH (movie:Movie)<-[rel]-(person:Person)
RETURN 
  person.name AS Person,
  movie.title AS ConnectingMovie,
  rel.roles AS Roles
ORDER BY length(path) -->

### 9. Aggregation with HAVING

**Task**: List actors who have acted in **at least 3 movies**. <br>
**Goal**: Use `WITH` and `HAVING`-like filtering.
<!-- MATCH (actor:Person)-[:ACTED_IN]->(movie:Movie)
WITH actor, count(movie) AS movieCount, collect(movie.title) AS movies
WHERE movieCount >= 3
RETURN actor.name AS Actor, 
       movieCount AS NumberOfMovies,
       movies AS MovieTitles
ORDER BY movieCount DESC, Actor -->

### 10. Complex Graph Pattern (Advanced)

**Task**: Find all directors who also acted in their own movies. <br>
**Goal**: Combine multiple relationships on the same node.
<!-- MATCH (person:Person)-[dirRel:DIRECTED]->(movie:Movie)<-[actRel:ACTED_IN]-(person)
RETURN 
  person.name AS DirectorActor,
  movie.title AS Movie,
  movie.released AS Year,
  actRel.roles AS RolesPlayed,
  dirRel.roles AS DirectionRoles
ORDER BY Year, DirectorActor -->

<!-- ### Bonus Challenge

Create a **recommendation query** that suggests movies based on shared genres and frequent collaborators of a user’s favorite actor (e.g., **Keanu Reeves**). -->

**Tips:**

-   Use `PROFILE` to analyze query performance.
-   Visualize results in Neo4j Browser for graph patterns.
-   Experiment with `OPTIONAL MATCH` for partial matches.
:param favoriteActor => 'Keanu Reeves';

<!-- MATCH (actor:Person {name: $favoriteActor})-[:ACTED_IN]->(actorMovie:Movie)
WITH actor, collect(actorMovie) AS actorFilmography

// Find movies by collaborators (simpler approach)
MATCH (actor)-[:ACTED_IN]->()<-[:ACTED_IN]-(collaborator)-[:ACTED_IN]->(recMovie:Movie)
WHERE NOT recMovie IN actorFilmography
WITH recMovie, count(collaborator) AS collabScore
ORDER BY collabScore DESC
LIMIT 10

RETURN recMovie.title AS Movie,
       recMovie.released AS Year,
       [(recMovie)-[:IN_GENRE]->(g) | g.name] AS Genres,
       collabScore AS CollaboratorScore -->
<!-- 
       I think this would work as a Vis in Neo's browser, but we have no 'genre' -->

<!-- MATCH (actor:Person {name: $favoriteActor})-[:ACTED_IN]->(m:Movie)
MATCH (m)<-[:ACTED_IN]-(coActor)-[:ACTED_IN]->(recMovie:Movie)
MATCH (m)-[:IN_GENRE]->(g:Genre)<-[:IN_GENRE]-(recMovie)
RETURN actor, m, coActor, recMovie, g
LIMIT 50 -->