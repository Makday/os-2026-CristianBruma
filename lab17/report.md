# Lab 17: Threads, Share Memory, and Race

## Part 1. Shared and Racing

### Observations


**1. Thread 2 prints a non-zero counter at the start. What does that prove about the memory of the two threads?**

![run_fire_c](screenshots/image.png)

Threads share memory, particularly, here they share the `counter` variable.

---

**2. Why is the final counter less than 2000000, and different each run? Explain with the three steps of counter++.**

The result is less than 2000000, because of the lost updates occured during race condition.

The CPU does 3 steps for `counter++`:
1. `read`
2. `add`
3. `write`

Since one increment consits of 3 atomic operations, when multiple threads execute them on the same data, the steps can be intertwined in the following way:

Suppose the incremented value is `41`,

`Thread A`: `read 41` ---> `add -> 42` -------------------------------------> `write 42`  
`Thread B`: ---------------------------------------->`read 41` ---> `add -> 42` ------------> `write 42`

Thus, both thread have written `42`, one increment was lost.

---

## Part 2. Make it worse, then think

### Observations

![run_fire_c_4_threads](screenshots/image-1.png)

The loss does get bigger with more threads since more lost updates occur. `counter++` can be made safe by either locking it with a mutex or using an atomic alternative to the command.

**1. In one sentence: what single idea would stop the lost updates? (You build it next week.)**

Using mutex.