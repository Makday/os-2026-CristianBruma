# Lab 10: Add Your Own System Call: trace

## Part 1. The number and the user side

### Observations

**Check 1: the number reaches the kernel**

![trace_failed](screenshots/image.png)

---

## Part 2. The kernel side

### Observations

**Check 2: trace works**

![trace_worked](screenshots/image-1.png)

![all_the_calls](screenshots/image-2.png)

![fork_test_1](screenshots/image-3.png)
![fork_test_2](screenshots/image-4.png)

![echo_hi](screenshots/image-5.png)

---

## Part 3. Play with the mask

### Observations

**1. In trace 32 grep hello README why do you see only read, and not open or close?**

Mask 32 = 2^5 has only bit 5 on, and 5 is SYS_read. open (15) and close (21) are system calls too, but their bits are off, so the kernel doesn't print them.

---

**2. In forkforkfork, three different pids print lines. Which line of code from Part 2 makes that possible?**

`np->trace_mask = p->trace_mask;` in `fork()`. Every child copies its parent's mask, so the forked children are traced too, not just the original process.

---

**3. In trace 65536 echo hi the trace line is printed between "hi" and the new line. Why? (How many times does echo call write?)**

`echo` calls `write` twice: once for the text hi, once for the newline `\n`. The kernel prints the trace line after each call finishes.

---

**4. Which mask traces both open (15) and close (21), and nothing else?**

`(1 << 15) + (1 << 21) = 32768 + 2097152 = 2129920`