DOTA 2 DRAFT ANALYZER - SYSTEM ARCHITECTURE

1. DATA LAYER
   - Hero Class: Stores individual hero data
   - Hero Dictionary (Hash Map): O(1) hero lookup
   - Counter Graph (Adjacency List): Stores counter relationships

2. ALGORITHM LAYER
   - Quick Sort: For ranking heroes (O(n log n))
   - Linear Search: For filtering by role/attribute (O(n))
   - Graph Traversal: For finding counters

3. APPLICATION LAYER
   - Main Menu System
   - Draft Analyzer: Recommendation engine
   - Display Functions: User interface

4. DATA FLOW
   User Input → Menu → Algorithm Selection → Data Structure Operations → Output