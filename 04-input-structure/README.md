# 4. FLUKA Input Structure

A FLUKA input file is a text file containing cards. Each card tells FLUKA something about the simulation: the beam, geometry, materials, physics options, scoring, random numbers, or run length.

The example used here follows this broad order:

```text
TITLE
BEAM / BEAMPOS
GEOBEGIN
    bodies
    regions
END
GEOEND
MATERIAL
ASSIGNMAT
physics settings
scoring
RANDOMIZE
START
STOP
```

The exact card syntax should always be checked against the manual for the installed FLUKA release.

## `TITLE`

Provides a descriptive title for the calculation.

## `BEAM`

Defines the primary beam. In the example:

```text
BEAM         50.E+00                                                  PROTON
```

The primary particle is a proton and the beam energy is 50 GeV in this input.

## `BEAMPOS`

Defines the initial beam position. The example uses:

```text
BEAMPOS          0.0       0.0     -50.0
```

This places the source at the specified Cartesian coordinates.

## Geometry section

`GEOBEGIN` starts the geometry definition. Bodies are created first and then combined into regions.

`GEOEND` terminates the geometry section.

## Materials

`MATERIAL` defines a material, while `ASSIGNMAT` assigns a material to one or more regions.

## Physics and scoring

Cards such as `EMFCUT`, `SCORE`, `USRBDX`, `USRTRACK`, and `USRBIN` control physics thresholds or what quantities are recorded.

## `RANDOMIZE`

Controls initialization of the random-number sequence used for the Monte Carlo calculation.

## `START`

Starts the transport calculation and specifies the number of primary histories for the run. In the example:

```text
START       100000.0
```

corresponds to 100,000 primary histories.

## `STOP`

Marks the end of the input.

## Primary vs secondary particles

The `BEAM` card defines the primary particle. During transport, interactions can create secondary particles. A proton striking a beryllium target, for example, can produce neutrons, photons, electrons, pions, and other reaction products depending on the physics and energy involved.

The scoring cards determine which of those transported particles are recorded for the quantities of interest.
