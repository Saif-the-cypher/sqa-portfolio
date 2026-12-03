# Performance Testing – JSONPlaceholder API

## 1. Overview

| | |
|---|---|
| **Tool** | Apache JMeter 5.6.3 |
| **Target** | `GET https://jsonplaceholder.typicode.com/posts` (public practice API) |
| **Assertion** | Response code = 200 |
| **Tested from** | Local machine, Islamabad, Pakistan (home internet connection) |
| **Test types** | Load, Stress, Spike |

### Targets (acceptance criteria)

| Metric | Target |
|---|---|
| Average response time | < 2,000 ms |
| 95% line | < 2,000 ms |
| Error rate | < 1% |

> **Note:** JSONPlaceholder is a free, shared public service, so the load was
> kept small (maximum 50 users) and results are affected by network conditions
> and other users.

---


## 2. Load Test

### Objective
Check that the API meets the targets under a normal, expected load.
### Scenario

| Setting | Value |
|---|---|
| Users (threads) | 10 |
| Ramp-up | 10 s |
| Loop count | 5 |
| Total requests | 150 |

![Thread Group ](screenshots/Thread-group(load-testing).png)

### Results

| Metric | Result |
|---|---|
| Samples | 150 |
| Average | 358 ms |
| Median | 210 ms |
| 90% line | 602 ms |
| 95% line | 873 ms |
| 99% line | 1655 ms |
| Min / Max | 78 / 4519 ms |
| Std. deviation | 447.02 |
| Error rate | 0.67% (1 of 150) |
| Throughput | 20 req/min |
| Avg. response size | ~28 KB |

### Analysis

- **Targets:** The average (358 ms) and error rate (0.67%) both met the targets.
- **Typical user experience:** The median was 210 ms and 95% of requests finished within 873 ms.
- **Weak spots:** One request failed and the slowest took 4.5 s, above the 2 s target. The high standard deviation (447) shows that response times were inconsistent, driven by a few slow outliers.
- **Failed request cause:** __ (see View Results Tree, filtered to Errors)
- **Limitations:** This is a shared public API, so network conditions and other users affect the results. The load was kept small on purpose.




### Conclusion
The API meets all targets under normal load. The single error and the 4.5 s
outlier are worth monitoring but do not break the targets.

![Load test – Aggregate Report](screenshots/Aggregate-report(load-testing).png)
![Load test – Summary Report](screenshots/summary-report(load-testing).png)

---

## 3. Stress Test

### Objective
Find the load level at which performance starts to degrade or fail.

### Scenario
Users stepped up in three runs. Results were cleared between runs.

| Setting | Value |
|---|---|
| Users | 10 → 25 → 50 |
| Ramp-up | 10 s |
| Loop count | 10 per user |

### Results

| Users | Requests | Avg | Median | 95% line | 99% line | Max | Error % | Throughput |
|---|---|---|---|---|---|---|---|---|
| 10 | 100 | 146 ms | 92 ms | 337 ms | 1,022 ms | 1,117 ms | 0% | 9.6/s |
| 25 | 250 | 364 ms | 291 ms | 853 ms | 1,843 ms | 2,037 ms | 0% | 19.0/s |
| 50 | 500 | 1,065 ms | 613 ms | 2,565 ms | 6,328 ms | 35,719 ms | 0.20% | 11.6/s |

### Analysis
- **Saturation point:** Throughput doubled from 10 to 25 users, then fell from
  19.0/s to 11.6/s at 50 users even though more users were sending requests.
  This indicates saturation or throttling between 25 and 50 users.
- **Response time grew faster than load:** users rose 5x (10 → 50) and the
  average rose about 7x (146 → 1,065 ms).
- **Target missed in the tail:** at 50 users the average (1,065 ms) was under
  2 s, but the 95% line (2,565 ms) exceeded it.
- **First errors at 50 users:** 1 failed request (0.20%) and a 35.7 s outlier.
- **Failure mode:** gradual slowdown, then isolated errors, with no crash.

### Conclusion
Recommended capacity for this target from this setup is about **25 concurrent
users** (highest throughput, 95% line under 1 s, no errors). Performance
degrades past this point.

![Stress – 10 users](screenshots/stress-10users.png)
![Stress – 25 users](screenshots/stress-25users.png)
![Stress – 50 users](screenshots/stress-50users.png)

---

## 4. Spike Test

### Objective
Observe how the API handles a sudden surge of users alongside normal traffic.

### Scenario
Two thread groups in one plan.

| Group | Users | Ramp-up | Duration / loops | Start |
|---|---|---|---|---|
| Steady baseline | 5 | 5 s | 90 s | 0 s |
| The spike | 50 | 1 s | 10 loops, 20 s lifetime | 30 s |

### Results

| Group | Samples | Avg | Median | 95% line | 99% line | Max | Error % | Throughput |
|---|---|---|---|---|---|---|---|---|
| Baseline | 1,170 | 369 ms | 288 ms | 751 ms | 1,518 ms | 10,128 ms | 0% | 12.9/s |
| Spike | 419* | 1,561 ms | 591 ms | 4,659 ms | 19,857 ms | 49,229 ms | 0% | 8.5/s |

*Screenshot taken while the test was still running (1 of 55 threads active).
[FILL IN final counts after rerunning, or keep this note.]

### Analysis
- **No errors, but significant slowdown:** the spike group's average was about
  4x the baseline's, and its 95% line (4.7 s) exceeded the 2 s target.
- **Slow tail:** the median (591 ms) was far below the average (1,561 ms), so
  most spike users were served acceptably while a small group waited very long
  (99% line about 20 s, max 49 s).
- **Throughput fell** to 8.5/s during the spike, matching the saturation seen
  at 50 users in the stress test.
- **Baseline users were affected too:** their average was 369 ms, against about
  150 ms in a quiet 10-user run, and one request took 10 s.
- **Recovery:** [FILL IN from a response-time-over-time graph, or write
  "not measured"]

### Conclusion
The API absorbed a jump to 50 users without rejecting requests but did not meet
the 95% target during the spike. [Add recovery result here.]

![Spike – Aggregate Report](screenshots/spike-aggregate.png)

---

## 5. Summary

| Test | Result against targets |
|---|---|
| Load | Pass (avg 358 ms, 95% 873 ms, errors 0.67%) |
| Stress | Pass up to 25 users; 95% line target missed at 50 users |
| Spike | Average target met overall; 95% line missed during spike; no errors |

**Key findings**
1. Safe capacity for this API from this setup is about 25 concurrent users.
2. Beyond 25 users, throughput falls and the slow tail grows sharply.
3. Failures show up as slow responses and rare errors, not crashes.

## 6. Limitations
- The target is a shared public API, so other users and network conditions
  affect results.
- Load was kept small on purpose and tests were short.
- Endurance (soak) testing was not performed.
- Tests ran in JMeter GUI mode, which adds overhead. Non-GUI mode is
  recommended for formal runs.

## 7. Files

| File | Description |
|---|---|
| `load-test.jmx` | Load test plan |
| `stress-test.jmx` | Stress test plan |
| `spike-test.jmx` | Spike test plan |
| `screenshots/` | JMeter report screenshots |