# Benchmark Notes

## Test instance

The [sample dataset](../data/sample_deliveries.csv) contains one depot (stop `0`) and 12 synthetic customer stops totaling 34 parcels. Coordinates are in kilometers on a flat plane. Both the baseline and Gurobi use the same Euclidean distance matrix.

## Comparison rules

- **One van:** Capacity is 34 parcels, so the van can serve all customers in one trip.
- **Three vans:** Each van has a capacity of 12 parcels. Orders cannot be split between vans, and every used van returns to the depot.
- **Greedy baseline:** Build one route at a time. Visit the nearest unserved customer whose entire order fits; return to the depot when no remaining order fits. Stop IDs break distance ties.
- **Feasibility check:** Compare distances only when both methods serve every customer. If the greedy method leaves orders unserved on a different dataset, the notebook reports that instead of treating its shorter, incomplete plan as a win.

## Interpreting the result

The fleet's total distance fell from 54.50 km to 49.90 km, an 8.43% reduction calculated before rounding. Gurobi proved optimality for this instance. The one-van and three-van results are separate comparisons: the one-van tour cannot serve all orders under the fleet's 12-parcel limit per van.

This benchmark measures distance on one synthetic instance. It does not estimate savings across a real delivery network or model traffic, service times, or delivery windows.
