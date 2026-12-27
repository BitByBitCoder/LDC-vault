---
tags: [maths, ldc, medium-priority, gaps-2026]
priority: 🟡 MEDIUM
---

← [[00 Maths Vault Index]]

# Nov–Dec 2026 Gap Patch

> [!abstract] 🟡 MEDIUM · Fills the sub-types in the DST, Irrigation & WR and School Education (PE) papers that notes 01–14 do not cover · Target accuracy **85%+** · Budget **1.5 days**
> Study after 01–09 are above 90%. Each section lists the missing formula first, then the real questions. Every answer below was recomputed, not copied from the printed keys.

## Core formulas

| Concept | Formula | Quick example / shortcut |
|---|---|---|
| Equilateral triangle area | (√3/4) a² | a = 28 → 196√3 |
| Sphere | V = (4/3)πr³ ; SA = 4πr² ; V/SA = r/3 | r/3 = 27 → 81 |
| Cylinder | V = πr²h | Compare ratios |
| Diagonals of n-gon | n(n−3)/2 | 12 sides → 54 |
| Depression / elevation | Distance = h / tan θ | 100 m: 100√3 (30°), 100/√3 (60°) |
| Unit digit of aⁿ | Cycle of last digit, use n mod 4 | 7: 7, 9, 3, 1 |
| Division check | Dividend = divisor × quotient + remainder | 556 × 17 + 7 = 9,459 |
| Cuts and pieces | Cuts = pieces − 1 | 24 m ÷ 3 m → 8 pieces → 7 cuts |
| x% more efficient | New time = old time / (1 + x/100) | 20 / 1.25 = 16 |
| Mixed workers | Add 1-day rates | 1/6 + 1/12 + 1/24 |
| Replace and refill | Remove v from total T: keeps (1 − v/T) of each part | Milk left = 5x/8 − 10 |
| Chain ratio | Convert everything to one unit (boys) | 16 men = 40 boys |
| √(a + 2√b) | Find p + q = a, pq = b → √p + √q | √(8+2√15) = √5 + √3 |
| Rationalise | Multiply by the conjugate | (√3+1)/(√3−1) = 2 + √3 |

## Visual

```text
 Depression angles from a 100 m tower          Replace-and-refill (milk 5 : water 3, total T)
        T                                       remove 16 L  → milk −10, water −6
        |\ 60°      30°                         refill 16 L water → total back to T
      100 \   \                                milk left = 5T/8 − 10 = 15T/32  → T = 64
        |__\___\__
        0  A    B      OA = 100/√3 · OB = 100√3
        car moves AB = 100√3 − 100/√3 = 200/√3
```

## Past-paper Q&A

Cover the last two columns, solve, then reveal. Sorted easy → hard (block learning), then re-shuffle for interleaved review. The section name tells you which older note to revise alongside it.

### Mensuration add-ons

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | Perimeter of a square is 64 cm. Area? · PE | ⭐ | \|\|256 cm²\|\| | \|\|Side 16 → 16²\|\| |
| 2 | Rectangle: each side +20%. % increase in area? · PE | ⭐ | \|\|44%\|\| | \|\|1.2 × 1.2 = 1.44\|\| |
| 3 | Right triangle, hypotenuse 30 cm, one side 18 cm. Area? · PE | ⭐⭐ | \|\|216 cm²\|\| | \|\|Other side √(900−324) = 24 → ½ × 18 × 24\|\| |
| 4 | Equilateral triangle, side 28 cm. Area? · DST | ⭐⭐ | \|\|196√3 cm²\|\| | \|\|(√3/4) × 28² = (√3/4) × 784\|\| |
| 5 | Volume of a sphere ÷ its surface area = 27 cm. Radius? · DST | ⭐⭐ | \|\|81 cm\|\| | \|\|V/SA = r/3 → r = 81\|\| |
| 6 | Cylinders: volumes 3 : 8, heights 2 : 3. Ratio of radii? · I&WR | ⭐⭐⭐ | \|\|3 : 4\|\| | \|\|r² ratio = (3/8)×(3/2) = 9/16 → 3 : 4\|\| |

### Heights and distances

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | Tower height : shadow = √3 : 1. Sun's elevation? · DST | ⭐ | \|\|60°\|\| | \|\|tan θ = √3\|\| |
| 2 | At 129 m from a cliff's foot the elevation of its top is 30°. Height? · PE | ⭐⭐ | \|\|43√3 m\|\| | \|\|129 × (1/√3) = 43√3\|\| |
| 3 | From a 100 m tower a car's angle of depression changes 30° → 60° as it approaches. Distance travelled? · I&WR | ⭐⭐⭐ | \|\|200/√3 m\|\| | \|\|100√3 − 100/√3 = 100(3−1)/√3\|\| |

### Number system add-ons

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | Dividing 9,459 by a number: quotient 556, remainder 7. Divisor? · PE | ⭐ | \|\|17\|\| | \|\|Dividend = divisor × quotient + rem → 9,452/556\|\| |
| 2 | Number to add to 345,670 to make it divisible by 6? · DST | ⭐⭐ | \|\|2\|\| | \|\|Even; digit sum 25 → need 27 → add 2\|\| |
| 3 | Least number to add to 4,523 to make a perfect square? · DST | ⭐⭐ | \|\|101\|\| | \|\|67² = 4,489 · 68² = 4,624 → 101\|\| |
| 4 | A 24 m rope is cut every 3 m. Number of cuts? · I&WR | ⭐⭐ | \|\|7\|\| | \|\|8 pieces → 7 cuts (fence-post)\|\| |
| 5 | Unit digit of 7⁹⁵ − 3⁵⁸? · DST (source text garbled; read as powers) | ⭐⭐⭐ | \|\|4\|\| | \|\|7 cycle 7,9,3,1: 95 mod 4 = 3 → 3 · 3 cycle 3,9,7,1: 58 mod 4 = 2 → 9 · 13 − 9 = 4\|\| |

### Time and work add-ons

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | Sawma finishes in 20 days. Mawia is 25% more efficient. Days for Mawia? · DST | ⭐⭐ | \|\|16\|\| | \|\|20 / 1.25\|\| |
| 2 | A does a job in 15 days. B is 20% more efficient. Days for B? · PE | ⭐⭐ | \|\|12½\|\| | \|\|15 / 1.2\|\| |
| 3 | 2 men: 3 days · 3 women: 4 days · 4 children: 6 days. 1 man + 1 woman + 1 child together? · I&WR | ⭐⭐⭐ | \|\|24/7 days\|\| | \|\|1/6 + 1/12 + 1/24 = 7/24\|\| |

### Mixture and chain ratios

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | Milk : water = 5 : 3. 16 L removed and replaced by water → 15 : 17. Initial quantity? · I&WR | ⭐⭐⭐ | \|\|64 L\|\| | \|\|Milk left = 5x/8 − 10 = (15/32)x → x = 64\|\| |
| 2 | 90 L, milk : water = 2 : 1. Water to add to make 1 : 2? · PE | ⭐⭐ | \|\|90 L\|\| | \|\|60 milk : 30 water → water must be 120\|\| |
| 3 | 6 women = 9 boys · 6 men = 15 boys · 21 girls = 20 women. Girls equal to 16 men? · I&WR | ⭐⭐⭐ | \|\|28\|\| | \|\|16 men = 40 boys · 20 women = 30 boys = 21 girls → 40 boys = 28 girls\|\| |
| 4 | x : y = 4 : 7, y : z = 9 : 7, x = 72. z? · DST | ⭐⭐ | \|\|98\|\| | \|\|Make y equal: 36 : 63 : 49 → ×2 → z = 98\|\| |
| 5 | Sanga + Rini invest ₹45,700; Sanga's share of ₹5,000 profit = ₹1,900. His investment? · DST | ⭐⭐ | \|\|₹17,366\|\| | \|\|45,700 × 1,900/5,000\|\| |
| 6 | Sum split among A, B, C, D = 5 : 2 : 4 : 3. C gets ₹2,000 more than D. B's share? · PE | ⭐⭐ | \|\|₹4,000\|\| | \|\|1 part = ₹2,000 → B = 2 × 2,000\|\| |
| 7 | X ₹25,000 from start; Y ₹30,000 joins after 8 months; profit after 2 years ₹18,000. X's share? · PE | ⭐⭐⭐ | \|\|₹10,000\|\| | \|\|25×24 : 30×16 = 600 : 480 = 5 : 4 → 18,000 × 5/9\|\| |

### Surds, equations and averages

| # | Question | Difficulty | Answer | Method |
|---|---|---|---|---|
| 1 | √(8 + 2√15)? · DST | ⭐⭐ | \|\|√5 + √3\|\| | \|\|Find a + b = 8, ab = 15 → 5, 3\|\| |
| 2 | (√3 + 1)/(√3 − 1)? · PE | ⭐⭐ | \|\|2 + √3\|\| | \|\|(√3+1)²/2 = (4+2√3)/2\|\| |
| 3 | x = (√5+1)/(√5−1), y = (√5−1)/(√5+1). x² + y²? · I&WR (source symbols garbled; read as √5) | ⭐⭐⭐ | \|\|7\|\| | \|\|x + y = 3, xy = 1 → 9 − 2\|\| |
| 4 | 3x ÷ [1 + 1/(1 + x/(1−x))] = 3. x? · PE | ⭐⭐⭐ | \|\|1\|\| | \|\|1 + x/(1−x) = 1/(1−x) → bracket = 2 − x → 3x = 3(2−x)\|\| |
| 5 | 27² − x² = 4,132 − 3,764. x? · PE | ⭐⭐ | \|\|19\|\| | \|\|729 − 368 = 361\|\| |
| 6 | 60 ÷ 5 × (16 − 8 ÷ 2) ÷ 4? · PE | ⭐⭐ | \|\|36\|\| | \|\|12 × 12 ÷ 4\|\| |
| 7 | Average of 5 numbers = 39; first two avg 34; last two avg 32. Third? · PE | ⭐⭐ | \|\|63\|\| | \|\|195 − 68 − 64\|\| |
| 8 | Avg of 20 numbers is 0. At most how many can be > 0? · PE | ⭐⭐ | \|\|19\|\| | \|\|One large negative balances the rest\|\| |
| 9 | Avg of two numbers 13; √(product) = 12. Difference? · DST | ⭐⭐ | \|\|10\|\| | \|\|Sum 26, product 144 → 8 and 18\|\| |
| 10 | Avg of 8 persons rises 1.5 kg when a 60 kg person is replaced. New person? · I&WR | ⭐⭐ | \|\|72 kg\|\| | \|\|60 + 8 × 1.5\|\| |

## Exam Trap ⚠️

> [!warning] Exam Trap ⚠️
> - **Cuts ≠ pieces.** A 24 m rope in 3 m pieces needs 7 cuts.
> - **More efficient** → time **divides** by (1 + x/100); don't subtract x% from the days.
> - Unit digits: reduce the power with **mod 4** (a remainder of 0 means use the 4th value in the cycle).
> - Depression angle is measured from the **horizontal** at the top, so the ground distance is h / tan θ.
> - Replace-and-refill: only the **removed part** loses milk; the total stays the same.
> - A few printed texts are garbled in the source PDFs (7⁹⁵ − 3⁵⁸, the √5 question). Confirm the symbols against the original paper.

---
← [[18 Counting and Selection Restricted]]  |  [[20 Index and Tracker Updates]] →  |  Formulas: [[15 Master Formula Sheet]]  |  Log score: [[16 Accuracy Tracker]]
