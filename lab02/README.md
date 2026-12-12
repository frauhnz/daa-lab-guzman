daa-lab-guzman | lab activity 2

Repository for Design and Analysis and Algorithms Technologies

# Lab 02: Benchmarking Basics

**Name:** Guzman, Francess Priceah S.
**Section:** BSCS DS 2206L
**Course:** Design, Analysis and Algorithm Technologies - Lab

## Summary

This lab checks Big-O growth rates with real data. I counted basic operations, timed functions with a fair timing function (fastest of several runs), ran the doubling test, and compared three duplicate checkers.

## Files

- `lab02_Guzman.ipynb` - notebook with all code and answers
- `growth.png` - log-log chart of operation counts

## Results

### Operation counts (Part 3)

| n | constant | log | linear | n log n | quadratic |
|---|---|---|---|---|---|
| 1,000 | 1 | 9 | 1,000 | 10,000 | 499,500 |
| 2,000 | 1 | 10 | 2,000 | 22,000 | 1,999,000 |
| 4,000 | 1 | 11 | 4,000 | 48,000 | 7,998,000 |
| 8,000 | 1 | 12 | 8,000 | 104,000 | 31,996,000 |

`quadratic_ops(1000)` gives 499,500, which matches n(n-1)/2.

### Doubling test ratios (Part 4)

| Ratio | constant | log | linear | n log n | quadratic |
|---|---|---|---|---|---|
| T(2,000) / T(1,000) | 1.0 | 1.12 | 2.09 | 2.22 | 4.04 |
| T(4,000) / T(2,000) | 0.81 | 1.01 | 2.02 | 2.24 | 4.05 |
| T(8,000) / T(4,000) | 0.96 | 1.13 | 2.06 | 2.28 | 4.19 |

Linear is about 2, n log n is a little above 2, and quadratic is about 4. Constant and log are noisy because they run too fast to time reliably.

### Duplicate checkers, worst case (Part 6)

| n | V1 time (s) | Ratio | V2 time (s) | Ratio | V3 time (s) | Ratio |
|---|---|---|---|---|---|---|
| 1,000 | 0.048902 | - | 0.014139 | - | 0.000110 | - |
| 2,000 | 0.213844 | 4.37 | 0.056915 | 4.03 | 0.000236 | 2.16 |
| 4,000 | 0.443158 | 2.07 | 0.116384 | 2.04 | 0.000254 | 1.07 |
| 8,000 | 1.741397 | 3.93 | 0.469755 | 4.04 | 0.000548 | 2.16 |

### Linear search cases (Part 7), n = 1,000

| Case | Prediction | Result |
|---|---|---|
| Best | 1 | 1 |
| Worst | 1,000 | 1000 |
| Average | about 500.5 | 510.102 |

## Findings

- **Counting matches timing.** The counted growth (Θ(1), Θ(log n), Θ(n), Θ(n log n), Θ(n²)) agreed with the doubling-test ratios.
- **Version 2 is Θ(n²), not Θ(n).** It looks like one loop, but `A[i+1:]` and `in` hide a second loop, so its ratios were about 4, like the nested-loop Version 1.
- **Version 3 is Θ(n).** Using a set gives ratios of about 2 and is by far the fastest, but it uses Θ(n) extra memory.
- **Best case:** with the duplicate at the start, all three return almost immediately. Version 2 is slightly slower because the slice copies the list first.
- **Noise:** a few ratios (for example, V1 and V2 at n = 4,000) were off because timings vary with other programs running. The overall pattern is still clear.

## Reflection

Counting loops is not enough to judge Big-O. I have to check what each line really does, and measuring with the doubling test can reveal costs that are hidden in the code.
