# Crash and Stack-Trace Investigation

Three failures investigated to the point of a reproducible root cause, each delivered as a
customer-facing summary plus an engineering escalation with the evidence attached.

Environment: Ubuntu 22.04, systemd, `gdb`, `coredumpctl`, `journalctl`.

---

## 1. Crashing Python service

**Symptom.** Service exited with a traceback under specific input; restarted by systemd, then
died again on the same request.

**Evidence.**
- `journalctl -u orders-api -n 200 --no-pager` the traceback, with the failing frame at
  the bottom and the originating call in the app code.
- Reproduced with a single request body against a local instance, so the failure became a
  one-command reproduction rather than "sometimes dies".
- The traceback ends in a write attempt on a file object opened in read mode. In Python that
  raises `io.UnsupportedOperation: not writable` before any write syscall is attempted, so
  the failure is deterministic, no syscall trace is needed to prove it.

**Root cause.** Application bug, not infrastructure: a code path wrote to a file object that
had been opened in read mode after a config reload, and the resulting exception was raised
outside the retry wrapper. Infrastructure was clean `systemctl status` showed the unit
restarting correctly, `dmesg` showed no kernel involvement.

**Fix (stopgap, then the bug).** Stopgap: a systemd drop-in raising the restart limit so a
single bad request does not exhaust systemd's default restart burst (5 restarts in 10
seconds) and leave the service permanently stopped:

```bash
sudo systemctl edit orders-api.service
```
```ini
[Unit]
StartLimitBurst=10
StartLimitIntervalSec=60
[Service]
RestartSec=5
```
```bash
sudo systemctl daemon-reload
```

This does not stop a bad request from killing the process, it stops the service from staying
dead after a small number of crashes. The actual fix: the code path that wrote to a file
object opened in read mode after a config reload. Corrected to reopen the file in the right
mode so a bad request returns an error instead of terminating the process.

**Verification.** The reproduction request now returns a 4xx instead of killing the process.
`systemctl show orders-api -p NRestarts` returns `NRestarts=0` after the fix, manual
restarts do not increment it, so a zero value after the reproduction request is meaningful.
`journalctl` is clean over a 24-hour window, and the earlier failing input is covered by a
regression test.

**Customer-facing summary.**
> The service was exiting because a specific request triggered an unhandled error after a
> configuration reload had left a file handle open in the wrong mode. Your traffic was not
> the cause, the same request could reproduce it on a test instance. I raised the restart
> limit as a stopgap so a single bad request can no longer leave the service permanently
> stopped, and fixed the underlying bug so the failing request now returns a proper error
> response instead of terminating the process. The failing input is covered by a regression
> test, and the restart count is zero after the fix. I will watch it over the next few days
> and report back.

---

## 2. Segfaulting C program

**Symptom.** Binary died with `Segmentation fault (core dumped)`; intermittent, more frequent
under load.

**Evidence.**

```bash
ulimit -c unlimited
cat /proc/sys/kernel/core_pattern          # where cores land
./parser input.dat                         # segfault
coredumpctl list
coredumpctl gdb ./parser
(gdb) bt full
(gdb) info locals
(gdb) thread apply all bt
(gdb) frame 2
(gdb) x/8i $pc
```

`bt full` showed the fault in a `strcpy` into a fixed 64-byte buffer, with `info locals`
confirming a 128-byte input. `x/8i $pc` at the faulting frame showed the write instruction
and the invalid destination, a NULL from an unchecked `malloc` return, which explained why
the crash was load-dependent.

**Root cause.** Two defects: unchecked allocation return, and an unbounded copy into a fixed
buffer. The combination explains the intermittency, under load the allocation failed and the
copy wrote through NULL.

**Fix.** Bounds-checked copy (`strncpy` with explicit termination, or `snprintf`), NULL check
on allocation, and the reproducer kept as a test case. Rebuilt with `-g -O0
-fsanitize=address,undefined` and re-ran the reproducer, clean under ASan, which is the
evidence that the fix addresses the memory error and not just the visible crash.

**Verification.** Reproducer no longer crashes, ASan and UBSan clean, a fuzz loop over random
inputs of 1–4096 bytes ran for an hour with no fault, `valgrind --leak-check=full` clean.

**Engineering escalation and the format used.**

```
Summary: segfault in parser under load; unchecked malloc + unbounded strcpy

Environment: Ubuntu 22.04, parser 1.4.2, x86_64
Reproduction:
  1. <command>
  2. Repeat under concurrent load / with a failing allocation
Expected: parse completes or returns an error
Actual: SIGSEGV at parser.c:142 in parse_record()

Evidence:
  - core: parser.core (coredumpctl output attached)
  - backtrace: frame 2 strcpy, destination NULL from malloc at parser.c:138
  - input causing it: 128-byte record, buffer is 64
  - ASan output confirming heap-buffer-overflow (attached)

Impact: process dies; caller restarts; no data corruption observed
Workaround: caller retry bound in place
```

---

## 3. OOM kill traced through the kernel log

**Symptom.** A worker disappeared with no application log entry. Users saw failed requests;
the process simply stopped existing.

**Evidence.**
- `dmesg -T | grep -i -E 'oom|killed process|out of memory'`, `Memory cgroup out of memory:
  Killed process 4127 (worker) total-vm:... anon-rss:...`.
- `journalctl -k --since -1h | grep -i oom` same event with the kernel timestamp, which is
  what confirmed it was a kernel kill and not a service manager stop.
- `systemctl status worker`, `Result: oom-kill`, no application traceback.
- `systemd-cgtop` / the unit's cgroup `memory.max` and `memory.current`, the unit was at its
  limit when the kill happened.
- The unit's configured `OOMScoreAdjust` was unset.

**Root cause.** The workload's peak memory exceeded the cgroup limit. The kernel OOM killer
chose the largest process in the cgroup, the worker. Not a leak: `memory.current` tracked
request volume and returned to baseline between bursts.

**Fix.** Raised the unit's `MemoryMax` to the measured peak plus headroom, set `MemoryHigh`
below it so the kernel reclaims (throttles) before it kills, and capped the worker's
concurrency so peak is bounded by configuration rather than by traffic. Added an alert on
`memory.current` crossing 80% of `MemoryHigh`.

**Verification.** Replayed the peak traffic pattern — no OOM entries in `dmesg`, `MemoryHigh`
throttling observed as intended, `memory.current` returns to baseline after the burst, and
the alert fires during a deliberate synthetic load test.

**Customer-facing summary.**
> The worker was terminated by the kernel's out-of-memory handler because its peak memory use
> went past the limit configured for its service. There was no crash and no application error
> in your logs, that is why it looked silent. I measured the real peak, raised the limit with
> a soft threshold below it so the system slows the service down instead of killing it, and
> bounded its concurrency so peak usage is predictable. I then replayed the same load pattern
> and the service stayed up. I have also added an alert at 80% of the soft limit so we hear
> about this before a kill rather than after.
