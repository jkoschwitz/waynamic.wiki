## queries to show the graph structure

    // 3 users likes/dislikes + tags
    MATCH (user:User) WITH user LIMIT 3
    MATCH (user)-[r:like]->(picture:Picture)-[:tag]->(tag)
    RETURN user, picture,tag


## queries that return lists with statistical data

    // pictures sorted by tag-count
    MATCH (p:Picture) WITH p LIMIT 1000
    MATCH (p)-[:tag]->(t:Tag)
    RETURN DISTINCT ID(p) AS picture, count(t) AS tags
    ORDER BY tags DESC