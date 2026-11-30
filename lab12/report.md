# Lab Report: Producer Consumer and Other Tools

## Part 1. Producer and Consumer

### Observations

**1. The producer is fast, yet "in buffer" never goes above 4. Which call stops it?**

![run_prodcons_c](screenshots/image.png)

`sem_wait(&empty);`

---

**2. Who waits at the start: the consumer or the producer? Which call makes it wait?**

At the start, the consumer waits, since there are no items to consumer. The `full` semaphore's value is initially `0`, making the consumer thread wait.
The call that makes the consumer wait is `sem_wait(&full);`.

---

**3. In producer(), swap the first two lines: lock the mutex BEFORE sem_wait(&empty). Run it. What happens when the buffer is full, and why? (Ctrl-C to stop it, then put the lines back.)**

![run_wrong_order_producer](screenshots/image-1.png)

When the buffer is full, the producer still holds the lock, and because it waits with `empty` being `0`, it blocks the thread. This causes a deadlock since the producer waits forever, without freeing the lock for the consumer to consume the items, and thus the consumer cannot wake the producer since the lock is held.

---


## Part 2. The Condition Variable

### Observations

![run_condvar_c](screenshots/image-2.png)

**1. In order.c (Lab 11) the semaphore itself remembered that the message was ready. Here, which variable remembers it?**

`int ready`

---

**2. Replace "while (!ready)" with "if (!ready)", compile, run. Does it still work here?**

![if_condvar_c](screenshots/image-3.png)

Yes.

---

**3. Then why do we write while? Give one reason why a thread can wake up and still find ready == 0.**

When the thread wakes up, the condition may already be false again (another thread was faster).

---


## Part 3. Readers and Writers

### Observations

**1. Three readers are inside at the same time, but a writer is always alone. Which two lines of reader() make that possible?**

![run_readers_c](screenshots/image-4.png)

```
if (++readers == 1) sem_wait(&room);   // entering
if (--readers == 0) sem_post(&room);   // leaving
```

---

**2. Why does the counter `readers` need its own lock (`rlock`)? What could go wrong without it?**

`++readers` and `--readers` are not atomic: each is a `read`, an `add`, and a `write`. Without `rlock`, there would be lost updates, leading to incorrect tracking of last or first reader.

---

**3. Imagine readers that keep arriving without a pause. What happens to writer 2? (This problem has a name: starvation.)**

`writer 2` is starved. It blocks on `sem_wait(&room)`, and `room` is only released when `readers` drops to `0`. If a new reader always arrives before the last one leaves, the count never reaches 0, so `room` is never posted and the writer waits indefinitely.

---


## Part 4. Build a Deadlock, then Remove it

### Observations

![run_deadlock_c](screenshots/image-5.png)
![run_deadlock_c_fixed](screenshots/image-6.png)

**1. In the stuck run, which thread holds which mutex, and which one is each thread waiting for? Draw the circle.**

![deadlock_cycle_illustration](screenshots/image-7.png)

Thread `one` holds `A` and requires `B`.
Thread `two` holds `B` and requires `A`.

---

**2. Remove both sleep(1) lines from the ORIGINAL version and run it ten times. Does it still always hang? Why is that worse, not better?**

![ten_runs_deadlock_c](screenshots/image-8.png)

On run `10`, the program worked correctly, there was no deadlock. It is worse, because it is harder to catch this error, sometimes it might seem like it works correctly.

---

**3. In one sentence: why can taking the locks in the same order never deadlock?**

Same order everywhere: no circle -> no deadlock.