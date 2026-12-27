---
tags: [maths, ldc, high-priority, pnc, gaps-2026]
priority: 🔴 HIGH
---

← [[00 Maths Vault Index]]

# Counting and Selection — Restricted Cases

> [!abstract] 🔴 HIGH (upgraded from 🟡) · ≈7% of arithmetic in the latest 3 papers · Target accuracy **90%+** · Budget **1 day**
> All three Nov–Dec 2026 papers had 1–2 counting questions. They were not plain nPr / nCr: they used **repeated letters, "next to", "at the ends", and two-group committees**. Do [[12 Permutation Combination Probability and Sets]] first.

## Core formulas

| Concept | Formula | Quick example / shortcut |
|---|---|---|
| Repeated letters | n! / (p! · q! …) | MIZORAM → 7!/2! = 2,520 |
| "Always together" | Glue them as 1 unit → (n−k+1)! × k! | PENCIL, NE together → 5! × 2! = 240 |
| "Never together" | Total − together | DESIGN vowels: 720 − 240 = 480 |
| Fixed ends | (ways to fill ends) × (rest)! | DESIGN vowels at ends: 2! × 4! = 48 |
| Two-group committee | aC·b × cC·d | 7C4 × 9C5 = 4,410 |
| One person fixed in | nC(r) → (n−1)C(r−1) | 3 from 8, A in → 7C2 = 21 |
| Diagonals of n-gon | n(n−3)/2 | 12 sides → 54 |
| Neither (sets) | Total − (A + B − Both) | 50 − 45 = 5 |
| Two dice, sum 7 | 6/36 | = 1/6 |

## Visual

```text
 PENCIL, N next to E          DESIGN, vowels at both ends
 ┌────┐                        E ▢ ▢ ▢ ▢ I     ← 2! ways to place E, I
 │ NE │ P  C  I  L             └─ 4! ─┘
 └────┘                        2! × 4! = 48
 5 units → 5!  × 2! (NE / EN)
 = 120 × 2 = 240
```

## Past-paper Q&A

Cover the last two columns, solve, then reveal. Sorted easy → hard (block learning), then re-shuffle for interleaved review.

### From the Nov–Dec 2026 papers

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | Ways to choose a committee of 4 from 8 people? · PE | ⭐ | \|\|70\|\| | \|\|8C4 = 8·7·6·5 / 24\|\| |
| 2 | Letters of MIZORAM arranged? · DST | ⭐⭐ | \|\|2,520\|\| | \|\|7 letters, M twice → 7!/2!\|\| |
| 3 | Letters of DESIGN arranged so the vowels sit at the two ends? · PE | ⭐⭐ | \|\|48\|\| | \|\|Vowels E, I at ends: 2! × 4! = 2 × 24\|\| |
| 4 | Letters of PENCIL arranged so that N is always next to E? · I&WR | ⭐⭐ | \|\|240\|\| | \|\|Glue NE → 5 units: 5! × 2! = 120 × 2\|\| |
| 5 | Committee of 4 doctors and 5 nurses from 7 doctors and 9 nurses? · DST | ⭐⭐⭐ | \|\|4,410\|\| | \|\|7C4 × 9C5 = 35 × 126\|\| |
| 6 | 50 students: 30 cricket, 25 football, 10 both. Play neither? · PE | ⭐⭐ | \|\|5\|\| | \|\|Either = 30+25−10 = 45 → 50−45\|\| |
| 7 | A polygon has 54 diagonals. Sides? · I&WR | ⭐⭐⭐ | \|\|12\|\| | \|\|n(n−3)/2 = 54 → n² − 3n − 108 = 0 → n = 12\|\| |

### Pattern drills (my own)

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 8 | Letters of APPLE arranged? | ⭐⭐ | \|\|60\|\| | \|\|5!/2!\|\| |
| 9 | Letters of LEADER arranged? | ⭐⭐ | \|\|360\|\| | \|\|6!/2! (E twice)\|\| |
| 10 | Letters of DESIGN with the two vowels **together**? | ⭐⭐⭐ | \|\|240\|\| | \|\|Glue EI → 5 units: 5! × 2!\|\| |
| 11 | Letters of DESIGN with the vowels **never** together? | ⭐⭐⭐ | \|\|480\|\| | \|\|720 − 240\|\| |
| 12 | Choose 3 from 8 people when A must be included? | ⭐⭐ | \|\|21\|\| | \|\|Fix A → 7C2\|\| |
| 13 | 3 men and 2 women from 6 men and 5 women? | ⭐⭐ | \|\|200\|\| | \|\|6C3 × 5C2 = 20 × 10\|\| |
| 14 | Committee of 5 from 6 men and 4 women with exactly 2 women? | ⭐⭐⭐ | \|\|120\|\| | \|\|4C2 × 6C3 = 6 × 20\|\| |
| 15 | Two dice: P(sum = 7)? | ⭐⭐ | \|\|1/6\|\| | \|\|6 ways / 36\|\| |
| 16 | Bag: 5 red, 3 blue. Two drawn without replacement. P(both red)? | ⭐⭐⭐ | \|\|5/14\|\| | \|\|5C2 / 8C2 = 10/28\|\| |
| 17 | Letters of MISSISSIPPI arranged? | ⭐⭐⭐ | \|\|34,650\|\| | \|\|11! / (4! · 4! · 2!)\|\| |

## Exam Trap ⚠️

> [!warning] Exam Trap ⚠️
> - Count **repeated letters first**: MIZORAM has two M's, so 7! (5,040) is a wrong option.
> - "Next to / together" → glue, then multiply by the **inside** arrangements (× 2!).
> - "Vowels at the ends" → fill the ends **first**.
> - Two-group committee → **multiply** the choices; don't add them.
> - Diagonals: n(n−3)/2, not nC2 (that includes the sides).

---
← [[17 Data Interpretation Advanced]]  |  [[19 Nov-Dec 2026 Gap Patch]] →  |  Formulas: [[15 Master Formula Sheet]]  |  Log score: [[16 Accuracy Tracker]]
