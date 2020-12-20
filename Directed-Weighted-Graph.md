# Directional Weighted Graph

The graph in our project is a Directional Weighted Graph.
You can add nodes to your graph:
```bash
directional_weighted_graph graph = new DWGraph_DS()
graph.addNode(<node>);
```
Those nodes can be connected to other nodes via 
```bash
graph.connect(<src>, <dest>, <weight>);
```

Node can be removed via:
```bash
graph.removeNode(<key>);
```
In order to completely remove every edge in the graph while removing the node,
our graph has a collection that follow for every node who is connected to that node.
While having that, reduce the time complexity of removeNode to o(|N|).