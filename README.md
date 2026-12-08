# Delivery Fleet Route Optimization with Gurobi and DFJ Cuts

**MCL261 · Introduction to Operations Research · IIT Delhi**  
Course project at the Indian Institute of Technology Delhi under **Professor Varun Ramamohan**.

**Can three delivery vans cover the same orders with less driving?** This project uses Python and Gurobi to assign customers to vans and choose the order of their stops. Each customer is served exactly once, each used van returns to the depot, and no van exceeds its parcel capacity.

[Open the Jupyter notebook](vehicle_routing_dfj.ipynb)

## Results

Both fleet methods delivered all **34 parcels** to the same **12 simulated customers**, with three vans and a limit of 12 parcels per van.

| Method | Total distance |
| --- | ---: |
| Capacity-aware nearest neighbor | 54.50 km |
| **Gurobi with DFJ cuts (proven optimal)** | **49.90 km** |

The optimized fleet traveled **8.43% less distance** than the capacity-aware greedy baseline on this instance.

![Three route maps: the optimal one-van tour, the optimized three-van routes, and the three-van nearest-neighbor routes](route_comparison.png)

## How it works

1. **Start with one van.** Solve the Travelling Salesperson Problem (TSP) and compare it with a nearest-neighbor tour.
2. **Add van capacities.** Extend the model to assign deliveries across three vans while minimizing their combined distance.
3. **Eliminate subtours with DFJ cuts.** Visiting every customer exactly once does not guarantee connected routes. When Gurobi proposes a loop that does not include the depot, a callback adds a Dantzig–Fulkerson–Johnson (DFJ) constraint to rule it out.
4. **Compare like for like.** The fleet baseline sends each van to the closest unserved customer whose order fits. The notebook checks that both plans serve every customer before comparing distances.

## Run the notebook

Open [`vehicle_routing_dfj.ipynb`](vehicle_routing_dfj.ipynb) with a Python 3.12 Jupyter kernel. If needed, install the dependencies in a notebook cell and restart the kernel:

```python
%pip install gurobipy matplotlib
```

Select **Run All**. The demo fits within Gurobi's size-limited non-production license.

**Scope:** The demo uses synthetic orders and straight-line distances. To try your own case, replace the stops, parcel counts, van capacities, and distance matrix. Delivery time windows are not modeled.
