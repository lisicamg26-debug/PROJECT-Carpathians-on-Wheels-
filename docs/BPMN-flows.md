# BPMN Process Flows — Carpathians on Wheels

## 1. Select Route & Filter Constraints
- Actor: Driver / Traveler (Guest or Authenticated User)
- Trigger: User opens the road trip guide starting from Kolomyia.
- Main Flow:
  1. Select vehicle type (sedan, crossover, SUV), travel group, and budget tier (5 levels) or daily spend.
  2. System filters circular routes and calculates estimated route & stop costs.
  3. System flags road segments that do not match vehicle clearance/seasonality.
  4. User opens a route teaser; full details, weather warnings, and PDF/GPX export unlock after sign-up.
- Exception / Edge Cases:
  - Budget below route cost -> Show warning and highlight affordable/free stops.
  - Weather API unavailable -> Keep route & cards usable, show fallback notice.

## 2. Verify & Update Location Data
- Actor: Business Owner / BA / Contributor
- Trigger: Scheduled review or stale-data alert (> 90 days since last verification).
- Main Flow:
  1. Check practical tags (food, restrooms, shops, fuel) and road/weather notes.
  2. Update last_verified_at and resolve warnings.
  3. Publish updated card to the main route view.
- Exception / Edge Cases:
  - Missing verification -> Keep "Needs update" badge visible on the card.
