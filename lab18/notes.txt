# Lab 18: Build a User-Level Thread Switch

## Part 1. The switch

### Observations

![run_uthread_part_1_first_40_lines](screenshots/image.png)
![run_uthread_part_2_last_40_lines](screenshots/image-1.png)

**1. What exactly does thread_switch save and load? Why is ra the register that makes execution continue in the other thread?**

It saves and loads the `callee-saved` registers: `ra`, `sp`, and `s0` to `s11` (14 registers, 8 bytes each). It saves them into the old thread's context and loads the new thread's. `s`p gives the other thread its own stack, and `s0` to `s11` are the values the compiler expects to survive a call. Caller-saved registers aren't needed, because the compiler already saved them before calling `thread_switch`.

Why `ra` continues the other thread: `thread_switch` ends with `ret`, which jumps to the address in `ra`. Since `ra` was just loaded from the next thread's context, `ret` lands where that thread last called `thread_switch` (or at its start function, if it is new), instead of returning to the caller.

