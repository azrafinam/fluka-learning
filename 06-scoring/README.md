# 6. Scoring

A Monte Carlo transport calculation is useful only when a quantity of interest is extracted from the particle histories. FLUKA calls this process scoring.

## Tally

A tally can be thought of as an accumulated numerical measurement. During transport, particle histories contribute to a requested quantity and FLUKA accumulates those contributions.

For example:

```text
particle transport
       ↓
requested quantity
       ↓
accumulated score
```

A tally is therefore not necessarily a simple particle count. It can represent quantities such as fluence, energy deposition, current, or other observables.

## `SCORE`

`SCORE` provides region-based scoring of quantities defined by the card. The example uses:

```text
SCORE       ENERGY    BEAMPART
```

which requests energy-related scoring associated with the beam particle in the relevant regions.

## `USRBDX`

`USRBDX` is used for quantities associated with particles crossing a boundary between regions.

The example uses it to score charged pions crossing the boundary between `regBE3` and `regBE4`:

```text
USRBDX ... PIONS+- ... regBE3 regBE4 ... piFluenUD
```

Conceptually:

```text
regBE3
   |
   |  pion crosses boundary
   v
regBE4
```

A second `USRBDX` scores a current-type quantity for the same boundary.

The important distinction is:

```text
USRBDX → boundary crossing
```

## `USRTRACK`

`USRTRACK` scores track-length quantities inside a region.

The example scores charged-pion track-length fluence separately in `regBE3` and `regBE4`:

```text
USRTRACK ... regBE3 ... piFluenU
USRTRACK ... regBE4 ... piFluenD
```

Conceptually, if a particle travels a distance `L` inside a scoring volume `V`, its track contributes to a fluence estimate related to `L/V`, with the exact normalization determined by the FLUKA scoring definition.

The distinction is:

```text
USRBDX   → what crosses a boundary?
USRTRACK → what track exists inside a region?
```

## `USRBIN`

`USRBIN` divides a specified spatial volume into bins and scores a quantity in each bin.

The first `USRBIN` in the example scores charged-pion fluence:

```text
USRBIN ... PIONS+- ... piFluBin
```

The second scores deposited energy:

```text
USRBIN ... ENERGY ... Edeposit
```

The result is a spatial distribution rather than one number for the whole simulation.

## Mesh and tally are not the same thing

A useful distinction is:

```text
MESH  → where to score
TALLY → what to score
```

For example:

```text
USRBIN
   ↓
spatial bins
   ↓
ENERGY
   ↓
energy-deposition map
```

or:

```text
USRBIN
   ↓
spatial bins
   ↓
PIONS+-
   ↓
pion-fluence map
```

## Why spatial scoring matters

A single total fluence value cannot show where particles accumulate. A mesh can produce a distribution such as:

```text
low     medium     high
  .        +         #
  +        #         #
  .        +         .
```

The actual output is numerical and can be processed or visualized with tools such as Flair.

## Summary

| Card | Main idea |
|---|---|
| `SCORE` | region-based scoring |
| `USRBDX` | boundary-crossing scoring |
| `USRTRACK` | track-length scoring in a region |
| `USRBIN` | spatially binned scoring |

The choice of scoring card depends on both the physical quantity and where/how it needs to be measured.
