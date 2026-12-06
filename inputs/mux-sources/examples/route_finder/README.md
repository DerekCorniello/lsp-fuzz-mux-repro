# route_finder

Find the shortest route between two stations with breadth-first search.

Uses `Graph` and `Queue` from `std.dsa`, but writes the search out by hand
rather than calling the built-in `graph.bfs`. The built-in `bfs` lists the visited vertices. This version also records how
it first reached each station in the `came_from` map. It follows those entries
backward to recover the route.

BFS visits stations one hop away before it checks stations two hops away.
That order gives the route with the fewest hops.

The graph is directed, so each two-way line is added as a pair of edges. The
last case shows an isolated vertex, reachable from nowhere.

```bash
mux run main.mux
```
