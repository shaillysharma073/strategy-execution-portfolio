# Practice case: choosing where to grow next

**Type:** Hypothetical scenario. The company, numbers and decisions are invented to show method.

## Problem
A small online retailer has one team, a $15K quarterly budget and three ideas: paid ads, a wholesale program, or a repeat-purchase (retention) program.

## Diagnosis
```mermaid
flowchart TD
  G[Revenue flat] --> N[New customers] & R[Repeat customers] & V[Order value]
  R --> R1[Few second purchases] --> Q[No follow-up after first order]
```

## Weighted scoring (1 to 5)
| Criterion | Weight | Paid ads | Wholesale | Retention |
|---|---|---|---|---|
| Revenue potential | 35% | 4 | 5 | 3 |
| Speed to learn | 25% | 5 | 2 | 4 |
| Cost and cash risk | 25% | 2 | 3 | 5 |
| Team capacity | 15% | 3 | 2 | 4 |
| **Weighted score** | | **3.60** | **3.30** | **3.90** |

```mermaid
%%{init: {'themeVariables': {'xyChart': {'plotColorPalette': '#14906f'}}}}%%
xychart-beta
  title "Weighted score by option (invented)"
  x-axis ["Paid ads", "Wholesale", "Retention"]
  y-axis "Score" 0 --> 5
  bar [3.6, 3.3, 3.9]
```

## Decision
Retention first, with a small paid test. **Status: recommendation only, not approved.**

## ROI scenarios for retention (cost $6K)
| Scenario | Added gross margin | ROI |
|---|---|---|
| Low | $4K | -33% |
| Base | $9K | 50% |
| High | $15K | 150% |

## Trade-off and kill criteria
Wholesale has more upside but is slower. Stop or redesign retention if the repeat rate has not moved after 8 weeks.

## Roadmap
Weeks 1-2 baseline and segments · 3-6 launch follow-up flows · 7-8 review and decide on scale.
