Business Requirements Document (BRD)
Carpathians on Wheels — Curated Road Trip Guide (MVP v1.0)
January 2027 | Version 1.0 | Zero-CAPEX Portfolio Artifact

Document Revisions
Date
Version Number
Document Changes
31/12/2026
0.1
Initial concept & discovery draft
01/01/2027
1.0
Formalized BRD in Meta Academy template format with Scope Matrix, Personas, Risks, KPIs, Stakeholder Requirements, Prioritization Scale, and Appendices

Approvals
Role
Name
Title
Signature
Date
Project Sponsor
 Natalia Gvozdiieva
Independent Product Owner
 Person
01/01/2027
Business Owner
 Natalia Gvozdiieva
Lead Business Analyst (Carpathians on Wheels)
 Person
01/01/2027
Validation Reviewer
 Meta Academy Community
Peer BA / QA Feedback Cohort
 Person
Pending

Introduction
Project Summary
Objectives
The primary objective of the Carpathians on Wheels MVP is to validate market demand and enable drivers departing from Kolomyia to discover, filter, and export verified circular road trip routes with transparent logistics and zero upfront CAPEX.

Measurable target outcomes:

Collect at least 20 completed survey responses during initial discovery.
Confirm core planning pain points (roads, pricing, geolocation) with >50% of respondents.
Achieve >=30% expressed intent to use a curated road trip route and identify concrete willingness-to-pay ranges.
Achieve 100% verification timestamp coverage across primary circular route stops (~10 stops).
Background
Information about Carpathian road trip stops is fragmented across social media without accurate coordinates, road surface conditions, pricing, or operating status of restrooms, dining, and fuel stations. Carpathians on Wheels addresses this gap with personally verified circular routes starting from Kolomyia.
Business Drivers
Financial: Validate willingness to pay for curated guides before investing in paid engineering or infrastructure (0 CAPEX discovery).
Operational: Reduce trip disruptions and outdated recommendations via explicit verification dates and 90-day re-check triggers.
Market & Portfolio: Demonstrate end-to-end international BA documentation standards for remote Business Analyst hiring managers.
Project Scope
In Scope Functionality
One primary circular route (~10 verified stops): Kolomyia — Kosiv — Kryvorivnia — Verkhovyna — Vorokhta — Tatariv — Mykulychyn — Yaremche — Delyatyn — Dobrotiv — Kolomyia.
Filters: vehicle type (sedan, crossover, SUV), travel group (solo, family, friends), and budget (5 tiers or exact daily amount).
Public route teaser (no registration required): title, distance, budget tier, preview photos, and stop list.
Registration and sign-in to unlock full route details and stop cards.
Stop cards: map pin with one-tap navigation, road condition, parking, walk difficulty/duration/distance, cost, "What to bring" notes, practical tags (food, restroom, shop, gas station, pet-friendly), and last-verified date.
Per-stop weather forecast with hazard warnings tailored to selected vehicle clearance.
Offline export as a PDF/GPX guide for low-connectivity mountain areas.
Out of Scope Functionality
Interactive in-browser offline map tiles (PWA caching) — deferred to v1.1 / v2.
Additional regions (including Zakarpattia) and user-submitted locations — deferred to v2.
Online checkout, accommodation booking, and partner contracts — deferred to v3.
Dedicated native iOS/Android mobile applications.
System Perspective
Assumptions
Drivers value personally verified routes with honest road conditions over unverified social posts.
Users are willing to register for full stop cards and offline PDF/GPX exports.
The author can periodically re-verify route stops during field trips.
Constraints
Zero CAPEX during discovery and MVP specification (no paid hosting or commercial licenses).
Live respondent survey remains in Ukrainian for local Carpathian/Meta Academy respondents (Survey Link), while portfolio documentation is English-first.
Risks
Outdated Location Data (High): Road washouts, closures, or price shifts. Mitigation: Display last-verified date and flag records older than 90 days.
Weather & Seasonality (High): Steep or unpaved segments (e.g., Dobrotiv climb, Verkhovyna–Vorokhta pass) in rain/snow. Mitigation: Show seasonality markers and "Not recommended to drive" warnings.
Registration Drop-Off (Medium): Social visitors bouncing before sign-up. Mitigation: Keep a public teaser accessible without login.
Small Survey Sample (Medium): Low response count. Mitigation: Distribute via Meta Academy chats and TikTok (~1,800–1,900 followers).
Issues
Budget tier wording in the initial survey needs ongoing review against respondent feedback to distinguish per-person daily spend from full-trip spend.
Business Process Overview
Travelers (Drivers): End users selecting routes based on car clearance, companions, and daily budget.
Business Owner / BA (Natalia Gvozdiieva): Owns requirements, survey analysis, field re-verification, and roadmap prioritization.
External Services (Weather API & Map Navigation): Provide live forecasts and one-tap routing outside the core database.
Current Business Process (As-Is)
Drivers piece together routes from scattered TikTok/Instagram clips and chats without coordinates, clearance checks, or verification dates, leading to detours and wasted time.
Proposed Business Process (To-Be)
Driver views the public teaser -> registers/logs in -> filters by car type, group, and budget -> reviews stops with costs, weather alerts, and practical tags -> launches one-tap navigation or exports PDF/GPX for offline use.
Stakeholder Requirements
SR-001 (Priority 1 — Drivers): Filter routes by vehicle type, travel group, and budget (5 tiers or daily amount).
SR-002 (Priority 1 — Drivers): View per-stop coordinates, one-tap navigation, road condition, parking, and practical tags (food, restroom, shop, gas station, pet-friendly).
SR-003 (Priority 1 — Drivers): See weather forecasts and hazard warnings for difficult mountain segments.
SR-004 (Priority 1 — Business Owner): Gate full details behind authentication while preserving a public teaser.
SR-005 (Priority 2 — Travelers): Export a PDF/GPX guide for offline mountain use.
SR-006 (Priority 2 — Business Owner): Track data freshness with a 90-day re-verification indicator.
Prioritization Scale
Value
Rating
Description
1
Critical
Essential for MVP launch and core value delivery.
2
High
Important for usability and retention; required for v1.0 completeness.
3
Medium
Enhances convenience; can be sequenced after core flows.
4
Low
Nice-to-have polish item.
5
Future
Out of scope for MVP; deferred to v1.1+.

Summary Requirements & KPIs
ID
Requirement / Metric
Priority
Target / Acceptance Benchmark
KPI-01
Survey Responses
1
>= 20 completed responses
KPI-02
Pain Point Validation
1
> 50% confirm road/price/geo friction
KPI-03
Route Adoption Intent
1
>= 30% willing to use curated route
KPI-04
Monetization Signal
2
Concrete price tiers identified
KPI-05
Figma Prototype Usability
2
3–5 users complete selection unassisted
KPI-06
Route Audit Freshness
1
100% stops with verification date; <= 90 days

Appendices
List of Acronyms
BRD: Business Requirements Document
CAPEX: Capital Expenditure
GPX: GPS Exchange Format
KPI: Key Performance Indicator
MVP: Minimum Viable Product
PO: Product Owner
Glossary of Terms
Circular Route: A closed loop road trip itinerary starting and ending in Kolomyia.
Last-Verified Date: Timestamp indicating when the project author physically inspected a stop's road, pricing, and amenities.
Public Teaser: Unauthenticated route summary displaying basic metadata and stop names prior to sign-up.

