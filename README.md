# Assignment 1 — Water Analysis and Hardness Calculation

## Problem statement
Calculate total water hardness in mg/L (ppm) as CaCO3 from EDTA titration data, classify the water, and optionally calculate the percentage contributions of temporary and permanent hardness.

## Formula
`Hardness = (V × M × 100000) / S`

- `V`: EDTA volume (mL)
- `M`: EDTA molarity (mol/L)
- `S`: water sample volume (mL)

Percentage contribution = (individual hardness / sum of temporary and permanent hardness) × 100.

The program uses the common classification: soft (0–60), moderately hard (above 60–120), hard (above 120–180), and very hard (above 180 mg/L as CaCO3).

## Algorithm
1. Read sample volume, EDTA volume, and EDTA molarity.
2. Validate that sample volume is positive and other inputs are non-negative.
3. Apply the given formula to calculate total hardness.
4. Display the hardness and its category.
5. If requested, read temporary and permanent hardness and calculate their percentage contributions.

## Flowchart
```mermaid
flowchart TD
 A([Start]) --> B[/Read S, V and M/]
 B --> C{S > 0 and V,M >= 0?}
 C -- No --> X[Display input error]
 C -- Yes --> D[Hardness = V*M*100000/S]
 D --> E[Display hardness category]
 E --> F{Calculate contributions?}
 F -- Yes --> G[/Read temporary and permanent hardness/]
 G --> H[Calculate both percentages]
 H --> I([End])
 F -- No --> I
 X --> I
```

## Source code
Compile `main.cpp` using a C++17 compiler.

## Test cases (illustrative)
| Test | S (mL) | V (mL) | M (mol/L) | Expected hardness |
|---|---:|---:|---:|---:|
| 1 | 50 | 5 | 0.01 | 100.00 mg/L — Moderately hard |
| 2 | 50 | 10 | 0.01 | 200.00 mg/L — Very hard |
| 3 | 100 | 3 | 0.01 | 30.00 mg/L — Soft |

For the optional part, temporary = 60 and permanent = 40 mg/L gives 60% and 40%.

## Chemistry concept
EDTA forms stable complexes with calcium and magnesium ions that cause water hardness. The amount of EDTA used in titration is related to the amount of hardness-producing ions in the sample.

## Conclusion / engineering application
The program estimates water hardness and classifies water quality. This is useful in water treatment, boiler-feed-water monitoring, and deciding whether softening is required.
