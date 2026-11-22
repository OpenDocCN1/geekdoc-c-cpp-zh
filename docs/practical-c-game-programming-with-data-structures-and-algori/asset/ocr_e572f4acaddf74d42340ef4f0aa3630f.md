```
while (node != nullptr)
{
    path.push_back(node->Position);
    node = node->Parent;
}
reverse(path.begin(), path.end());
return path;
}
```

The third step is to define the NodeComparer structure for the priority queue, which will compare the FCost() values of two nodes to establish their order, determining which has the lower or higher priority:

```
struct NodeComparer
{
    bool operator()(Node* a, Node* b)
    {
        return a->FCost() > b->FCost();
    }
};
```

The final step is to implement the FindPath function, which is the core of the A* algorithm. This function iteratively explores nodes, calculates their costs, and maintains priority-based traversal using a priority queue. The FindPath function starts at the start node, evaluates potential paths by computing g-cost (actual cost), h-cost (heuristic estimate), and f-cost (f = g + h), and dynamically updates the open and closed lists. Once the target node is reached, the function reconstructs and returns the optimal path.

We'll implement this as follows:

```
vector<Vector3> AStarPathFinder::FindPath(Vector3& Start, Vector3& Target)
{
    //A priority queue containing all travelled nodes
    priority_queue<Node*, vector<Node*>, NodeComparer> OpenList;
    //A matrix indicating if a grid node has been visited
    vector<vector<bool>> ClosedList(GridSize,
    vector<bool>(GridSize, false));
    Node* startNode = new Node(Start);
    Node* targetNode = new Node(Target);
```