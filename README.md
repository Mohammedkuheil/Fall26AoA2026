# Analysis of Algorithms — Fall 2026 (`Fall26AoA2026`)

**Student:** Mohammed Hazem Hamed Kuheil  
**Course:** Analysis of Algorithms (Fall 2026)

This public repository contains coursework, algorithm designs, asymptotic analyses, empirical benchmarks, and documentation for **Analysis of Algorithms**.

## Repository Structure

- **`Assignment-1/`** — Algorithm Design and Asymptotic Analysis:
  - Finding the largest and smallest elements in an array ($\Theta(n)$ time, $O(1)$ space).
  - Comparative analysis of **Linear Search** ($O(n)$) vs. **Binary Search** ($O(\log n)$) across different input sizes and data arrangements.
  - Scanned handwritten solution (PDF) and folder documentation (`README.md`).

- **`Assignment-3/`** — Empirical Time and Space Analysis of Sorting Algorithms:
  - C++ implementation (`assignment3_sorting.cpp`) comparing **Selection Sort**, **Bubble Sort**, **Quick Sort**, and **Merge Sort** across input sizes `5` and `100` in both sorted and reverse-sorted orders (averaged over 3 runs per case), tracking execution time, auxiliary space, comparisons, and swaps.

- **`Major-Assignment2/`** — Empirical Time Complexity of Sorting Algorithms:
  - C++ timing benchmark (`sorting_analysis.cpp`), Python visualization script (`plot_results.py`), worst-case runtime comparison graph (`sorting_graph.png`), and folder documentation (`README.md`) evaluating **Bubble Sort**, **Selection Sort**, **Insertion Sort**, and **Merge Sort** across sizes `5`, `10`, `50`, and `100` (averaged over 10 runs).
