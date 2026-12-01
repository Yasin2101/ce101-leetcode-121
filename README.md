# CE101 Algorithms and Computer Programming I - LeetCode 121 Assignment

This repository contains the implementation, optimization analysis, and formal technical report for **LeetCode 121: Best Time to Buy and Sell Stock**, completed for the **CE101 Algorithms and Computer Programming I** course at Altınbaş University under the supervision of Dr. F. Kuzey Edeş Huyal.

## Repository Structure

* **`original.c`**: Starter implementation using a brute-force nested loop approach with $O(n^2)$ time complexity and $O(n)$ auxiliary space complexity.
* **`optimized_time.c`**: Time-optimized single-pass implementation reducing time complexity to $O(n)$ by tracking the historical minimum price.
* **`optimized_space.c`**: Space-optimized implementation achieving $O(1)$ constant auxiliary space complexity.
* **`report.pdf`**: Comprehensive 7-page technical report containing Big O proofs, trace tables, complexity comparisons, and AI usage disclosures.
* **`screenshots/`**: Directory containing execution evidence and test output verifications:
  * `test_original.png`: Verification of starter code correctness.
  * `extra_tests.png`: Verification of single-element edge cases and additional test scenarios.

## Academic Integrity & AI Disclosure
In accordance with course guidelines, this project utilized automated documentation frameworks and AI study assistants (Google Gemini) strictly for conceptual verification of asymptotic growth notation ($\mathcal{O}(1)$, $\mathcal{O}(n)$, $\mathcal{O}(n^2)$) and standard C99 syntax checking. All algorithmic evaluations and implementations were rigorously verified via GCC compilation (`-Wall -Wextra`).
