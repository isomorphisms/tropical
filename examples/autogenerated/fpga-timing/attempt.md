# FPGA timing models

Status **PASS** on Debian 13 x86-64

## Purpose and intended behavior

Reproduce the [six FPGA4Fun cases](../../../fpga/README.md) and test where a
single arrival time loses information. Compute the outputs of the models
from their inputs. A different result or a missing event must fail the run.

## Type-system sketch

* A CNC `State` contains signed integer velocity and position. A clock
  update selects the old or updated speed for position. Compare both traces,
  including the identity relating their difference to the velocity change.
* For a counter, propagate the latest input arrival through each carry stage
  in abstract delay units. For SDRAM, `column_edge` returns a command edge
  from a positive clock period in ns and the edge of an available request.
* DDS uses whole sample indices to identify the table addresses and the
  interpolation fraction at a join. Equal arrival times need equal sample
  indices. Check both this condition and an integer DAC result.
* For a debouncer use maximal runs of disagreement, delimited by at least
  one matching observation. For the scope use the first rising crossing
  after enough samples have accumulated. Both can have no output event.
* Use `Number` for indices and cycles and `Maybe Number` for an optional
  event. No function combines time in different units. Only the test driver
  does I/O. No hardware interfaces are required.

## Idriç attempt

[Fabric.idric](Fabric.idric) uses the same
[Idriç revision](https://github.com/isomorphisms/Idric/commit/5601ad395c852602f680c953903ddfb019b6ae7f)
as the [processor checks](../event-times/attempt.md), with Chez Scheme
10.4.1 on Debian 13 x86-64. In this example directory the compiler arguments
are `-Werror -o fpga Fabric.idric`. Run the resulting `build/exec/fpga`
directly. Verification sets `--build-dir` to a fresh directory outside the
tree and runs its `exec/fpga`.

## Result and evidence boundary

All 30 checks passed and the executable returned 0. Four separately compiled
edits to the source returned 1 when run.

| Single edit | First detected difference |
| --- | --- |
| Feed updated speed into both position calculations | Clocked position reaches 15 instead of 10 at tick 5 |
| Use a two-stage delay in the aligned DDS case | Both paths still have data at 3, with sample indices (0,1) |
| Change the SDRAM precharge minimum from 21 ns to 20 ns | First READ shifts from edge 5 to 4 at 100 MHz |
| Accept runs of 65,535 mismatches | A run one sample short incorrectly produces an event |

These are arithmetic checks. The program does not synthesize RTL, model
clock uncertainty or measure a device.

## Fallback and language work

The first draft used the reserved word `choice` as a parameter. Renaming
it to `convention` resolved the parser error. No language change or
fallback was needed.
