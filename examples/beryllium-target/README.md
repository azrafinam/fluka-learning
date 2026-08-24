# Example: Proton-Irradiated Beryllium Target

This example is based on the installed FLUKA example used during the first successful simulation.

The calculation transports a proton beam into a beryllium target and scores charged-pion quantities and energy deposition.

## Input

The complete input is stored in [`example.inp`](example.inp).

## Beam

```text
BEAM         50.E+00                                                  PROTON
BEAMPOS          0.0       0.0     -50.0
```

The source is a 50 GeV proton beam starting at the specified position.

## Geometry

The beryllium target is represented by `body3`:

```text
RPP body3 -10.0 +10.0 -10.0 +10.0 0.0 +5.0
```

It is therefore 20 cm × 20 cm × 5 cm.

A plane at `z = 2.5 cm` divides the target into two regions:

```text
regBE3
regBE4
```

The two regions are both assigned beryllium.

A surrounding vacuum region and an external black-hole region complete the simplified geometry.

## Scoring

The input demonstrates several scoring methods:

- boundary-crossing pion fluence with `USRBDX`
- boundary current with `USRBDX`
- pion track-length fluence in the two target regions with `USRTRACK`
- Cartesian pion-fluence binning with `USRBIN`
- energy-deposition binning with `USRBIN`

## Run

From the directory containing `example.inp`:

```bash
rfluka example
```

The successful run completed five cycles and produced the corresponding output and scoring files.

## Why this example is useful

Although the geometry is simple, it demonstrates the basic FLUKA workflow:

```text
source
  ↓
geometry
  ↓
materials
  ↓
particle transport
  ↓
interactions and secondary particles
  ↓
scoring
  ↓
statistical result
```
