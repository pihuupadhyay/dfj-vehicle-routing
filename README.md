> **Indian Institute of Technology Delhi (IIT Delhi)**  
> **MCL261 — Introduction to Operations Research**  
> **Course project under Professor Varun Ramamohan**

# Last-Mile Delivery Route Optimizer

This project applies the integer programming techniques from MCL261 to a practical delivery question: **which van should serve each customer, and in what order?** It starts with a one-van Travelling Salesperson Problem and extends it to a fleet with capacity limits. The notebook uses Gurobi and Dantzig–Fulkerson–Johnson (DFJ) cuts to find connected routes and compares them with a nearest-neighbor baseline.

On the simulated 12-customer benchmark, the optimizer cut total fleet distance by **8.43%** without adding vans or dropping deliveries. Gurobi proved the resulting fleet plan optimal for this instance.

[**Open the notebook**](vehicle_routing_dfj.ipynb) · [Benchmark notes](docs/benchmark.md) · [Sample dataset](data/sample_deliveries.csv)

![Route comparison: one-van TSP, optimized three-van fleet, and three-van nearest neighbor](route_comparison.png)

## Benchmark results

| Experiment | Nearest neighbor | Gurobi + DFJ | Distance reduction |
| --- | ---: | ---: | ---: |
| One-van TSP | 50.15 km | **42.56 km** | **15.12%** |
| Three-van capacitated routing | 54.50 km | **49.90 km** | **8.43%** |

Both fleet methods delivered all **34 parcels** to the same **12 customers**, with three vans and a **12-parcel limit per van**. Each route starts and ends at the same depot. Percentages use unrounded distances. The demand is synthetic, and distances are straight-line estimates, not road mileage.

## Amazon last-mile case study

**5 minutes and 33 seconds less estimated driving time on a tour drawn from real delivery data.** The [Amazon Last Mile Routing Research Challenge dataset](https://registry.opendata.aws/amazon-last-mile-challenges/) contains 9,184 historical routes operated in 2018 across five U.S. metropolitan areas. For a reproducible test, I selected one route using its sorted ID, then took its depot and the first 12 drop-off IDs in sorted order.

| One-van method | Estimated driving time |
| --- | ---: |
| Nearest neighbor | 95.71 min |
| **Gurobi + DFJ (proven optimal)** | **90.15 min** |
| **Reduction** | **5.80%** |

The 13 locations produce **156 directed travel times**, including trips to and from the depot. For **all 78 location pairs**, the estimate differed depending on the direction of travel. Both methods use those same published estimates, visit each delivery stop once, and return to the same depot. Nearest neighbor picks the quickest next leg; Gurobi optimizes the whole tour and proved that no other ordering had a lower estimated cost for this instance.

**What the result shows:** Better stop sequencing reduced estimated drive time on this subset. It does not measure the original driver’s shift, account for service times or delivery windows, or imply a 5.80% saving across Amazon’s fleet.

**Reproduce it:** Set `run_historical_demo = True` in the notebook. It fetches the sample directly from Amazon’s public dataset, released with support from the MIT Center for Transportation and Logistics under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). The source files are not stored in this repository.

## Repository

| Path | Contents |
| --- | --- |
| [`vehicle_routing_dfj.ipynb`](vehicle_routing_dfj.ipynb) | Gurobi models, DFJ callback, baseline, and route plots |
| [`data/`](data/) | Editable depot and delivery coordinates with parcel demand |
| [`docs/`](docs/) | Benchmark setup, comparison rules, and limitations |

## Run locally

Clone or download the full repository, then open `vehicle_routing_dfj.ipynb` in Jupyter with a Python 3.12 kernel. If needed, install the dependencies in a notebook cell and restart the kernel:

```python
%pip install gurobipy matplotlib
```

Select **Run All**. The demo fits within Gurobi's size-limited non-production license. Edit `data/sample_deliveries.csv` to try your own stops.
