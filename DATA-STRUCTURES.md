# Data Structures

## 1. Hash Map - Hero Storage

### Implementation
```python
heroes = {
    "Anti-Mage": Hero("Anti-Mage", "Agility", "Carry", 52.3),
    "Storm Spirit": Hero("Storm Spirit", "Intelligence", "Mid", 50.2),
    # ... 30 heroes total
}
```

### Performance
| Operation | Time Complexity | Justification |
|-----------|----------------|---------------|
| Insert | O(1) average | Hash function + collision handling |
| Lookup by name | O(1) average | Direct key access |
| Delete | O(1) average | Direct key removal |
| Iterate all | O(n) | Must visit all entries |

### Why Hash Map?
- **Requirement**: Frequent lookups by hero name
- **Alternative 1**: Array with Binary Search → O(log n)
- **Alternative 2**: Binary Search Tree → O(log n) average, O(n) worst
- **Chosen**: Hash Map provides optimal O(1) lookup

### Collision Handling
Python's dictionary uses **separate chaining** with open addressing for collision resolution.

---

## 2. Adjacency List - Counter Graph

### Implementation
```python
class Hero:
    def __init__(self, name, attribute, role, win_rate):
        self.counters = []        # Heroes this hero counters
        self.countered_by = []    # Heroes that counter this hero
```

### Graph Structure
```
Vertices: 30 heroes
Edges: ~150 counter relationships
Type: Directed graph (A counters B doesn't mean B counters A)
```

### Example
```
Anti-Mage:
  counters → [Storm Spirit, Invoker, Medusa, Crystal Maiden]
  
Storm Spirit:
  countered_by → [Anti-Mage, Lion, Disruptor]
```

### Performance
| Operation | Time Complexity | Justification |
|-----------|----------------|---------------|
| Add edge | O(1) | Append to list |
| Find all counters | O(d) | d = degree (avg ~5) |
| Check if A counters B | O(d) | Linear search in counters list |
| Space | O(V + E) | V=30, E≈150 |

### Why Adjacency List?

**Adjacency Matrix Comparison:**
| Feature | Adjacency List | Adjacency Matrix |
|---------|---------------|------------------|
| Space | O(V + E) = O(180) | O(V²) = O(900) |
| Add edge | O(1) | O(1) |
| Find counters | O(d) ≈ O(5) | O(V) = O(30) |
| Check edge | O(d) | O(1) |

**Decision**: Adjacency list chosen because:
1. Graph is **sparse** (each hero counters ~5, not all 30)
2. Saves space: 180 vs 900 units
3. Finding all counters is O(5) which is effectively constant

---

## 3. Lists - Recommendations Storage

### Implementation
```python
recommendations = [
    (hero_object, counter_score, [list_of_countered_enemies]),
    ...
]
```

### Operations
- Store candidates: O(n) to build list
- Sort using Quick Sort: O(n log n)
- Return top 5: O(1) slice operation

### Space Complexity
O(n) where n = number of valid recommendations (max 30)