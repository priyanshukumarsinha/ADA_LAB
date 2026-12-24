# Algorithms Lab

Sorting programs in C from the Analysis and Design of Algorithms lab, 2024.

| File | Algorithm | Typical time | Worst time |
| --- | --- | --- | --- |
| `01ada.c` | Quick sort, first element as the pivot | O(n log n) | O(n²), for example on a sorted list |
| `02lab.c` | Merge sort | O(n log n) | O(n log n) |

## Run one

```bash
gcc 01ada.c -o quicksort
./quicksort
```

Type how many numbers you have, then the numbers. Quick sort takes up to 40 and merge sort up to 25. Both were checked against 150 random lists.
