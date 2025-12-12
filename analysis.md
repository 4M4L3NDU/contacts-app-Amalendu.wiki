# Data Structures Analysis

Several data structures were considered for storing contacts.

## List
- Add: O(n) (duplicate checking)
- Search: O(n)
- Delete: O(n)
- Update: O(n)
Not suitable due to slow searching.

## Linked List
- Add: O(n)
- Search: O(n)
- Delete: O(n)
Better deletion, but still slow searching.

## Binary Search Tree
- Average search: O(log n)
- Worst-case: O(n)
Requires balancing and is more complex.

## Hash Table (Chosen)
- Add: O(1) average
- Search: O(1) average
- Delete: O(1) average
- Update: O(1) average

Python dictionaries use hashing and collision handling internally, making them efficient and reliable for this application.
