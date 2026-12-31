# Can Blood rebuild itself on RISC-V?

**Yes, under emulation.** I got two consecutive builds of the Blood compiler to produce exactly the same 51,104,064 bytes. The harder question was how much confidence that result should give me. To find out, I also tried calling a Blood library from two other languages and looked at where the broader regression run failed.

These are independent experiments with Blood reporting version 0.0.26 in December 2026. I used AI coding agents to help investigate the compiler, implement changes and analyze the results. This branch shares the findings only. The compiler source here follows upstream and does not include my experimental port.

## From x86-64 to a self-hosting RV64 compiler

On an x86-64 host I used Blood, Clang 18 and LLD to bootstrap a compiler for GNU/Linux RV64GC with the LP64D calling convention. I then ran RISC-V binaries in Debian 13 under QEMU user-mode. The RISC-V compiler and RISC-V Clang 22.1.8 took over for the next two builds.

| Question | Observation |
|---|---|
| Can the compiler build itself and use the result? | The stage 2 gate passed in 57 minutes. The resulting compiler sealed 390 standard library sources, built a fresh application that returned 37 and handled expected failures. |
| Does another rebuild change the executable? | After 44 more minutes, the stage 3 executable compared equal to stage 2, byte for byte. |
| Can another language call the result of a Blood build? | Python and Rust both called the same RV64 shared library built from Blood’s [C-host example](./examples/c-host/). Python also filled a caller-owned buffer and made a successful call after a deliberate division-by-zero trap. |

The most consequential shortcut was borrowing the Linux ARM64 target slot. That let me investigate the data layout, signal context and file flags with a small patch, but it broke ARM64 compatibility. A dedicated RV64 target still needs work on C argument passing and stack unwinding.

The compiler can reproduce its own mistakes. Workspace checking passed, while lint and parts of the regression suite failed. Of 246 planned commands, 151 ended before the run was stopped. One additional command was interrupted. In the architecture selection, 249 tests passed and 47 failed. Other batches included timeouts and missing dependencies. I have no matched baseline for assigning causes.

The [RISC-V build report](https://github.com/spital/blood/issues/2) covers the bootstrap, ABI measurements, disk usage and regression results. I [shared the self-hosting results upstream](https://github.com/anomalyco/blood/issues/181#issuecomment-8255731094) alongside [earlier work on C-callable static libraries](https://github.com/anomalyco/blood/issues/181#issuecomment-8107251183). I’d like to see whether two successive builds also agree on a physical RV64GC board.

## A separate experiment on x86-64

I used 51 Codility algorithm exercises to investigate the edit, build and test cycle on a Ryzen 9 5900X running Ubuntu 24.04. Each timing selected one native release test with a fresh project store. The system and standard library caches were shared.

| Measurement | Result |
|---|---:|
| Median time to check, emit and link | 85 ms |
| Median elapsed time for the whole command | 299 ms |
| Tests passing in each of development, native release and guarded modes | 62 of 62 |
| Additional seeded cases across four reference comparisons | 8,192 |

Those timings describe developer feedback. They do not measure algorithm throughput or compare language speeds.

My favorite example was a separate, deliberately broken maximum function. It returned the smaller input. Type checking accepted it, and equal inputs hid the mistake. With 255 and 0, the runtime postcondition caught it. That is why I would keep a simple reference implementation alongside an optimized one, even with a strong type system.

My [language evaluation](https://github.com/spital/blood/issues/1) compares Blood with Rust, TypeScript and Rattle and explains what I learned from calling Blood from Python and Rust.

The [Blood project](https://github.com/anomalyco/blood) is early pre-alpha. I would try a small, replaceable native component next and measure its full cost from the calling application before migrating a larger system.
