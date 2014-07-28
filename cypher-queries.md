## queries to show the graph structure

    // match interests of some users + meta
    MATCH (user:User) WITH user LIMIT 5
    MATCH (user)-[r:like]->(picture:Picture)-[:tag]->(tag)
    RETURN user, picture,tag``

## queries that will return lists with statistical data

    // pictures sorted by tag-count
    MATCH (p:Picture) WITH p LIMIT 1000
    MATCH (p)-[:tag]->(t:Tag)
    RETURN DISTINCT ID(p) AS picture, count(t) AS tags
    ORDER BY tags DESC