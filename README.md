<div align="center">

<h1>Every polling station in India's 2024 election</h1>

Candidate votes and a map location for each booth of the Lok Sabha election.

[![Polling stations](https://img.shields.io/badge/polling_stations-1%2C026%2C517-24292f)](https://github.com/Pruthvirajcodes/india-2024-votes-by-booth/releases/latest)
[![Vote rows](https://img.shields.io/badge/candidate_rows-16.0M-24292f)](DATA.md#results)
[![Segments](https://img.shields.io/badge/segments-3%2C901_of_4%2C134-24292f)](DATA.md#coverage)
[![Release](https://img.shields.io/badge/release-v1.0.0-24292f)](https://github.com/Pruthvirajcodes/india-2024-votes-by-booth/releases/latest)
[![Licence](https://img.shields.io/badge/licence-CC0-24292f)](LICENSE)

![Every polling station in India's 2024 Lok Sabha election, coloured by the party that came first there](media/booths-light.png#gh-light-mode-only)
![Every polling station in India's 2024 Lok Sabha election, coloured by the party that came first there](media/booths-dark.png#gh-dark-mode-only)

</div>

## Download

Get the files from the [latest release](https://github.com/Pruthvirajcodes/india-2024-votes-by-booth/releases/latest).

| File | One row per |
|---|---|
| `booths` | polling station: totals, winner, location |
| `results` | polling station × candidate |
| `segments.csv` | assembly segment × candidate, all 4,134 segments |
| `constituencies.csv` | constituency × candidate, with postal votes |
| `parties.csv` | party code, with its full name |

`booths` and `results` come as Parquet and gzipped CSV. Join them on `booth_id`.

```python
import pandas as pd
booths = pd.read_parquet("booths.parquet")
results = pd.read_parquet("results.parquet").merge(booths, on="booth_id")
```

> [!NOTE]
> Booth results cover 3,901 of the 4,134 segments. Jammu and Kashmir (apart from Srinagar), Tripura, Mizoram and
> Sikkim never published them. `segments.csv` has the totals for every segment.

## Accuracy

- **Votes:** the booths add up to ECI's official totals within 0.02%. In 2,961 segments they match exactly.
- **Locations:** 60% are at the polling building (median error 0.3 km). 26% are estimated from neighbouring booths
  (median error 1.9 km).

Columns, coverage, methods and sources are in [DATA.md](DATA.md).

## Licence

[CC0](LICENSE): use it for anything. The 4,028 locations marked `openstreetmap` stay under the
[ODbL](https://opendatacommons.org/licenses/odbl/1-0/).
