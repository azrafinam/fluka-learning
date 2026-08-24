# 2. First FLUKA Run

After installation, the first test used the example input distributed with FLUKA.

## 2.1 Find the examples

The installed examples are under:

```text
/usr/local/fluka/examples
```

For example:

```text
/usr/local/fluka/examples/example.inp
```

A separate working directory was created:

```bash
mkdir -p ~/fluka_work
cd ~/fluka_work
```

The example input was copied into that directory as `example.inp`.

## 2.2 Run the input

The FLUKA run script was used as follows:

```bash
rfluka example
```

The input name is supplied without the `.inp` extension.

`rfluka` prepares the run directory, invokes the FLUKA executable, handles random-number seeds, and moves relevant output files back to the working directory.

## 2.3 Successful run

After the neutron data library was installed, the run completed through five cycles and ended with:

```text
End of FLUKA run
```

The working directory contained files such as:

```text
example001.err
example001.log
example001.out
example001_fort.47
example001_fort.48
example001_fort.49
example001_fort.50
example001_fort.51
...
ranexample001
```

The exact set of files depends on what the input produces and how many cycles are requested.

## 2.4 What is a cycle?

A FLUKA run can be divided into cycles. Each cycle provides an independent statistical sample that can be combined for the final result. The example used multiple cycles, which is why files with suffixes such as `001`, `002`, and so on appeared.

The important distinction is:

```text
primary histories = particle histories simulated
cycles            = separate run batches used by the scoring/run workflow
```

They are related but are not the same concept.
