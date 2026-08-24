# 5. Geometry and Materials

FLUKA geometry is easier to understand if three concepts are kept separate:

```text
BODY     = geometrical shape
REGION   = logical part of space
MATERIAL = physical substance
```

## Bodies

A body is a geometrical building block.

The example contains:

```text
RPP body1 ...
RPP body2 ...
RPP body3 ...
XYP body4 2.5
```

`RPP` defines a right parallelepiped. For example:

```text
RPP body3 -10.0 +10.0 -10.0 +10.0 0.0 +5.0
```

defines a rectangular volume bounded by:

```text
x: -10 to +10 cm
y: -10 to +10 cm
z:   0 to  +5 cm
```

so its dimensions are 20 cm × 20 cm × 5 cm.

`XYP body4 2.5` defines a plane at constant `z = 2.5 cm`.

## Regions

Regions are built from bodies using Boolean geometry expressions. Signs indicate which side of a body is selected; for the common RPP interpretation, `+body` selects the inside and `-body` selects the outside.

For example:

```text
regVA2    5     +body2 -body3
```

selects space inside `body2` and outside `body3`.

The beryllium target is split into two regions using the plane at `z = 2.5 cm`:

```text
regBE3    5     +body3 +body4
regBE4    5     +body3 -body4
```

This allows the upstream and downstream parts of the target to be scored separately even though they form one physical target.

## Materials

The example defines beryllium with:

```text
MATERIAL         4.0               1.848       5.0                    BERYLLIU
```

and assigns it to the two target regions:

```text
ASSIGNMAT  BERYLLIU   regBE3    regBE4
```

The other regions are assigned `BLCKHOLE` and `VACUUM`.

## Why split a physical object into several regions?

A single physical object can contain multiple FLUKA regions so that different parts can be treated or scored separately. This is useful for studying changes along a target, shielding stack, detector, or room geometry.

A useful mental model is:

```text
BODY
  ↓
shape used to construct geometry
  ↓
REGION
  ↓
defined part of space
  ↓
MATERIAL
  ↓
what physically occupies that region
```
