# Lab 11: The Race and the Semaphore

## Part 1. See the race

### Observations

![3_runs_race_c](screenshots/image.png)

**1. counter++ looks like one step. Write the three steps the CPU really does.**

The CPU does 3 steps:
1. `read`
2. `add`
3. `write`

---

**2. Describe, with those steps, how two threads can lose one addition.**

Since one increment consits of 3 atomic operations, when multiple threads execute them on the same data, the steps can be intertwined in the following way:

Suppose the incremented value is `41`,

`Thread A`: `read 41` ---> `add -> 42` -------------------------------------> `write 42`  
`Thread B`: ---------------------------------------->`read 41` ---> `add -> 42` ------------> `write 42`

Thus, both thread have written `42`, one increment was lost.

---

**3. Why is the result different at every run?**

Because it depends on the timings of threads.

---

## Part 2. Fix it: mutex, then semaphore

### Observations

**1. Run mutex and sem three times each. Is the answer always 2 000 000?**

![3_runs_mutex_c](screenshots/image-1.png)

![3_runs_semaphore_c](screenshots/image-2.png)

Yes.
  
---

**2. What would happen in sem.c with sem_init(&s, 0, 2)? Try it and explain.**

![2_semaphores](screenshots/image-4.png)

The semaphore will allow 2 threads to interact with the code section simultaneously. It will work basically in the same way as the `race.c`, with exception of slight semaphore overhead. Thus, the resulting counter will be wrong since a race condition will occur between the 2 allowed threads.
  
---

**3. Why is the locked version slower?**

![time_race_mutex_sem](screenshots/image-3.png)

It's slower because it allows only one thread to work while the other one just waits. The locked section is essentially sequential, since only one thread can interact with it. The locking mechanism also adds overhead.

---


## Part 3. A semaphore as a signal

### Observations

![run_order_c](screenshots/image-5.png)

**1. Change the start value to 1 `(sem_init(&ready, 0, 1))`, compile, run. What does `B` read now, and why?**

![run_order_c_with_val_1](screenshots/image-6.png)

`B` reads an empty string, because it was allowed by the semaphore (it had one slot available) and therefore didn't wait for A. It just read the buffer instantly and read empty values.

---

**2. Put it back to 0. In one sentence: what does a semaphore that starts at 0 mean?**

A semaphore starting at 0 means that it doesn't have any `slots` available and therefore all threads utilizing its value will block while waiting for it to change (to basically increment with `post`).

---

## Part 4. A semaphore as a counter: the parking lot

### Observations

**1. What is the largest value of "inside" you see? Which line of code guarantees it?**

![run_parking_c](screenshots/image-7.png)

The largest value of `inside` is `3`. This value is guaranteed by `sem_init(&places, 0, PLACES);`, where `PLACES` defines `3`.

---

**2. Set PLACES to 1. What does the semaphore become?**

![run_parking_c_1_places](screenshots/image-8.png)

The semaphore becomes a lock.
