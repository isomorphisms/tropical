# tropical

[**Tropical mathematics papers**](papers/README.md) · [2016–2020 arXiv papers](papers/README.md#arxiv-papers-from-2016-to-2020) · [Catalogue](papers/catalogue.tsv)

Start with [Simon on min-plus arithmetic](https://repositorio.usp.br/bitstreams/90c8744e-1630-4831-af33-44c25a15610a#page=3), [Mikhalkin on amoebas](https://arxiv.org/pdf/math/0403015) and [Maclagan on tropical bases](https://arxiv.org/pdf/1207.1925#page=5).

## Computer Architecture: A Quantitative Approach

Start with **Chapter 3** on instruction-level parallelism. If a compiler shortens one chain of instructions by two cycles, when does the result arrive two cycles earlier?

### Worked examples

* [FPGA4Fun circuits](fpga/README.md) — Two CNC integrators finish at the same position but take different paths. Also covers SDRAM timing, carry chains, interpolation, switch bounce and oscilloscope triggering.
* [Computer architectures](architectures/README.md) — Two Cortex-A55 computations can each finish at cycle 16. Why is cycle 23 the earliest both can finish? The examples also cover RP2040, Zen 4, POWER10, I²C, Thumb and RV64I.
* [Rotating a ray in Pauli](architectures/pauli.md) — Why can 177 scalar operations finish before 96? Check three schedules for the renderer's 28 depth samples.
* [Factory controls](factories/README.md) — Recover a timer pulse from Tony Kuphaldt's input diagram and trace the start commands for three quarry conveyors.

### Editions

| Morgan Kaufmann edition | Authors | Print ISBN | Reading material |
| --- | --- | --- | --- |
| [6th, 2017](https://shop.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1) | John L. Hennessy and David A. Patterson | 9780128119051 | [Preview and contents](https://books.google.com/books/about/Computer_Architecture.html?id=cM8mDwAAQBAJ) · [Slides, figures, appendices and errata](https://shop.elsevier.com/books/book-companion/9780128119051) |
| [7th, 2025](https://shop.elsevier.com/books/computer-architecture/hennessy/978-0-443-15406-5) | John L. Hennessy, David A. Patterson and Christos Kozyrakis | 9780443154065 | [Preview and contents](https://books.google.com/books/about/Computer_Architecture.html?id=i2AmEQAAQBAJ) · [Appendices and errata](https://shop.elsevier.com/books/book-companion/9780443154065) |

### Where to read

The pages give chapter openings. The section numbers follow [Stanford EE282, spring 2026](https://web.stanford.edu/class/ee282/sp26.ee282.syllabus.pdf#page=7), which [uses the seventh edition](https://web.stanford.edu/class/ee282/).

| Question | 6th ed. | 7th ed. | Selected 7th ed. readings |
| --- | --- | --- | --- |
| Which instructions can run while an operand is missing? | Ch. 3, p. 167 | Ch. 3, p. 175 | §§3.1–3.5 on dynamic scheduling and prediction, §§3.6–3.10 on speculation and multiple issue |
| When can a dependent instruction use a result? | App. C, p. C-1 | App. C, p. C-1 | §§C.1–C.2, C.4, C.6 on pipelining |
| What changes if an operand has to come from memory? | Ch. 2, p. 77 | Ch. 2, p. 93 | §§2.1, 2.3, 2.6–2.7 on caches and §2.2 on main memory |
| What time should we compare before and after the change? | Ch. 1, p. 1 | Ch. 1, p. 1 | §§1.1–1.13 on quantitative design and analysis |
| Can independent copies of the computation run together? | Ch. 4, p. 281 | Ch. 4, p. 287 | §§4.1–4.3, 4.5 on vectors and SIMD, §§4.4, 4.6–4.8 on GPUs |

### A tropical line in the instruction schedule

Suppose a fused multiply-add computes `a × b + c`. Three independent chains produce its inputs. The first finishes at cycle 8, the second at 5 and the third at 6. Assume the multiply-add starts as soon as all three inputs are ready and takes two cycles. These are illustrative timings.

| a ready | b ready | c ready | Last input ready | Result ready |
| ---: | ---: | ---: | :--- | ---: |
| 8 | 5 | 6 | a | 10 |
| 6 | 5 | 6 | a and c | 8 |
| 4 | 5 | 6 | c | 8 |

Shortening the first chain from eight cycles to six saves two cycles. Shortening it again to four saves nothing. The multiply-add still has to wait for `c`. In this model a two-cycle improvement to one chain saves the full two cycles exactly when that input originally arrived at least two cycles after both others.

Delays add along a chain. At a join, the latest arrival sets the start time. These are the two operations of **max-plus algebra**. Write `x` and `y` for the first two arrival times and keep the third at 6. The result is ready at

```math
2 + \max(x,y,6).
```

The critical path changes where two or more inputs tie **for last**. In the nonnegative quadrant those boundaries are

- `x = y ≥ 6`, where the first two chains tie,
- `x = 6 ≥ y`, where the first and third tie,
- `y = 6 ≥ x`, where the second and third tie.

On the whole plane these three rays form the tropical line with vertex `(6, 6)`. The rest of the diagonal, `x = y < 6`, is missing. Moving from `(4, 5)` to `(5, 4)` reverses the order of the first two arrivals. A full sort records the reversal, but `c` still arrives last and the result stays at cycle 8.

This example gives a lower bound for a fixed dependence graph with the stated latencies. A busy execution unit can delay the result further. See [CMU's instruction-level parallelism lecture, pp. 78–80](https://www.cs.cmu.edu/afs/cs/academic/class/15418-f23/www/lectures/08_ilp.pdf#page=78) for a loop example and [architectural compilation](https://github.com/walnut-burgundy/computer-science/blob/how-long+how-wide/notes/architectural-compilation.md) for the compiler design question.
