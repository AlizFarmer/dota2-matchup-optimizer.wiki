# Algorithm Analysis

## 1. Sorting Algorithm: Quick Sort

### Implementation Details
- **Pivot Selection**: Middle element (reduces worst case probability)
- **Partitioning**: Three-way (left, equal, right)
- **Recursion**: Divide and conquer approach

### Performance Analysis

| Case | Time Complexity | When it Occurs |
|------|----------------|----------------|
| Best | O(n log n) | Pivot always splits evenly |
| Average | O(n log n) | Random data distribution |
| Worst | O(n²) | Pivot always smallest/largest |
| Space | O(log n) | Recursion stack depth |

### Comparison with Alternatives

#### Bubble Sort
```
Time: O(n²) all cases
Space: O(1)

For n=30: 30² = 900 comparisons
```
**Rejected**: Too slow even for small dataset

#### Merge Sort
```
Time: O(n log n) all cases
Space: O(n) - needs auxiliary array

For n=30: 30 * log₂(30) ≈ 147 operations
```
**Why not chosen**: Uses extra O(n) memory, Quick Sort is faster in practice

#### Quick Sort (CHOSEN)
```
Time: O(n log n) average
Space: O(log n) - recursion only

For n=30: 30 * log₂(30) ≈ 147 operations
Worst case: 900 operations (unlikely with middle pivot)
```
**Why chosen**:
1. Fastest in practice for small-medium datasets
2. In-place sorting (low memory)
3. With n=30 and middle pivot, worst case unlikely
4. Real-world performance superior to Merge Sort

---

## 2. Search Algorithm: Linear Search

### Use Cases
- Filter heroes by role
- Filter heroes by attribute
- Find heroes matching multiple criteria

### Performance
```
Time: O(n) where n=30
Space: O(k) where k=results found
```

### Why Not Binary Search?

**Binary Search Requirements:**
- Sorted data: O(n log n) to sort first
- Single criterion: Only works for exact matches
- Time: O(log n) = O(log 30) ≈ 5 comparisons

**Linear Search Advantages:**
- No sorting needed
- Works with multiple criteria (role AND attribute)
- Time: O(30) = 30 comparisons maximum
- For n=30, difference is negligible (5 vs 30 operations)

**Decision**: Linear search chosen because:
1. Dataset is small (30 heroes)
2. Flexibility for complex queries
3. No preprocessing required
4. Performance difference negligible: 30 operations ≈ 0.00003 seconds

---

## 3. Graph Traversal

### Finding Counters
```python
def get_counter_score(hero, enemy_team):
    countered_enemies = []
    for enemy_name in enemy_team:
        if enemy_name in hero.counters:  # O(d) check
            countered_enemies.append(enemy_name)
    return len(countered_enemies), countered_enemies
```

### Performance
```
Time: O(m * d) where m=enemy_team_size, d=degree
Average: O(5 * 5) = O(25) = constant
Space: O(m) for results list
```

---

## 4. Overall System Complexity

### Strategy A: Counter Most Enemies
```
1. Validate enemies: O(m) hash map lookups = O(m)
2. For each hero (n=30):
   - Calculate counter score: O(m * d)
   Total: O(n * m * d)
3. Quick Sort: O(n log n)
4. Return top 5: O(1)

Total: O(n * m * d + n log n)
For typical values (n=30, m=5, d=5):
= O(30 * 5 * 5 + 30 * log 30)
= O(750 + 147) = O(897) ≈ O(1000) operations
```

### Strategy B: Counter Strongest Enemy
```
1. Validate enemies: O(m)
2. Find strongest: O(m)
3. Find counters: O(n * d) = O(30 * 5) = O(150)
4. Sort counters: O(k log k) where k≤n
5. Return top 5: O(1)

Total: O(n * d + k log k) ≈ O(n log n)
```

### Summary Table

| Feature | Algorithm | Time Complexity | Space Complexity |
|---------|-----------|----------------|------------------|
| Hero Lookup | Hash Map | O(1) average | O(n) |
| Counter Graph | Adjacency List | O(d) per query | O(V + E) |
| Sorting | Quick Sort | O(n log n) avg | O(log n) |
| Filtering | Linear Search | O(n) | O(k) results |
| Draft Rec A | Full scan + sort | O(n log n) | O(n) |
| Draft Rec B | Filter + sort | O(n log n) | O(k) |