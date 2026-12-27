# Pauli ray schedules

Status `PASS` on the host

## Purpose and intended behavior

Check whether a two-issue machine with four-cycle scalar operations can attain
the work and dependence bounds for three ways of rotating one 28-sample ray.
The input is a fixed set of schedules in [Pauli.idric](Pauli.idric).
Report work, dependence span and last result time for each. A bad schedule
or an accepted negative control must make the program fail.

## Type-system sketch

An `Issue` names a scalar result, its proposed start cycle and the names of
its direct predecessors. Use `Number` for nonnegative cycles and counts.
The proposed order of issue may differ from the topological order in the list.

- `check_schedule : List Issue → Maybe Timing` checks capacity and dependencies.
- A predecessor contributes its actual completion and its earliest completion
  with unlimited issue width. Compare the proposed start with the latest actual
  predecessor finish. Add four to that start for scheduled completion and to
  the latest predecessor span for the unlimited-width span. Inputs start ready.
- Refuse duplicate or unresolved results, premature consumers and three issues
  at once. The final result must meet the larger of the two lower bounds.
- Only `main` and its reporting helpers perform I/O. The host needs lists,
  integer arithmetic, text output and an exit status.

## Idriç attempt

The [Idriç compiler](https://github.com/isomorphisms/Idric/commit/5601ad395c852602f680c953903ddfb019b6ae7f)
from [artifact 16813738491](https://github.com/isomorphisms/Idric/actions/runs/49402284305/artifacts/16813738491)
ran on Debian 13 x86-64 with Chez Scheme 10.4.1. The inner tar SHA-256 is
`c229f27f18fa6748254fda8b12cc99a37f7ce63dbe2552c5f6d9a2ff24fef4c6`.
With this example directory as the source root, the compiler arguments were
`--build-dir <build-directory> -o pauli Pauli.idric`, where the build directory
is an absolute path outside the source tree. Run its `exec/pauli` directly to
see the program's exit status.

## Result and evidence boundary

Compilation and the executable both returned 0. The executable printed

```text
independent work=336 span=16 bound=171 finish=171
incremental work=96 span=124 bound=124 finish=124
indexed work=177 span=20 bound=92 finish=92
PASS schedules and negative controls
```

Moving the first y increment to cycle 15 uses an operand one cycle early.
Moving the last x increment to 116 competes with both y and z increments.
The checker rejected each despite unchanged work and final completion time.
Changing the first control back to the legal cycle 16 in a temporary copy
made the executable return 1.

These schedules assume unlimited registers and free input availability. The
check establishes no Arm instruction selection, floating-point equivalence
or physical performance.

## Fallback and language work

The first draft used an unavailable `pred` and integer division on `Number`,
which lacks an `Integral` instance. Using `minus` and counting issue pairs by
structural recursion sufficed. No language change or fallback was needed.
