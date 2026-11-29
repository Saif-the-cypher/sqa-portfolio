# Load Test – jsonplaceholder.typicode.com/posts

**Tool:** Apache JMeter 5.6.3
**Target:** `GET https://jsonplaceholder.typicode.com/posts` (public practice API)
**Assertion:** Response code = 200
**Targets:** average < 2 s, error rate < 1%

## Test setup

| Setting | Value |
|---|---|
| Users (threads) | 10 |
| Ramp-up | 10 s |
| Loop count | 5 |
| Total requests | 150 |

![Thread Group ](screenshots/Thread-group(load-testing).png)

## Results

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

## Analysis

- **Targets:** The average (358 ms) and error rate (0.67%) both met the targets.
- **Typical user experience:** The median was 210 ms and 95% of requests finished within 873 ms.
- **Weak spots:** One request failed and the slowest took 4.5 s, above the 2 s target. The high standard deviation (447) shows that response times were inconsistent, driven by a few slow outliers.
- **Failed request cause:** __ (see View Results Tree, filtered to Errors)
- **Limitations:** This is a shared public API, so network conditions and other users affect the results. The load was kept small on purpose.

## Screenshots

![Aggregate Report](screenshots/Aggregate-report(load-testing).png)
![Summary Report](screenshots/summary-report(load-testing).png)
![View Results Tree](screenshots/Results-tree(load-teating).png)

## Files
- `load-test.jmx` – JMeter test plan