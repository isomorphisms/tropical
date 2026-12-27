# Event times

Status **PASS** on Debian 13 x86-64

## Purpose and intended behavior

Replay the [machine examples](../../../architectures/README.md) and
[PLC diagrams](../../../factories/README.md) with the same operations a reader
can do on paper. Print actual and expected results and exit unsuccessfully on a
disagreement. The examples are closed terms, with no input files.

## Type-system sketch

* A `Divider` has a reuse interval and a forwarding latency in cycles.
  `schedule : Divider → List Chain → Schedule` follows a fixed order
  and returns the starts and both operand-ready times. No chain can consume an unready operand.
  Permuting independent chains can change the last result.
* Keep POWER10 calculations in half-cycles. Zen 4 operates on whole counts
  with an explicit one-to-one mapping. The SIO read ends one cycle after
  both the core and divider are ready. Bus times are in microseconds.
* `Window` describes a half-open interval of seconds.
  `done_windows : Number → List Window → List Window → List Window`
  intersects high and low windows and discards intervals which end by the
  time the preset elapses. Inputs are ordered disjoint intervals on each wire.
  The second sequence uses millisecond offsets from a latched Run signal.
* Keep calculation pure. Only the test driver prints or exits. `Number`
  provides exact nonnegative arithmetic. Each example uses local units,
  without a type-level conversion between clocks. Equality compares all
  events, including the absence of pulses. No foreign interfaces.

## Idriç attempt

[EventTimes.idric](EventTimes.idric) targets the
[Idriç compiler](https://github.com/isomorphisms/Idric/commit/5601ad395c852602f680c953903ddfb019b6ae7f)
on Linux x86-64 with Chez Scheme 10.4.1. I used the Linux compiler package from
[the compiler build](https://github.com/isomorphisms/Idric/actions/runs/49402284305)
with archive SHA-256 `c229f27f18fa6748254fda8b12cc99a37f7ce63dbe2552c5f6d9a2ff24fef4c6`.
In this directory, give that compiler the arguments
`-Werror -o events EventTimes.idric`, then run the resulting `build/exec/events`.
The verification used a separate build directory via `--build-dir`.

## Result and evidence boundary

All 17 checks passed with executable status 0. Two separate edits each
produced status 1. Dropping the operand wait for chain A gave issue times
`[0,5,10,15]` for AAAA. Allowing equality at the reset edge produced a
spurious zero-length pulse `(3,3)`. The compiler's `-x main` mode printed
these failures but returned 0, so check the built executable's status.
Physical timings and PLC scans remain unmeasured.

## Fallback and language work

No fallback. The first version used integer division on `Number` and
couldn't resolve `Integral Nat`. The existing library's `divCeilNZ` with
a witness that each width is positive expresses the actual operation.
The 37-instruction case tests the rounding. No language extension is needed.
