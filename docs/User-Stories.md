# User Stories (MoSCoW) — Carpathians on Wheels

- US1 (Must) — Budget & Group Filtering: As a driver, I want to select my travel group and budget level (or daily amount) so that I can see relevant routes and individual stop costs.  
  *Acceptance Criteria:* 5 budget tiers (almost free, budget, mid-range, upper-mid, luxury) or exact amount input are available; each stop displays its individual cost; if the entered budget is lower than the full route cost, the system displays a warning and highlights affordable/free stops.

- US2 (Must) — Car Type Filtering: As a driver, I want to select my car type (sedan, crossover, SUV) so that I only see passable road segments or receive advance warnings.  
  *Acceptance Criteria:* Impassable segments are clearly flagged with a reason (surface, incline, season).

- US3 (Must) — One-Tap Navigation: As a traveler, I want to open directions to a location in one tap so that I don't have to copy coordinates manually.  
  *Acceptance Criteria:* Every location card includes a map pin and a button launching an external navigation app.

- US4 (Must) — Practical Tags & Data Freshness: As a traveler, I want to see the availability of food, restrooms, shops, and operating gas stations, along with the verification date, to avoid surprises on the road.  
  *Acceptance Criteria:* Every card displays all 4 practical tags and the last-verified date; records older than 90 days show a "Needs update" badge.

- US5 (Should) — Traveling with Kids & Dogs: As a traveler with a 9-year-old child and dogs, I want to see walk difficulty, duration/distance, and a pet-friendly tag to evaluate if a stop is suitable.  
  *Acceptance Criteria:* Each card specifies difficulty, walk duration, walk length, and pet-friendly status.

- US6 (Must) — Weather Forecast per Stop: As a driver, I want to see the weather forecast for every stop to assess road safety.  
  *Acceptance Criteria:* The forecast appears on the route screen and location card; bad weather on a difficult segment triggers a "Not recommended to drive" warning.

- US7 (Must) — Public Teaser & Registration: As a new visitor from social media, I want to preview the route without registering and quickly sign up to unlock full details.  
  *Acceptance Criteria:* Unauthenticated users see the title, distance, budget tier, preview photos, and stop names; full cards, prices, road conditions, weather, and PDF/GPX downloads unlock after registration (email + password).

- US8 (Should) — Offline Export (PDF/GPX): As a traveler in the mountains with unstable mobile reception, I want to download a PDF or GPX route guide to access coordinates and details offline.  
  *Acceptance Criteria:* Authenticated users can save the current route with coordinates and descriptions to their phone in one tap.
