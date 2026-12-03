# Research notes

Facts measured on 2 December 2026 by querying the public BigQuery project `datario` (Data.Rio, City of Rio de Janeiro). Only aggregate counts were read. No request rows are used by this project.

## Illegal parking requests on the 1746 line (type "Estacionamento irregular")

| Year | Requests | Bairros with at least one request |
| --- | --- | --- |
| 2013 | 125,773 | 160 |
| 2014 | 142,207 | 159 |
| 2015 | 181,548 | 159 |
| 2016 | 210,379 | 160 |
| 2017 | 145,487 | 161 |
| 2018 | 109,358 | 160 |
| 2019 | 117,436 | 162 |
| 2020 | 65,662 | 162 |
| 2021 | 82,824 | 162 |
| 2022 | 113,564 | 163 |
| 2023 | 141,778 | 163 |
| 2024 | 164,124 | 163 |
| 2025 | 190,729 | 166 |
| 2026 (to November) | 179,466 | 165 |

- From January 2025 to November 2026, the busiest hours of the week are weekday mornings at 10:00 and 11:00, each with about 5,000 requests in total over the period.
- These aggregates set the overall shape of the generator (volume, spread across bairros, weekly profile).

## Methods (standard references)

- The team orienteering problem with time windows is NP-hard. Branch-and-price with resource-constrained shortest-path pricing is the standard exact method, and adaptive large neighbourhood search a standard heuristic.
