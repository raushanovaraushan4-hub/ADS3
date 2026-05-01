 Sorting and Searching Algorithm Analysis

1.Project Overview

This project analyzes the performance of:
- Bubble Sort
- Merge Sort
- Binary Search

The goal is to compare execution time and understand algorithm efficiency.


2. Results

| Size | Bubble Sort | Merge Sort | Binary Search |
|------|------------|-----------|--------------|
| 10   | 3250       | 3042      | 1375         |
| 100  | 123083     | 43083     | 625          |
| 1000 | 3836708    | 100875    | 875          |



3. Analysis

Merge Sort is faster than Bubble Sort because it has better time complexity (O(n log n)) compared to Bubble Sort (O(n²)).

As the input size increases, Bubble Sort becomes much slower, while Merge Sort scales efficiently.

Binary Search is very fast because it reduces the search space by half each step (O(log n)).


4.Conclusion

The experiment confirms that theoretical Big-O complexity matches practical performance.

Bubble Sort is inefficient for large datasets, while Merge Sort is suitable for larger inputs.

Binary Search is efficient but requires a sorted array.
