Week2_Lab_Activity_2_Benchmarking_Basics.pdf
# Lab 02 — Benchmarking Basics: Watching Big-O Happen

Short benchmark report for BSCS 2206L (Design, Analysis and Algorithm Technologies).

## Operation Counts & Growth Rates
| Input Size ($n$) | `constant_ops` $\Theta(1)$ | `log_ops` $\Theta(\log n)$ | `linear_ops` $\Theta(n)$ | `nlogn_ops` $\Theta(n \log n)$ | `quadratic_ops` $\Theta(n^2)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1,000** | 1 | 9 | 1,000 | 10,000 | 499,500 |
| **2,000** | 1 | 10 | 2,000 | 22,000 | 1,999,000 |
| **4,000** | 1 | 11 | 4,000 | 48,000 | 7,998,000 |
| **8,000** | 1 | 12 | 8,000 | 104,000 | 31,996,000 |

![Growth Rates Chart](growth.png)

## Key Takeaways
- **Doubling Test:** When $n$ doubles, `linear_ops` scales by ~2x, `nlogn_ops` scales by ~2.2x, and `quadratic_ops` scales by ~4x. `constant_ops` and `log_ops` finish too fast for reliable timing ratios due to Python function-call overhead.
- **Hidden Costs in Duplicate Checkers:** `all_unique_ai` (`A[i] in A[i+1:]`) appears to have one loop but runs in $\Theta(n^2)$ time (~4x doubling ratio) because list slicing and `in` membership scans run linearly on every iteration. `all_unique_set` achieves $\Theta(n)$ time (~2x doubling ratio) by trading $\Theta(n)$ extra memory for $O(1)$ average hash-set lookups.
- **Linear Search Cases ($n = 1,000$):** Best case = `1` check, worst case = `1,000` checks, and average over 1,000 random trials ≈ `499.8` checks (matching the theoretical $(n+1)/2 = 500.5$).
