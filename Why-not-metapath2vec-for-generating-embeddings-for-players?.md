[metapath2vec](https://www.semanticscholar.org/paper/metapath2vec%3A-Scalable-Representation-Learning-for-Dong-Chawla/c0af91371f426ff92117d2ccdadb2032bec23d2c) is a method for node representation learning on heterogeneous graphs. 

To adapt metapth2vec for a Dota 2 graph, we would have to convert the edges to nodes, as shown below.

![OPENDOTA_GRAPH_PLAYER_EMBEDDINGS_metapath](https://user-images.githubusercontent.com/28715344/233521982-a61f7906-02ee-420b-9e1f-a26bfacea223.png)

And then use the meta-path ["player", "player-hero-link", "hero", "player", "player-hero-link", "player"]. 

This would have worked if we had a small network of players and heroes. But as the number of players and heroes grow, the number of edges will grow as well, increasing the size of the meta-path graph drastically. 

That's why we need to find another approach for generating embeddings for heterogeneous graphs. 

