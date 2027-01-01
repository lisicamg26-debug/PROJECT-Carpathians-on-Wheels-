# System Diagrams: Carpathians on Wheels

Author: Natalia Hvozdieva  
Date: December 31, 2026  
Related Specification: Version 1.0 (MVP)

---

## 1. BPMN Diagram 1: "Select Route" (Client Flow)

Pools / Swimlanes:
- User (Driver)
- System (Carpathians on Wheels)
- External Services (Weather API / Maps)

### Steps & Gateways Table

| Step | Element Type | Swimlane | Action / Condition Description | Transition |
| :-: | :-: | :-: | :--- | :--- |
| 1 | Start Event | User | Opens the website (from TikTok or search) | → Step 2 |
| 2 | Task | System | Displays public route teaser (title, distance, budget tier, photos, stop names) | → Gateway 1 |
| 3 | XOR Gateway | System | Is the user authenticated? | No → 3a / Yes → 4 |
| 3a | Task | User / System | Sign up or log in (e-mail + password) → create/verify account | → Step 4 |
| 4 | Task | User | Selects car type (sedan/crossover/SUV), travel group, and budget (5 tiers or daily amount) | → Step 5 |
| 5 | Task | System | Matches route, checks budget and segment passability | → Gateway 2 |
| 6 | XOR Gateway | System | Does the full route fit the budget? | No → 6a / Yes → 6b |
| 6a | Task | System | Shows warning "Full route exceeds budget" and highlights affordable stops | → Step 7 |
| 6b | Task | System | Displays the full list of stops with individual costs | → Step 7 |
| 7 | Service Task | External Service | Requests weather forecast for each stop via API | → Gateway 3 |
| 8 | XOR Gateway | System | Is the Weather API available? | No → 8a / Yes → 8b |
| 8a | Task | System | Fallback notice "Forecast temporarily unavailable" (flow does not break) | → Step 9 |
| 8b | Task | System | Displays forecast; bad weather + difficult segment → "not recommended to drive" | → Step 9 |
| 9 | Task | User | Opens location card (road, parking, food, restroom, shop, gas station, pet-friendly, last-verified date) | → Gateway 4 |
| 10 | XOR Gateway | User | User's next action? | Navigation → 10a / Offline → 10b |
| 10a | Task | External Service | Launches external navigation app with exact coordinates | → End |
| 10b | Task | System | Generates and downloads offline PDF/GPX route guide | → End |
| 11 | End Event | User | Ready to depart on the route | — |

### Flowchart (Mermaid)

``` mermaid
flowchart TD
    A([Start: Opens website]) --> B[Public route teaser]
    B --> C{Authenticated?}
    C -- No --> D[Sign up / Log in: e-mail + password]
    D --> E[My Selection screen: car, group, budget]
    C -- Yes --> E
    E --> F[Process route & passability]
    F --> G{Fits budget?}
    G -- No --> H[Warning + highlight affordable stops]
    G -- Yes --> I[Full stop list with prices]
    H --> J[Weather API request]
    I --> J
    J --> K{Weather API available?}
    K -- No --> L[Fallback: forecast temporarily unavailable]
    K -- Yes --> M[Forecast + 'not recommended to drive' warning]
    L --> N[View location card]
    M --> N
    N --> O{Next action?}
    O -- Navigation --> P[Open navigator with coordinates]
    O -- Offline --> Q[Download PDF/GPX guide]
    P --> R([End: Ready for trip])
    Q --> R
```

## 2. BPMN Diagram 2: "Verify & Update Location" (Internal Process)

Pools / Swimlanes:
- System (Admin / Monitoring)
- Project Author (Natalia / PO)

### Flowchart (Mermaid)
flowchart TD
    A([Start: Opens website]) --> B[Public route teaser]
    B --> C{Authenticated?}
    C -- No --> D[Sign up / Log in: e-mail + password]
    D --> E[My Selection screen: car, group, budget]
    C -- Yes --> E
    E --> F[Process route & passability]
    F --> G{Fits budget?}
    G -- No --> H[Warning + highlight affordable stops]
    G -- Yes --> I[Full stop list with prices]
    H --> J[Weather API request]
    I --> J
    J --> K{Weather API available?}
    K -- No --> L[Fallback: forecast temporarily unavailable]
    K -- Yes --> M[Forecast + 'not recommended to drive' warning]
    L --> N[View location card]
    M --> N
    N --> O{Next action?}
    O -- Navigation --> P[Open navigator with coordinates]
    O -- Offline --> Q[Download PDF/GPX guide]
    P --> R([End: Ready for trip])
    Q --> R


---

## 3. Conceptual ERD (Data Model)

### Schema Diagram (Mermaid)

mermaid
erDiagram
    USER ||--o{ ROUTE_EXPORT : downloads
    ROUTE ||--|{ STOP : contains
    ROUTE ||--|{ ROAD_SEGMENT : includes
    ROUTE ||--o{ ROUTE_EXPORT : exported_as
    STOP -- STOP_FLAGS : has

    USER {
        uuid id PK
        string email
        string password_hash
        timestamp created_at
    }
    ROUTE {
        uuid id PK
        string title
        string description
        float total_distance_km
        string budget_level
    }
    STOP {
        uuid id PK
        uuid route_id FK
        int order_index
        string name
        string coordinates
        int cost_uah
        string difficulty
        int walk_duration_min
        float walk_length_km
        string what_to_take
        date last_verified_at
    }
    STOP_FLAGS {
        uuid stop_id PK,FK
        boolean has_food
        boolean has_toilet
        boolean has_shop
        boolean has_fuel
        boolean pet_friendly
        boolean has_parking
    }
    ROAD_SEGMENT {
        uuid id PK
        uuid route_id FK
        uuid from_stop_id FK
        uuid to_stop_id FK
        string road_condition
        string allowed_car_types
        string allowed_seasons
        string warning_note
    }
    ROUTE_EXPORT {
        uuid user_id FK
        uuid route_id FK
        timestamp exported_at
    }
`

### Entities & Relationships Summary

| Entity (Table) | Key Fields | Relationships |
| :--- | :--- | :--- |
| User | `id`, `email`, `password_hash`, `created_at` | 1 : N → Route Export |
| Route | `id`, `title`, `description`, `total_distance_km`, `budget_level` | 1 : N → Stop; 1 : N → Road Segment |
| Stop | `id`, `route_id`, `order_index`, `name`, `coordinates`, `cost_uah`, `difficulty`, `walk_duration_min`, `walk_length_km`, `what_to_take`, `last_verified_at` | 1 : 1 → Stop Flags |
| StopFlags | `stop_id`, `has_food`, `has_toilet`, `has_shop`, `has_fuel`, `pet_friendly`, `has_parking` | 1 : 1 → Stop |
| RoadSegment | `id`, `route_id`, `from_stop_id`, `to_stop_id`, `road_condition`, `allowed_car_types`, `allowed_seasons`, `warning_note` | N : 1 → Route |
| RouteExport | `user_id`, `route_id`, `exported_at` | N : 1 → User; N : 1 → Route |
| Weather Forecast (API) | External service (not stored in DB) | Requested in real time by stop coordinates |
