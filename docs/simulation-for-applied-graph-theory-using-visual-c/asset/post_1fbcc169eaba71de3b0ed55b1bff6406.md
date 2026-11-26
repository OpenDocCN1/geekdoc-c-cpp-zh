
```
maxi=0;
for (t=r+1; t<=k; t++)
{
if (e[p[r]][p[t]].adj==1)
maxi++;
}
if (maxi==(k-r))
{
a++;
vCliq[a-p][r];
max[i]++;
}
}
a++;
vCliq[a]=p[k];
max[i]++;
}
maximum=max[i];
for (int c=2;c<=nC;c++)
if (max[c] ==maximum)
maximum=max[c];
for (int i=1;i<=n;i++)
if (max[i]==maximum)
{
k=0;
for(j=1; j<=N; j++)
if (e[i][j].adj==1)
k++;
p[k]=j;
}
vCliq[i]=i;
max[i]=1;
a=1;
for (r=1; r<=k; r++)
{
maxi=0;
for (t=r+1; t<=k; t++)
if (e[p[r]][p[t]].adj==1)
maxi++;
if (maxi==(k-r))
{
a++;
vCliq[a]=p[r];
max[i]++;
}
}
a++;
vCliq[a]=p[k];
max[i]++; nCliq=max[i];
}
}
```

```
void CCode6B::OnCompute()
{
CClientDC dc(this);
CString s;
int i,j,k;
for (k=1;k<=5;k++) //Compute and display 5 max cliques
{
MultiCliques ();
dc.SelectObject (&pColor[k+1] );
for (i=1;i<=nCliq;i++) //draw the subgraph
for (j=i+1;j<=nCliq;j++)
{
dc.MoveTo (v[vCliq[i]].Home );
dc.LineTo (v[vCliq[j]].Home );
e[vCliq[i]][vCliq[j]].adj=0; e[vCliq[j]][vCliq[i]].adj=0;
}
dc.SetTextColor (RGB (0, 0, 0) ); dc.SelectObject (fVerdana );
for (i=1;i<=nCliq;i++)
{
dc.Rectangle (v[vCliq[i]].rect );
s.Format (L"%d", vCliq[i] );
dc.TextOut (v[vCliq[i]].Home.x-5,v[vCliq[i]].Home.y-5,s );
dc.TextOutW (End.x+30+50* (k-1), Home.y+200+i*20,s );
}
}
}
```

## 6.3 Application of Clustering for Social Networking

Clustering is a process of identifying the underlying structure of nonuniform data followed by grouping the data elements based on some similarity measure in which the resulting group is called a cluster [7]. Graph clustering is a process of grouping the nodes of a graph into clusters. In general, there are two broad categories for graph clustering: the first one is exhaustive approaches that seek to partition the whole graph by assigning each node to a defined cluster, and the second one is approaches that seek only the cohesive subgraph [8], which is where each node coheres with the others.

The cohesive subgraph can be found by computing the clique, where each clique represents a cluster. An interesting application of clustering using a clique is the social network, which can represent human interaction. A social network is a type of graph in which the nodes are known as actors while the edges are known as ties. The social network graph can be directed or undirected and can have weighted or unweighted edges. The individual units in the society can be represented by the actor. The actor is the entity that socially interacts with others, such as people in teams or organizations. The social relationship is modeled by ties, which can be marriage, friendship, collaboration, authority, and so forth.

Constructing a social network and analyzing its structure leads to socially significant interpretations. These interpretations are mainly concerned with the role of individuals as well as the nature of the interaction between the individuals in the social network. One of the analyses is to determine the most significant actors or the ones who exhibit the most important role. In an undirected network, the most important actor, known as the central actor, is the one with many ties. The degree of a node is an obvious measure of centrality.

![](img/a8606142bc4a7ea7790e3e66c279b754_208_0.png)

FIGURE 6.8 Interaction graph between undergraduate students in a discrete mathematics tutorial class.

For example, suppose that the actors in the social network shown in Figure 6.8 represent the undergraduate students in a discrete mathematics tutorial class. Two actors representing the undergraduate students have a tie between them if they are observed to be discussing the tutorial questions given to them during the tutorial session. The sets of actors {v2, v3, v4, v5}, {v2, v4, v5, v6}, and {v1, v4, v6, v9} are cliques in this social network. Taking measure of centrality into account, the most central actor or the most important actor in the social network of discrete mathematics tutorial class in Figure 6.8 is v2.

Another analysis in social networks is to determine the actor, who is also known as the liaison, whose removal would lead to disconnecting the social network graph. In Figure 6.8, v2 is the liaison between {v1, v2, v3, v6} and the rest of the actors while v10 is the liaison between {v4, v5, v6} and the rest of the actors. For example, if the ties in the same figure represent the lines of communication, in order for a message to reach v2, v5 or v6 from one of the actors in {v1, v4, v5, v6, v8}, the message must pass through v3 and v10.

Another interesting application is to study the interaction between academic researchers in a research center. A social network graph is used to represent this interaction, as shown in Figure 6.9a. The actors are the academic researchers who are involved in research. Instead of using names, the researchers are represented by numbers, where vi represents researcher i. A tie between two actors exists if they are involved in the same research area. For example, v2 and v3 interact and share the same research area with v12.

A group of academic researchers who share the same research domain and interact with each other based on the same research area form a cluster. These clusters, which are based

![](img/a8606142bc4a7ea7790e3e66c279b754_209_0.png)

![](img/a8606142bc4a7ea7790e3e66c279b754_209_1.png)

FIGURE 6.9 Interaction graph of academic researchers in the research center. (a) A social network graph and (b) research clusters formed by multliques.

on a cohesive subgraph, are actually a concept of a clique in graph theory. As can be seen in Figure 6.9b, the social network graph has more than one clique. These multliques form a group of research clusters in which Figure 6.9b highlights three research clusters. The highlighted research clusters are as follows:

- Research Cluster 1 = {v40, v1, v17, v19, v21, v25, v38, v41, v42, v43, v44, v45, v46}
- Research Cluster 2 = {v5, v1, v7, v7, v10, v15, v16, v24, v29, v33, v35, v47, v48, v50}
- Research Cluster 3 = {v39, v1, v11, v12, v18, v20, v26, v37, v44, v49, v50}

With this approach, the research center is able to determine the top research clusters based on the same research topic that the academic researchers are working on. At the same time, the center is able to analyze the roles of any researchers as well as the nature of interaction between them. For example, it can be seen that three researchers—1, 44, and 50—are involved in two different research clusters. This might be due to the nature of the multidisciplinary research that these three researchers are working on. The three researchers also can be regarded as a liaison, in that if any of them decided to exit the researcher center, the researcher social network would be disconnected. Therefore, an analysis of the researcher interaction in the form of a social network may provide useful insight for the management of the research center.

### 6.3.1 Code6C: Social Network Application

Code6C is the implementation of a greedy algorithm for computing the multliques problem. The output of Code6C is shown in Figure 6.10, which displays 50 randomly scattered nodes inside a box. The multliques are computed once the button Compute is clicked. The multliques of the top three research clusters are displayed in the graph, with both its nodes and edges highlighted in different shades of grey. The total number of researchers that belong to the top three research clusters are displayed. At the same time, the academic researchers who are represented in numbers that belong to the cluster are displayed at the right side of the window. The interface also allows a new graph to be generated through the Research Network button.

Code6C has two source files, Code6C.h and Code6C.cpp. In Code6C.h, nCliq and vCliq represent the total number of nodes in the clique and the nodes belonging to the clique, respectively. The node and the edges of the graph are represented by the structures EDGE and NODE, respectively. There are also two button objects called bNGraph for New Graph and bCompute for Compute. Other important objects and variables are briefly described in Table 6.4.

The organization of Code6C is shown in Figure 6.11. The figure shows all the functions involved in the program. The processing starts with the constructor Code6C(), which draws the main window and the New Graph button. The constructor calls Initialize(), which creates a new graph with N nodes by assigning random coordinates and adjacency nodes to the edges. The whole graph is drawn inside the drawing area through OnPaint(). The computed nodes of the clique from Research_Cluster() are read inside OnCompute(), and the multliques graph is then drawn.

The main engine is Research_Cluster(), which applies a greedy algorithm for computing the multliques graph. The multliques from the whole graph that represent the research clusters are displayed through OnCompute(). In computing the multliques, OnCompute()
