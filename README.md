# Running 5,000 deliveries a day: a simulation study of last-mile operations

As a data analyst at Viva Technologies in Accra, I worked on a delivery operation of
roughly **250 drivers moving 5,000+ orders a day**. Every operational argument we had came
down to the same three questions. This discrete-event simulator finally settles them.

## The study, chart by chart

![Anatomy](figures/anatomy.png)
**The day is two problems, not one:** a lunch spike and a taller dinner spike. With
single-order trips, 250 drivers hold a 45-minute promise for only about two thirds of
orders, a ceiling that explains a real business decision (see the last finding).

![Fleet sweep](figures/fleet_sweep.png)
**The knee is real.** Below it every added driver buys service; past it, headcount buys
almost nothing. Find your knee before someone asks for it.

![Shift design](figures/shift_design.png)
**Scheduling is free capacity, once the design is tested.** At identical driver-hours, a
demand-shaped roster beat the flat one by ~5 points on time, the work of roughly 10
drivers, for zero extra cost. My own first roster design LOST to flat by ten points; the
simulator killed the bad idea before a real fleet had to live it.

![Surge](figures/surge.png)
**Every roster breaks somewhere past +30% demand.** The shaped roster degrades more
gracefully, but real surge resilience comes from levers outside any roster: batching,
reserves, overtime.

**The most honest finding is the model's ceiling.** Even the best roster tops out far
below what my real fleet delivered, and the missing ingredient is batching: our drivers
carried two or three meals per run. The gap between the model and our reality measures
what batching was worth. It was not an optimization; it was the business model.

## Method

- Discrete-event simulation in plain Python and numpy: non-uniform Poisson arrivals over
  a 13-hour day, greedy earliest-available dispatch, lognormal travel legs, shift-aware
  drivers, failed orders counted rather than ignored.
- All parameters stated in an assumptions table and calibrated from operating experience.
- Every experiment averages multiple simulated days; every number in the text is computed
  by the notebook, never asserted.

## Run it

```
pip install numpy pandas matplotlib jupyter
jupyter notebook last_mile_ops_simulator.ipynb
```

## Companion study

[How safe are America's warehouses?](https://github.com/KofiGilbert/warehouse-safety-benchmark)
My benchmark of injury rates across 34,750 US warehousing and courier establishments,
from OSHA's own data.
