# G. Fibonacci Relationships

This chapter answers one question: why do 0.382, 0.5, and 0.618 keep showing up in Elliott wave material, and how are they actually used in wave counting?

## How the Fibonacci sequence connects to wave counts

The Fibonacci sequence is a series in which each term equals the sum of the two before it: 1, 1, 2, 3, 5, 8, 13, 21, 34, and so on.

Elliott noted in *The Wave Principle* that the wave count of a complete cycle matches this sequence: five impulse waves plus three corrective waves make eight. One level down, the impulse still breaks into five sub-waves and the correction into three. Combining two full cycles produces numbers like 13 and 21, and Elliott treated this match as key evidence for the theory.

The ratio of consecutive terms converges toward \(0.618\) as the terms get larger, for example \(21 \div 34 \approx 0.618\). This ratio is the golden ratio.

Several ratios derived from the golden ratio recur throughout wave analysis: \(1 - 0.618 = 0.382\), \(0.618^2 \approx 0.382\), the reciprocal \(1 \div 0.618 \approx 1.618\), and the further derivation \(1.618^2 \approx 2.618\). These five numbers, \(0.382\), \(0.5\), \(0.618\), \(1.618\), and \(2.618\), are the most commonly cited set in wave ratio analysis.

## Common Fibonacci relationships in wave analysis

The table below lists the ratios most often cited in practice. They describe statistical tendencies, not formulas that hit their mark every time.

| Wave relationship | Common ratio | Notes |
|---|---|---|
| Wave 2 retraces wave 1 | \(0.5\) to \(0.618\) | A common correction depth. Shallower or deeper retracements do not violate the rules, they are just less common |
| Wave 3 to wave 1 | \(1.618\) times, up to \(2.618\) times when extended | When wave 3 shows a clear extension, its length often falls near a Fibonacci multiple of wave 1 |
| Wave 4 retraces wave 3 | \(0.382\) | Usually shallower than the wave 2 retracement, one common expression of the guideline of alternation |
| Wave 5 to wave 1 (when wave 3 is extended) | \(0.618\) to \(1\) | Chapter C already mentioned this guideline. Here is the ratio it comes from |
| Corrective wave C to A (zigzag) | \(1\) times or \(1.618\) times | C equals A in length, or C is clearly longer than A |
| Corrective wave B to A | \(0.382\) to \(0.618\) (flat), possibly over \(1\) (expanded flat) | B exceeding the start of A is a hallmark of the expanded flat |

## A worked example

Suppose wave 1 rises from 100 to 150, a gain of 50. Multiplying that gain by \(0.618\) gives \(50 \times 0.618 \approx 31\), and subtracting it from the 150 high gives about 119. Using \(0.5\) instead gives 125, so wave 2's target zone runs roughly from 119 to 125 rather than one precise decimal price.

Wave 3 is estimated the same way, but the base is wave 1's length multiplied by \(1.618\). With the same 50-point gain, if wave 3 is measured from wave 2's low, its typical length comes out near \(50 \times 1.618 \approx 81\). Again, this is a common range, not a guaranteed value.

## A target zone, not a target price

Each ratio maps to a price level, but analysts do not rely on a single ratio in practice. The usual approach plots several derived ratios on the chart, and the zone where they overlap or cluster is called the target zone.

For example, if wave 1's \(0.618\) retracement lands close to the \(0.382\) retracement of a larger degree, that overlap gets more attention than either ratio alone.

Treating a Fibonacci ratio as an exact target price causes problems, because markets do not stop precisely at a decimal price. Thinking in terms of a target zone, a price band framed by several ratios, fits the statistical nature of the tool better than fixating on one number.

<svg viewBox="0 0 600 300" role="img" aria-label="Diagram of wave 2 retracing into the 0.5 to 0.618 golden ratio target zone after the wave 1 advance">
  <polyline points="60,250 300,60 450,165" stroke="#5c7cfa" stroke-width="3" fill="none" />
  <text x="290" y="50" fill="#e8590c" font-size="20">1</text>
  <text x="455" y="185" fill="#e8590c" font-size="20">2</text>
  <line x1="60" y1="133" x2="550" y2="133" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <line x1="60" y1="155" x2="550" y2="155" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <line x1="60" y1="177" x2="550" y2="177" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <text x="555" y="137" fill="#adb5bd" font-size="14">0.382</text>
  <text x="555" y="159" fill="#adb5bd" font-size="14">0.5</text>
  <text x="555" y="181" fill="#adb5bd" font-size="14">0.618</text>
</svg>

*Diagram: after wave 1 rises from low to high, wave 2's retracement low falls between the \(0.5\) and \(0.618\) dashed lines. This band is the common target zone for wave 2.*

!!! note "How this compares to patterns you already know"
    The lines drawn by the Fibonacci retracement tool in charting software are exactly these retracement ratios. Conventional technical analysis usually treats them as standalone support and resistance levels. Elliott wave analysis asks one more question: which wave is this retracement, and does it relate to the ratios of the surrounding waves?

## Being honest

The backtesting support for these ratios is thinner than it looks. More than ten ratios are commonly cited (\(0.236\), \(0.382\), \(0.5\), \(0.618\), \(0.786\), \(1\), \(1.272\), \(1.618\), \(2\), \(2.618\), and others), and with that many candidates, price can barely avoid landing near one of them. That makes a "hit" look more common than it really is.

Another factor that is harder to rule out is self-fulfillment: so many traders place orders at the same ratio levels that those prices attract buying and selling on their own, producing a reaction nearby. That is a different claim from "the theory correctly describes market psychology," yet it produces a similar-looking chart. Mixed together, these two factors make it hard to cleanly test how well Fibonacci ratios actually work.

## Chapter summary

- The Fibonacci sequence's ratio converges to the golden ratio \(0.618\), the mathematical source of wave ratio analysis
- Wave 2 often retraces \(0.5\) to \(0.618\) of wave 1, wave 3 is often \(1.618\) times wave 1, and wave 4 often retraces \(0.382\) of wave 3
- Corrective waves A, B, and C follow their own customary ratios, which differ between zigzags and flats
- Think in terms of a target zone rather than a target price. Only the overlap of several ratios deserves real attention
- Limited backtesting support, combined with the self-fulfilling effect of widespread use, makes this tool's effectiveness hard to verify cleanly

## Next chapter

Chapter H folds these rules and ratios into a repeatable wave-counting workflow, and lists the most common counting mistakes.
