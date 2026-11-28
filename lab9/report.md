# Lab Report: Watching System Calls with strace

## Part 1. See the calls of a real command

### Observations

**1. Which system call does ls use to print to the screen? To which descriptor does it write?**

![strace -f -e trace=openat,read,write,close ls -l](screenshots/image.png)

It uses `write()` to write, and it writes to descriptor `1`.

---

## Part 2. A program that calls the kernel directly

### Observations

**1. The descriptor returned by the first openat is 3, not 0, 1 or 2. Why are those three already taken?**

![running_syscalls_c](screenshots/image-1.png)

![strace_syscalls_c](screenshots/image-2.png)

Descriptors `0`, `1` and `2` are already open before main() even starts (inherited from shell), so the kernel hands out the lowest free number, which is `3`.

---