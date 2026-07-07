# F. Degrees and Labeling

This chapter answers one question: on the same chart, why do some people call a swing "wave (3)" while others call it "wave iii"? Are the two people describing the same thing?

## Degree system: nine levels, largest to smallest

Elliott wave theory divides waves into nine degrees, ranked from largest to smallest. The time spans below come from the original literature's rough examples for the Dow Jones Industrial Average. They are not universal definitions: the same degree can span very different lengths on a different market or asset.

| Degree | Approximate time span (for reference only) |
|---|---|
| Grand Supercycle | centuries or more |
| Supercycle | decades |
| Cycle | several years to over a decade |
| Primary | months to years |
| Intermediate | weeks to months |
| Minor | weeks |
| Minute | days |
| Minuette | hours to a day |
| Subminuette | tens of minutes to hours |

In practice, almost no one actually counts all the way from Grand Supercycle down to Subminuette. The nine levels are listed here so you can see the full system. Day-to-day analysis only requires tracking three adjacent levels, and the next section explains why.

## Standard labeling conventions

Different degrees use different symbols so that two levels' "wave 3" are not confused on the same chart. The common convention groups the nine degrees into sets of three, cycling through Roman numerals, Arabic numerals, and lowercase Roman numerals. Within each set, brackets, parentheses, and no brackets distinguish the three degrees.

| Degree | Impulse wave labels | Corrective wave labels |
|---|---|---|
| Grand Supercycle | [I] [II] [III] [IV] [V] | [A] [B] [C] |
| Supercycle | (I) (II) (III) (IV) (V) | (A) (B) (C) |
| Cycle | I II III IV V | A B C |
| Primary | [1] [2] [3] [4] [5] | [A] [B] [C] |
| Intermediate | (1) (2) (3) (4) (5) | (A) (B) (C) |
| Minor | 1 2 3 4 5 | A B C |
| Minute | [i] [ii] [iii] [iv] [v] | [a] [b] [c] |
| Minuette | (i) (ii) (iii) (iv) (v) | (a) (b) (c) |
| Subminuette | i ii iii iv v | a b c |

This bracket convention is the most frequently cited version, from Frost and Prechter. Different analysts and charting software often deviate from it, and some platforms drop the brackets entirely, relying on color or chart layers to distinguish degrees instead. The point to remember is not which bracket belongs to which degree, but to use one consistent symbol per degree and never mix degrees within the same count.

In live trading, you really only need three adjacent levels: one degree larger than the one you are counting, to confirm where the bigger picture stands, the degree you are actually counting, and one degree smaller, to verify the sub-wave structure. Memorizing all nine sets of symbols does little for day-to-day analysis.

## What fractal nesting means in practice

Chapter B showed that zooming into wave 1 reveals another five-wave impulse inside it. Here the same idea extends across three levels. The same price move might be a single wave III on the monthly chart, a complete wave 1 through 5 on the weekly chart when you zoom in, and, zooming into wave 3 again, the actual wave i through v you are counting on the daily chart.

<svg viewBox="0 0 600 300" role="img" aria-label="Diagram of three nested wave degrees: the outer layer is labeled wave III, the middle layer 1 through 5, and zooming into wave 3 the inner layer i through v">
  <line x1="40" y1="25" x2="450" y2="25" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <line x1="40" y1="10" x2="40" y2="26" stroke="#adb5bd" stroke-width="1.5" />
  <line x1="450" y1="10" x2="450" y2="26" stroke="#adb5bd" stroke-width="1.5" />
  <text x="230" y="20" fill="#e8590c" font-size="20">III</text>
  <polyline points="40,260 120,190 160,215 320,60 360,100 450,50" stroke="#5c7cfa" stroke-width="3" fill="none" />
  <text x="125" y="180" fill="#e8590c" font-size="20">1</text>
  <text x="163" y="232" fill="#e8590c" font-size="20">2</text>
  <text x="300" y="50" fill="#e8590c" font-size="20">3</text>
  <text x="363" y="118" fill="#e8590c" font-size="20">4</text>
  <text x="453" y="42" fill="#e8590c" font-size="20">5</text>
  <rect x="150" y="50" width="180" height="175" fill="none" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <line x1="330" y1="150" x2="400" y2="180" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <rect x="395" y="155" width="180" height="130" fill="none" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <polyline points="400,270 430,230 445,245 500,175 515,195 560,165" stroke="#5c7cfa" stroke-width="3" fill="none" />
  <text x="432" y="222" fill="#e8590c" font-size="20">i</text>
  <text x="448" y="262" fill="#e8590c" font-size="20">ii</text>
  <text x="497" y="167" fill="#e8590c" font-size="20">iii</text>
  <text x="518" y="212" fill="#e8590c" font-size="20">iv</text>
  <text x="563" y="157" fill="#e8590c" font-size="20">v</text>
</svg>

*Diagram: the outer dashed box marks a wave III on the monthly chart. Zoomed in, it is wave 1 through 5 on the weekly chart, and zooming into wave 3 again (right-hand box) gives wave i through v on the daily chart. All three time frames exist at once, so the label must switch degree at each layer rather than reading "wave 3" all the way through.*

This is where wave counting disputes most often start. Two analysts stare at the same price move, one counting on the daily chart and one on the weekly chart, and both say "wave 3," but they mean different degrees. Deciding which degree a price move belongs to is itself subjective, with no anchor point every analyst agrees on, a point Chapter I revisits when it covers limitations and criticism.

## Chapter summary

- Nine degrees run from largest to smallest, from Grand Supercycle to Subminuette, with the time spans given only as rough references
- Labeling convention cycles through brackets, parentheses, and no brackets with Roman numerals, Arabic numerals, and lowercase Roman numerals, though analysts and software often differ
- Live analysis only needs three adjacent levels: one above, the current one, and one below, not all nine
- Fractal structure means the same move maps to different degree labels on different time frames, a common source of confusion in wave counting
- Deciding which degree a move belongs to is inherently subjective, with no absolute anchor

## Next chapter

Chapter G covers Fibonacci relationships: how the golden ratio is used to estimate retracement depth and price targets.
