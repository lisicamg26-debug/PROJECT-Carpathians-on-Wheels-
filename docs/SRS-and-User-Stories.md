Software Requirements Specification (SRS)
4.1. Functional Requirements (FR)
FR-1: Select car type (sedan, crossover, SUV).
FR-2: Select travel group (alone, family, friends).
FR-3: Select one of 5 budget tiers or enter a daily budget amount.
FR-4: Filter and display total route cost and individual stop costs; handle cases where the user's budget is below the full route cost (warning + highlight affordable stops).
FR-5: Flag road segments impassable for the selected car type with a text explanation.
FR-6: Display a map pin and a one-tap navigation button on each location card.
FR-7: Display on each card: road condition, parking, hike difficulty, duration and length, cost, «What to bring» section, and last-verified date.
FR-8: Display practical tags: food, restroom, shop, gas station, pet-friendly.
FR-9: Fetch and display weather forecasts per stop from an external API; trigger warnings during hazardous conditions.
FR-10: User registration and login (email + password).
FR-11: Public route teaser without registration (title, distance, budget tier, preview photos, stop names).
FR-12: Generate/download an offline route guide in PDF/GPX format (authenticated users only).
4.2. Non-Functional Requirements (NFR)
NFR-1 (Responsiveness): Proper display on smartphone screens starting from 360px width without horizontal scrolling.
NFR-2 (Performance): Main route page load time must not exceed 3 seconds over a 3G connection.
NFR-3 (Access & Security): Full content and PDF/GPX downloads require authentication; passwords are stored hashed; data collection is minimized (email only).
NFR-4 (Data Freshness): Stop data is marked stale if more than 90 days have passed since last_verified_at — the system automatically shows a warning badge.
NFR-5 (Fault Tolerance): If the external weather API is temporarily unavailable, the rest of the route and card remain functional, displaying «Forecast temporarily unavailable».
4.3. Conceptual Data Model
User: id, email, password_hash, created_at.
Route: id, title, description, total_distance_km, budget_level.
Stop: id, route_id, order_index, name, coordinates, description, cost_uah, difficulty, walk_duration_min, walk_length_km, what_to_take, last_verified_at.
Stop_Tags: stop_id, has_food, has_toilet, has_shop, has_fuel, pet_friendly, has_parking.
Road_Segment: id, route_id, from_stop_id, to_stop_id, road_condition, allowed_car_types, allowed_seasons, warning_note.
Saved_Route (Export): user_id, route_id, exported_at.
Weather_Forecast: Fetched in real time from an external API; not persisted in the database.
4.4. Edge Cases
User budget lower than full route cost: The system avoids showing an empty screen, displays a warning («Full route exceeds the specified budget»), and highlights stops that fit the budget.
Weather API unavailable: The route and card pages do not crash; a fallback message («Forecast temporarily unavailable») is shown.
Outdated data (> 90 days): The card remains visible with a yellow «Needs re-verification» badge.
