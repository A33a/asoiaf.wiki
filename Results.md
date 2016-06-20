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
The diameter of the graph is 8. What does it mean? It is the longest of all shortest paths and every character knows others with maximum 6 inner persons. 