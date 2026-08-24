# Troubleshooting Notes

## `STOP CHINPF` when running `fluka` directly

Command:

```bash
/usr/local/fluka/bin/fluka
```

Result:

```text
STOP CHINPF
```

This happened because FLUKA was started without a simulation input. The normal workflow is to provide an input through the run script, for example:

```bash
rfluka example
```

## `No ranexample002 generated!`

An early run failed with:

```text
Error: No ranexample002 generated!
```

The important diagnostic was in `example001.err`:

```text
*** Pointwise neutron data directory /usr/local/fluka/data//neutron not existing.
Please download the neutron libraries...
Abort called from XSREAD reason Point wise neutron data not found
```

The problem was not the main FLUKA executable. The required point-wise neutron data had not yet been installed.

## Installing the neutron data

The FLUKA installation package does not include the point-wise neutron libraries because of their size. For the current FLUKA release, JEFF-3.3 is the default neutron library.

For the Debian package, installation is done with:

```bash
sudo dpkg -i fluka-pw-jeff-3.3_1-1_all.deb
```

The package populates:

```text
/usr/local/fluka/data/neutron/JEFF-3.3
```

After installing the library, the same `rfluka example` calculation completed successfully.

## Downloaded package vs installed files

A downloaded `.deb` file is an installation package. It does not need to remain in `~/Downloads` after installation if the package is no longer needed. The installed files are elsewhere, under locations determined by the package.

Deleting the downloaded `.deb` does not remove an already-installed package.

However, keeping the original package can be useful if the same exact package needs to be reinstalled later.

## Data files are not automatically discovered from arbitrary locations

Simply placing a neutron library package in `~/Downloads` does not make FLUKA use it. The package must be installed so that the required data appear in the directory expected by FLUKA.

The expected location in this installation is:

```text
/usr/local/fluka/data/neutron/
```

This is different from setting an arbitrary environment variable to point at a random download directory.

## Useful checks

Check the FLUKA installation:

```bash
ls /usr/local/fluka
```

Check executables:

```bash
ls -l /usr/local/fluka/bin/
```

Check data:

```bash
ls /usr/local/fluka/data
```

Check neutron libraries:

```bash
ls /usr/local/fluka/data/neutron
```

Check the run error:

```bash
cat example001.err
```

Check the end of the run log:

```bash
tail -50 example001.log
```
