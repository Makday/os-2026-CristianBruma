# Lab 13: Semaphores in Your Own Kernel

## Part 1. The Numbers and the User Side

### Observations

**Check 1: the calls reach the kernel, which does not know them yet**

![run_semtest](screenshots/image.png)

---

## Part 2. The Kernel Side

### Observations

**Check 2: semtest**

![run_semtest_2](screenshots/image-1.png)

## Part 3. A Semaphore as a Lock: mix

### Observations

![mix](screenshots/image-2.png)

![mix_lock](screenshots/image-3.png)

**1. Without the lock, why do the letters mix? (How many system calls does one line cost?)**

One line is 31 `write()` calls (30 letters plus the newline), one per character. The two processes run on different CPUs at the same time, so their system calls interleave between any two letters.

---

**2. With the lock every line is whole. Which two lines of mix.c make one line a critical section?**

`sem_down(3);` before the inner for loop and `sem_up(3);` after it. Semaphore 3 starts at 1, so only one process at a time can be inside and print a whole line.

---

**3. In sem_down the test is "while (s->value == 0)", not "if". Why can a process wake up and still find 0?**

A woken process must re-acquire the spinlock before it continues, and in that gap another process may call `sem_down `first and take the unit, so the value is 0 again.

---

**4. sem_down calls release(&s->lock) BEFORE sleep(). What would go wrong if it slept holding the spinlock?**

It would cause a deadlock, `sem_up` needs `s->lock` to increment the value, and the sleeper holds it while asleep, so `sem_up` would spin forever and never wake it.