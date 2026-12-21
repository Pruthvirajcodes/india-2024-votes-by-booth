# India 2024 Lok Sabha results by polling station

Votes for every candidate at **1,026,517 polling stations** in the 2024 general election, with a map location for
each one. Booth results cover 3,901 of India's 4,134 assembly segments. Segment totals cover all 4,134.

Download the files from the [latest release](https://github.com/Pruthvirajcodes/india-2024-booth-results/releases/latest). The three small CSVs are also in [`data/`](data).

## Files

| File | Rows | One row per |
|---|---:|---|
| `booths.parquet` / `booths.csv.gz` | 1,026,517 | polling station: totals, winner, location |
| `results.parquet` / `results.csv.gz` | 16,002,685 | polling station × candidate |
| `segments.csv` | 65,859 | assembly segment × candidate, all 4,134 segments |
| `constituencies.csv` | 8,902 | constituency × candidate, with postal votes |
| `parties.csv` | 749 | party abbreviation |
| `SHA256SUMS` | | checksums |

Join `results` to `booths` on `booth_id`. Join anything to `parties` on `party`.

```python
import pandas as pd
booths = pd.read_parquet("booths.parquet")
results = pd.read_parquet("results.parquet").merge(booths[["booth_id", "state", "pc_name", "ac_name"]], on="booth_id")
```

### `booths`

| Column | |
|---|---|
| `booth_id` | Key for this release |
| `state`, `pc_no`, `pc_name`, `ac_no`, `ac_name` | State, Lok Sabha constituency, assembly segment |
| `booth` | Polling station number as printed, kept as text (`56`, `56-A`). Empty for 5,079 stations |
| `candidate_votes` | EVM votes for all candidates |
| `nota`, `rejected` | NOTA and rejected votes |
| `total_votes` | `candidate_votes + nota + rejected` |
| `winner_party`, `winner_votes`, `runner_up_party`, `runner_up_votes` | First and second place at the station |
| `lat`, `lon` | Location, WGS 84 |
| `location_precision` | `building`, `locality`, `estimated` or `area` (see below) |
| `location_source` | `government`, `sage`, `openstreetmap` or `neighbours` |
| `note` | Empty for 99% of stations. Otherwise one or more of: `printed totals did not add up`, `booth number is a serial number`, `several stations combined`, `faint scan` |

### `results`

`booth_id`, `candidate`, `party`, `votes`. NOTA is in `booths`. 832 votes are blank where the sheet was unreadable.

### `segments`

`state`, `pc_no`, `pc_name`, `ac_no`, `ac_name`, `electors`, `candidate`, `party`, `votes` (EVM), and `booth_data`,
which says whether the segment has polling-station rows in `booths`. NOTA appears as a candidate.

### `constituencies`

`state`, `pc_no`, `pc_name`, `electors`, `candidate`, `party`, `evm_votes`, `postal_votes`, `total_votes`, `won`.
Surat has one row with no votes: its candidate was elected unopposed.

## Coverage

These 233 segments have totals in `segments.csv` but no polling-station rows:

| State | Segments | Why |
|---|---:|---|
| Jammu and Kashmir | 78 | No booth-wise results published (72 segments and 6 special polling station segments for displaced voters) |
| Tripura | 60 | No booth-wise results published |
| Mizoram | 40 | No booth-wise results published |
| Sikkim | 31 | No booth-wise results published |
| 7 other states | 24 | Result sheet missing, incomplete or unreadable |

## Accuracy

**Votes.** Every segment's polling stations add up to within 1% of the ECI segment totals. Across the country, the
difference is 0.02% of 623 million votes. In 2,961 segments, the candidate and NOTA totals match ECI exactly. Some
errors can still cancel out within a segment.

**Locations.** Error against an independent sample of 5,254 polling stations:

| `location_precision` | Share | What it means | Median error | Within 5 km |
|---|---:|---|---:|---:|
| `building` | 60% | The polling building: official GPS or a matched school or office | 0.3 km | 89% |
| `locality` | 14% | The village or neighbourhood | 0.4 km | 87% |
| `estimated` | 26% | Placed between its numbered neighbours | 1.9 km | 76% |
| `area` | 0.4% | The middle of a wider area | 7.4 km | 49% |

Some reference points share sources with these locations, so treat these errors as a lower bound.

## How it was made

Votes come from the Form 20 result sheets published by each state's Chief Electoral Officer. They were read from the
PDFs as text, by OCR or by transcription, then checked against the ECI Statistical Reports 33 and 34. Locations
combine the SAGE India 2024 points with state polling-station GPS lists, school and facility registers, and dated
2023–24 polling-station lists.

## Licence

[CC0 1.0](LICENSE): free for any use, no permission needed.

Coordinates where `location_source` is `openstreetmap` (4,028 stations) come from
© OpenStreetMap contributors and stay under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

## Credits

- Election Commission of India and the state Chief Electoral Officers, for Form 20 and the statistical reports.
- Noah Dasanaike, [SAGE India 2024](https://doi.org/10.7910/DVN/YGJR1L), for 238,034 locations used as published and
  the base for many others, plus 278 vote rows for Solapur City North.
- UDISE+, Jal Jeevan Mission, PMGSY, ICDS, Bhuvan, BharatMaps and state polling-station GPS layers for building locations.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
