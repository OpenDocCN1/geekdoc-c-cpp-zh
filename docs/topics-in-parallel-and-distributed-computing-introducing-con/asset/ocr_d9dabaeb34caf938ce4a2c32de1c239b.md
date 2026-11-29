![](bbox=[0.28, 0.11, 0.65, 0.43])

**FIGURE 5.11**
Cell layout (a) and adjacency graph (b) of a five-variable Karnaugh map.

of DAGs. However, introducing this term would be much more meaningful if one could tie it to the critical path, data hazards, and synchronization ideas. While this would probably require too much time for an in-class exposition, it holds the potential to explain and clarify slightly advanced digital logic ideas such as design optimization principles and fault tolerance; some of these may be explored in a design course/laboratory setting for digital logic.

Synchronization could be presented here as a method to keep signals with vastly different or unpredictable delays on the same page. This is in line with the barrier examples (game and voting) cited earlier, to which students would probably relate easily. Later in the context of sequential circuits, it would be beneficial to draw upon this intuitive understanding of synchronization to fully appreciate the advantage of clocked circuits.

Karnaugh maps should be presented as simply a different way of drawing a truth table, a way that allows us to see spatial relationships easily. An initial (obvious) reflection of this spatial relationship (for up to four-variable Karnaugh maps) is through a two-dimensional mesh (without the wraparound connections). The notion of adjacency (with the purpose of minimizing a function) for cells in these Karnaugh maps requires wraparound connections, and this naturally leads to a torus. All along the way the ideas of graphs and interconnection networks can also be easily reinforced.