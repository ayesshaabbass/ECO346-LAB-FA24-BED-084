# ECO346 Lab Exam, Fall 2026

**Registration number:** FA24-BED-084

**Focus country:** Honduras | **Focus district:** Larkana

**Changes:** W2 (Robinson projection), D3 (no weights)

Code is in `code/`, figures are in `figures/`.

## W2: Robinson projection

![Robinson beside Equal Earth](figures/w2_robinson.svg)

| Measure | Equal Earth | Robinson |
|---|---|---|
| Africa share of area (%) | 22.2 | 19.2 |
| Europe share of area (%) | 17.1 | 20.7 |

Honduras area ratio (Robinson / Equal Earth): 0.84. Antarctica is excluded.

My prediction was right: Honduras looks smaller (area ratio 0.84) and Africa's share falls from 22.2% to 19.2%. Europe's rises from 17.1% to 20.7%. The Chapter 7 idea is projection distortion. Equal Earth preserves area while Robinson is a compromise that lose some area accuracy for better looking shapes. It enlarges high latitudes relative to the tropics, though far less than Web Mercator where Africa had only 10.2%.

## D3: unweighted district shares

![Weighted beside unweighted](figures/d3_unweighted.svg)

| Measure | Weighted | Unweighted |
|---|---|---|
| Larkana share (%) | 0.0 | 0.0 |
| Larkana Fisher-Jenks class | 1 | 1 |
| Break values (%) | 2.75, 8.39, 15.84, 25.89, 37.68 | 3.26, 8.51, 17.31, 28.82, 42.53 |

My prediction was right: Larkana stays at 0.0% in class 1. No sampled household there received foreign remittances so weighting cannot change the zero. Somewhere else weights matter like 12 districts change class, shares differ by up to 4.85 points and the top break rises from 37.68 to 42.53. The Chapter 7 idea is that a choropleth depends on how values are computed and classified and Fisher Jenks breaks follow the data, so new shares move them.
