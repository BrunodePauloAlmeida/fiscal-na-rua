# Roadmap

## Where this is going

A patrol planner that tells enforcement teams where to be and when, with proofs of how good each plan is and a simulator that shows what it gains over fixed beats.

## Constraints

- Generated demand only: no real request records enter the workspace or the repository.
- The workspace desktop has no internet. The street network comes from the master-data export uploaded in a session; tests start on generated grids.
- About 4 CPU cores: re-planning must take seconds.
- No machine learning.

## Phases

### 1. Network and areas
- [ ] Street graph with one-way rules and travel times on foot and by car
- [ ] Patrol areas and team bases

### 2. Demand generator
- [ ] Violations and complaints by street and hour: arrivals, durations, decay of value
- [ ] Shape set from public aggregate counts per year, bairro and hour of the week
- [ ] Seeded and reproducible

### 3. Exact solver
- [ ] Brute force on tiny instances
- [ ] Branch-and-price: route columns, labelling pricing with time windows

### 4. Heuristic and bounds
- [ ] Adaptive large neighbourhood search for full districts
- [ ] Column-generation upper bounds; reported gap
- [ ] Independent feasibility checker

### 5. Re-planning and simulation
- [ ] Re-plan with new complaints, limited route changes
- [ ] Separate simulator; baselines: fixed beats, nearest-complaint dispatch
- [ ] Common random numbers, confidence intervals

### 6. Planning page
- [ ] Routes by shift on the map; expected and simulated results

## Done means

- Branch-and-price equals brute force on 1,000 tiny instances and proves optimality on 200 small ones (up to 60 segments, 3 teams).
- On every district of the city, the heuristic plan has a gap of at most 5% to the column-generation bound and solves in under 2 minutes.
- Re-planning after a new complaint takes under 5 seconds and changes no more than the next two stops of any team.
- In the separate simulator, planned patrols catch at least 25% more violations than fixed beats and answer complaints faster than nearest-complaint dispatch. Both are reported with 95% intervals over 100+ seeds.
- Same seed, same results, byte for byte.

## Open decisions

- Value decay of a violation over time.
- Teams on foot, by car, or mixed.
- Size of patrol areas and team bases.
- Which public aggregates shape the generator, and how closely.

## Later

- Coordinating with towing capacity.
- Weekly shift planning across days.
