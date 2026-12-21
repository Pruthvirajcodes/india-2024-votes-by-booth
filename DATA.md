# Data details

Columns, coverage, accuracy and sources for the files in the [README](README.md).

## Columns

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


## Credits

- Election Commission of India and the state Chief Electoral Officers, for Form 20 and the statistical reports.
- Noah Dasanaike, [SAGE India 2024](https://doi.org/10.7910/DVN/YGJR1L), for 238,034 locations used as published and
  the base for many others, plus 278 vote rows for Solapur City North.
- UDISE+, Jal Jeevan Mission, PMGSY, ICDS, Bhuvan, BharatMaps and state polling-station GPS layers for building locations.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
