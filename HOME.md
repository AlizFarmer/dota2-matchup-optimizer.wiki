# Dota 2 Draft Analyzer - Project Documentation

## Project Overview
A Python application that helps Dota 2 players make optimal draft picks by analyzing hero matchups and counter relationships using efficient data structures and algorithms.

## Author
Alireza Zarezadeh 
Module: COM5013 Algorithms & Data Structures  
Academic Year: 2024-2025

## Application Features
1. **Hero Database** - 30 Dota 2 heroes with attributes and statistics
2. **Counter Analysis** - View which heroes counter which
3. **Draft Recommendations** - Two strategies for optimal picks:
   - Strategy A: Counter the most enemies
   - Strategy B: Counter their strongest hero
4. **Search & Filter** - Find heroes by name, role, or attribute

## Key Technologies
- **Language**: Python 3
- **Data Structures**: Hash Map (Dictionary), Adjacency List (Graph)
- **Algorithms**: Quick Sort O(n log n), Linear Search O(n)
- **Version Control**: Git/GitHub

## Documentation Pages
- [[System Design]] - Architecture and class structure
- [[Data Structures]] - Implementation details
- [[Algorithm Analysis]] - Performance comparisons
- [[Testing]] - Test cases and validation results
- [[Development Log]] - Implementation timeline

## Repository Structure
```
dota2-matchup-optimizer/
├── hero.py              # Hero class definition
├── hero_data.py         # 30 heroes + counter relationships
├── main.py              # Main application + menu system
├── sorting.py           # Quick Sort implementation
├── draft_analyzer.py    # Recommendation algorithms
├── TESTING.md           # Test documentation
├── test_app.py          # Automated test suite
└── README.md            # Project readme
```

## How to Run
```bash
git clone https://github.com/YOUR-USERNAME/dota2-matchup-optimizer
cd dota2-matchup-optimizer
python main.py
```