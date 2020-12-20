# Algorithm

In order to find the nearest pokemon, each agent has to run a Djikstra calculation.

Time complexity for Djikstra o((|V| + |E|)log(|V|)) when using min-priority-queue. - where |V| is the number of nodes and |E| is the number of edges.

Each pokemon has a type.
-1 for being eaten from High to Low (dest < src)
1 for being eaten from Low to High. (src < dest)

Our Agent is being moved by a "job" list.
```bash
List<node_data> l = _algo.shortestPath(agent.getSrcNode(), f.get_edge().getSrc());
l.add(graph.getNode(f.get_edge().getDest()));
``` 
* Dest is always added to the list since our pokemons have types.
src is always adjusted according to the type. 

Every Agent is being moved by the Server command, in our game, when the Agent's
destination is marked -1, this means our Agent is ready for new instructions.
A "job" list is assigned to every Agent to ensure he follow the rules.
When an Agent has finished with his work list, he is being sent to find
the best pokemon out there. (gotta catch them all!)

```bash
for (CL_Agent ag : log) {

      int id = ag.getID();
      int dest = ag.getNextNode();

      if (dest == -1) {

      c++;

      if (paths.get(id).isEmpty() || paths.get(id).size() == 1) {
         flag = true;
      }

      if (c >= 0 && flag) {
         c = 0;
         flag = false;

         ags.addAll(log);
         findBestNode(ag, poks, log);
       }
       else {
         if (paths.get(id).size() > 1) {
            game.chooseNextEdge(ag.getID(), paths.get(id).remove(1).getKey());
         }
      }
   }
}
```

## Finding the best pokemon

For each agent:
We will find the best Pokemon we should hunt.
Pokemons are being filtered using this function:

```bash
evaluation = ( (pokemon_value * agent_speed) / shortest_distance_djikstra )^2
```
When pokemon value and agent speed are maximized, and shortest path is minimized we 
get a high evaluation for choosing a pokemon.

When ever an Agent has eaten a pokemon, meaning he finished his "job" list,
all other Agents should be ajusted aswell, since a new Pokemon has spawned in the 
Field. The other Agents should be aware of that, incase one of them is close enough to adjust towards
that specific pokemon.

```bash
    private static void findBestNode(CL_Agent agent, List<CL_Pokemon> fruits, List<CL_Agent> agents) {

        for (CL_Pokemon f : fruits) {
            lock_p.put(f, false);
        }

        PriorityQueue<Double> q = new PriorityQueue<>((x, y) -> Double.compare(y, x));
        HashMap<Double, CL_Pokemon> temp = new HashMap<>();

        for (CL_Pokemon pok : fruits) {

            double d = _algo.shortestPathDist(agent.getSrcNode(), pok.get_edge().getSrc());

            d = Math.pow((pok.getValue() * agent.getSpeed() / d), 2);

            q.add(d);
            temp.put(d, pok);

        }

        CL_Pokemon f = temp.get(q.poll());
        find_path(agent, f);

        lock_p.put(f, true);

        q.clear();
        temp.clear();

        while (!ags.isEmpty()) {
            CL_Agent ag = ags.poll();

            if (ag.getID() != agent.getID()) {

                for (CL_Pokemon pok : fruits) {

                    if (!lock_p.get(pok)) {

                        double d = _algo.shortestPathDist(ag.getSrcNode(), pok.get_edge().getSrc());

                        d = Math.pow((pok.getValue() * ag.getSpeed() / d), 2);

                        q.add(d);
                        temp.put(d, pok);
                    }
                }

                CL_Pokemon t = temp.get(q.poll());

                find_path(ag, t);
                lock_p.put(t, true);

            }

        }

    }
```

