# dice_simulation

Roll dice many times and check the resulting distribution.

Uses `std.random` and Mux's built-in `assert(condition, message)`.

`random.seed` is what makes this testable. The generator is a plain LCG, so a
fixed seed produces the same sequence on every run and every machine. CI can check the output when the seed is fixed. Without a seed, the generator
uses the clock and the output varies. At the end, the program repeats the seeded run.

`assert` then states properties that must hold regardless of the rolls: every
roll landed on exactly one face, and no face strayed far from its expected
share. A failing assertion stops the program.

```bash
mux run main.mux
```
