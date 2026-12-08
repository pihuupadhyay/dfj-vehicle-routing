# Last-Mile Delivery Route Optimizer

**Exact fleet routing with Gurobi and Dantzig–Fulkerson–Johnson (DFJ) cuts**

How much driving can a fleet avoid without adding vans or dropping deliveries? On a 12-stop benchmark, the optimizer cut modeled fleet mileage by **8.43%** versus capacity-aware nearest neighbor. Gurobi proved the resulting fleet plan optimal for this instance.

**IIT Delhi · MCL261 — Introduction to Operations Research**  
Course project under **Professor Varun Ramamohan**.

[**Open the notebook**](vehicle_routing_dfj.ipynb) · [Benchmark notes](docs/benchmark.md) · [Sample dataset](data/sample_deliveries.csv)

![Route comparison: one-van TSP, optimized three-van fleet, and three-van nearest neighbor](route_comparison.png)

## Benchmark results

| Experiment | Nearest neighbor | Gurobi + DFJ | Distance reduction |
| --- | ---: | ---: | ---: |
| One-van TSP | 50.15 km | **42.56 km** | **15.12%** |
| Three-van capacitated routing | 54.50 km | **49.90 km** | **8.43%** |

Both fleet methods delivered all **34 parcels** to the same **12 customers**, with three vans and a **12-parcel limit per van**. Each route starts and ends at the same depot. Percentages use unrounded distances. The demand is synthetic, and distances are straight-line estimates, not road mileage.

## Historical delivery case study

On 12 anonymized stops sampled from one historical delivery route, the exact DFJ tour reduced **estimated driving time by 5.80%**: **90.15 minutes** versus **95.71 minutes** for nearest neighbor. Both methods use the same directional travel-time estimates. This is a one-van experiment on a subset of stops, not a comparison with the driver's recorded shift or a real-world fleet savings claim.

Set `run_historical_demo = True` in the notebook to reproduce it. The notebook fetches the sample directly from the [2021 Amazon Last Mile Routing Research Challenge Dataset](https://registry.opendata.aws/amazon-last-mile-challenges/) (Amazon, supported by the MIT Center for Transportation and Logistics; [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)). The source files aren't stored in this repository.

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
