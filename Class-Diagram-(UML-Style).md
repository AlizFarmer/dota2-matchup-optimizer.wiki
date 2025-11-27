# # ## ### ### ┌─────────────────────────┐
│       Hero              │
├─────────────────────────┤
│ - name: str             │
│ - attribute: str        │
│ - role: str             │
│ - win_rate: float       │
│ - counters: list        │
│ - countered_by: list    │
├─────────────────────────┤
│ + add_counter()         │
│ + add_countered_by()    │
└─────────────────────────┘
         ▲
         │
         │ uses
         │
┌─────────────────────────┐
│  DotaDraftAnalyzer      │
├─────────────────────────┤
│ - heroes: dict          │
│ - draft_analyzer        │
├─────────────────────────┤
│ + view_all_heroes()     │
│ + search_hero()         │
│ + filter_by_role()      │
│ + get_recommendations() │
└─────────────────────────┘
         │
         │ uses
         ▼
┌─────────────────────────┐
│  DraftRecommendation    │
├─────────────────────────┤
│ - heroes: dict          │
├─────────────────────────┤
│ + strategy_counter_most()│
│ + strategy_counter_strongest()│
│ + quick_sort()          │
└─────────────────────────┘