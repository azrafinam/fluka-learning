# 7. Monte Carlo Statistics

FLUKA is a Monte Carlo particle-transport code. Its results are statistical estimates obtained from simulated particle histories.

## Number of histories

The example contains:

```text
START       100000.0
```

so 100,000 primary histories are requested.

A primary history begins with one primary particle from the source. That particle may generate many secondary particles during transport. The number of transported particles can therefore be much larger than the number of primary histories.

## Statistical uncertainty

For ordinary Monte Carlo estimates, statistical uncertainty generally decreases approximately as:

```text
sigma ∝ 1 / sqrt(N)
```

where `N` is the number of statistically useful histories.

Increasing the number of histories improves statistical precision but requires more computation.

For example, increasing the histories by a factor of 10 changes the statistical scale by:

```text
1 / sqrt(10) ≈ 0.316
```

So the uncertainty is roughly 31.6% of its previous value, assuming the other conditions are comparable.

## Cycles

FLUKA runs can be divided into cycles. The example generated files such as:

```text
example001_...
example002_...
example003_...
```

for its five cycles.

Cycles are useful for statistical treatment and for managing longer calculations. They should not be confused with individual primary histories.

## Practical implication

A simulation result should be reported together with appropriate statistical uncertainty rather than as an exact deterministic number. Increasing histories is one way to reduce uncertainty, while variance-reduction methods can improve efficiency for difficult transport problems.
