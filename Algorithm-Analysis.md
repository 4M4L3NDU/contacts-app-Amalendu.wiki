# Algorithm Analysis

## Searching
Searching is performed using hash table lookup.
- Average case: O(1)
- Worst case: O(n) (rare, due to collisions)

This is faster than linear or tree-based search for frequent lookups.

## Sorting

Contacts are sorted using Merge Sort.

### Algorithms considered:
- Bubble sort: O(n²) – too slow
- Quick sort: O(n log n) average, O(n²) worst case
- Merge sort: O(n log n) in all cases (chosen)

Merge sort provides predictable performance and works well with large datasets.
