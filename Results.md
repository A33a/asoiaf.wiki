Welcome to the wiki page. Here I will shortly describe the results of the analysis. 

I will go through every algorithm and try to explain the results I could get. 

# Degree
Ii is just simple code to count every node's degree. The whole result you can find in the [degree.txt](https://github.com/A33a/asoiaf/blob/master/degree.txt) file. To make things easier I would print here top 10 characters 

1. Tyrion Lannister: 168
1. Jon Snow: 128
1. Arya Stark: 104
1. Jaime Lannister: 102
1. Cersei Lannister: 86
1. Catelyn Stark: 85
1. Theon Greyjoy: 76
1. Dany Targaryen: 73
1. Brienne: 71
1. Sansa Stark: 69

# BFS/DFS
I used DFS and BFS algorithms to count some statistics and check if the graph is connected (It is connected right? Was not actually, but I edited the graph to make it so, otherwise it wouldn't make sense). The output of connectivity checker lays in [components.txt](https://github.com/A33a/asoiaf/blob/master/components.txt). It counts a number of components in the graph, so if it is completely connected the number should be 1.

Next thing is checking the theory of so called "Six degrees of separation". The output for that is in [diameter.txt](https://github.com/A33a/asoiaf/blob/master/diameter.txt) file. And the results are:
The diameter of the graph is 8 (the longest of all shortest paths). What does it mean? It means that each character is connected to every other by maximum 7 persons in the story. Also as the result you can find average distance and average farthest distance, both of them are in the output file. But it would be interesting to know characters who forms such long paths, here on of the paths:

`Mother Mole - Thistle - Varamyr - Jon Snow - Ned Stark - Barristan Selmy - Quentyn Martell - The Tattered Prince - Lewis Lanster`

# Bron-Kerbosch algorithm
With this algorithms it is possible to determine "strongly connected" characters in the network, or cliques in the language of graphs. In other words to find maximum sets of characters who is directly connected among each other. The list of such cliques and distribution of their sizes are in [cliques.txt](https://github.com/A33a/asoiaf/blob/master/cliques.txt). Here is one of such cliques:

`Tyrion Lannister, Jaime Lannister, Cersei Lannister, Varys, Tywin Lannister, Kevan Lannister, Grand Maester Pycelle, Littlefinger, Mace Tyrell`

The maximum size of cliques is 9 btw. 

# Kruskal’s algorithm
This is very useful algorithm for simplifying the graph. It builds so called spanning tree of the graph, where every node is present, but minimum number of edges left so the graph remains connected and the sum of the edges' weights is maximal. Here is one of the examples of such spanning tree.

![spanning tree](https://hsto.org/files/a67/fe0/ba3/a67fe0ba327d4a82b6f01a4e170a6928.png)

# Bridges & Articulation points
We already discussed DFS algorithm. But here one more usage for it with little changes in the code. We will find bridges (an edge of a graph whose deletion increases its number of connected components) and articulation points (a node of a graph whose deletion increases its number of connected components). As you can imagine there should not exist characters or connections whose deletion leads to separate a huge amount of other characters. Otherwise the story would have been mainly pointed to that guy. And in the result file [bridges_and_articulations.txt](https://github.com/A33a/asoiaf/blob/master/bridges_and_articulations.txt) listed all such nodes and edges. All of them split off just few characters from the graph. So there is no way to divide  characters in two large parts by deletion of just one node or edge.

# Dinic's algorithm
But how many characters do we need to delete in order to split up two important characters? Let's say Jon Snow and Cersei Lannister or Tyrion and Arya? I use this algorithm to find it out. And as the result in [cut_min.txt](https://github.com/A33a/asoiaf/blob/master/cut_min.txt) I've got the minimum number of nodes to be deleted to split up every pair in top 100 characters, who has maximum degree (of course initially the pair should not have been connected). As a result of the calculations, I was also able to calculate the popularity of characters with respect to their occurrence in flows of the algorithm. What is a flow? I will not dive deep in the theory, it is enough to know that minimum cut is equal to maximum flow in the graph. Here top 10 of such popular characters:

1. Tyrion Lannister (4109)
1. Jaime Lannister (3067)
1. Arya Stark (3021)
1. Jon Snow (2883)
1. Ned Stark (2847)
1. Cersei Lannister (2745)
1. Theon Greyjoy (2658)
1. Brienne (2621)
1. Sandor Clegane (2579)
1. Sansa Stark (2573)

They are pretty alive in the books (most of them). But here is the interesting part. Here comes next ten characters:

`11 - Joffrey Lannister (2487)`
`12 - Robb (2288)`
`13 - Renly Baratheon (2278)`
`14 - Catelyn Stark (2228)`
`15 - Roose Bolton (2172)`
`16 - Yoren (2087)`
`17 - Sam (2060)`
`18 - Melisandre (1941)`
`19 - Bran Stark (1837)`
`20 - Varys (1810)`

You can see that half of the list at the top were killed (except Catelyn, killing her once is not enough). Statistically we can assume that a next one is also here. You will not envy them. 