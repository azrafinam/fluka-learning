# FLUKA Learning Notes

A practical record of learning FLUKA for Monte Carlo particle transport simulations on GNU/Linux.

These notes document the installation and first simulations carried out while learning FLUKA, with emphasis on understanding the software rather than treating the input syntax as a collection of commands to memorize.

## Contents

- [Installation](01-installation/README.md)
- [First run](02-first-run/README.md)
- [Linux concepts](03-linux-concepts/README.md)
- [FLUKA input structure](04-input-structure/README.md)
- [Geometry and materials](05-geometry-and-materials/README.md)
- [Scoring](06-scoring/README.md)
- [Monte Carlo statistics](07-monte-carlo-statistics/README.md)
- [Example: proton-irradiated beryllium target](examples/beryllium-target/README.md)
- [Troubleshooting](notes/troubleshooting.md)

## Environment

- GNU/Linux (Ubuntu)
- FLUKA 4-5.2
- GNU Fortran 13.3.0
- FLUKA build: `gfor9`
- Point-wise neutron data: JEFF-3.3

## Installation location

The packaged FLUKA installation used here is under:

```text
/usr/local/fluka
```

The main directories are:

```text
/usr/local/fluka/bin       executables and utilities
/usr/local/fluka/data      physics data
/usr/local/fluka/examples  example input files
```

The simulation workspace is separate:

```text
~/fluka_work
```

## Scope

This is a learning repository, not a replacement for the official FLUKA manual. Card syntax, physics models, and advanced scoring options should be checked against the documentation for the installed FLUKA release.
