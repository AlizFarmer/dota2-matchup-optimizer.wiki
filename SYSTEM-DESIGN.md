# System Design

## Architecture Overview

The application follows a **layered architecture** with separation of concerns:

### Layer Diagram
```
┌──────────────────────────────────────────┐
│     PRESENTATION LAYER (UI)              │
│  - Menu System                           │
│  - Input/Output Handling                 │
└──────────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────┐
│     APPLICATION LAYER (Business Logic)   │
│  - DotaDraftAnalyzer                     │
│  - DraftRecommendation                   │
└──────────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────┐
│     ALGORITHM LAYER                      │
│  - Quick Sort                            │
│  - Linear Search                         │
│  - Graph Traversal                       │
└──────────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────────┐
│     DATA LAYER                           │
│  - Hero Class                            │
│  - Hash Map (Heroes Dictionary)          │
│  - Adjacency List (Counter Graph)        │
└──────────────────────────────────────────┘
```

## Class Diagram
```mermaid
classDiagram
    class Hero {
        -String name
        -String attribute
        -String role
        -float win_rate
        -List counters
        -List countered_by
        +add_counter(hero_name)
        +add_countered_by(hero_name)
    }
    
    class DotaDraftAnalyzer {
        -dict heroes
        -DraftRecommendation draft_analyzer
        +view_all_heroes()
        +search_hero_by_name()
        +filter_by_role()
        +filter_by_attribute()
        +view_hero_counters()
        +get_draft_recommendations()
        +run()
    }
    
    class DraftRecommendation {
        -dict heroes
        +strategy_counter_most(enemy_team, top_n)
        +strategy_counter_strongest(enemy_team, top_n)
        +get_counter_score(hero, enemy_team)
        +display_recommendations_strategy_a()
        +display_recommendations_strategy_b()
    }
    
    DotaDraftAnalyzer --> Hero : stores 30 heroes
    DotaDraftAnalyzer --> DraftRecommendation : uses
    DraftRecommendation --> Hero : analyzes
```

## Design Rationale

### Object-Oriented Principles Applied

1. **Encapsulation**
   - Hero class encapsulates all hero-related data and behavior
   - Private data with public methods for access

2. **Separation of Concerns**
   - `hero.py`: Data model
   - `main.py`: User interface
   - `draft_analyzer.py`: Business logic
   - `sorting.py`: Algorithms

3. **Single Responsibility**
   - Each class has one clear purpose
   - DotaDraftAnalyzer: UI and user interaction
   - DraftRecommendation: Draft analysis logic
   - Hero: Data storage

4. **Modularity**
   - Each component can be tested independently
   - Easy to modify one part without affecting others
---

## Testing Strategy

The system design facilitates comprehensive testing through modular architecture:

### Component Testing
Each layer can be tested independently:

**Data Layer Testing**:
- Hero class instantiation
- Counter relationship integrity
- Hash map operations (O(1) validation)

**Algorithm Layer Testing**:
- Quick Sort performance (O(n log n) verification)
- Linear search correctness
- Graph traversal efficiency

**Business Logic Testing**:
- Strategy A: Counter most enemies
- Strategy B: Counter strongest enemy
- Input validation and error handling

**Application Layer Testing**:
- Menu navigation flow
- User input handling
- Display formatting

### Test Results
- ✅ 15 comprehensive test cases implemented
- ✅ 100% pass rate achieved
- ✅ Edge cases validated
- ✅ Performance benchmarks met

See [[Testing]] page for detailed results.