# TripMate — Project and Interview Guide

## 1. Explain it simply

TripMate is a travel-planning prototype designed to help users organise a trip and explore nearby places. It combines a React interface, a local AI service for itinerary assistance, optional account/trip synchronisation, and open-data providers for selected map, route and weather information.

The key engineering idea is that travel information has different trust levels. The app should distinguish information that is live from a connected source, saved snapshots, estimates, demo content and unavailable information. It should not invent fares, timetables, bookings or venue status.

Interview introduction:

> “TripMate is a travel-planning application prototype. The React frontend handles trip planning and the Local Guide. It uses a separate Python FastAPI service with a locally hosted Ollama model for supported itinerary/guide assistance. Open data services provide geocoding, mapped nearby places, driving routes and weather when reachable. Supabase provides optional authentication and cloud trip sync after the owner configures the project and runs the migrations. I made data provenance and availability explicit so the interface does not present estimates as verified live facts.”

## 2. Technology and architecture

| Component | Technology | Role |
| --- | --- | --- |
| Frontend | React, JavaScript, Vite | Trip-planning interface and Local Guide |
| Validation | Zod and application validation helpers | Validate user inputs and provider data |
| UI | lucide-react, CSS | Icons and responsive layouts |
| AI service | Python, FastAPI, Ollama | Local model-backed itinerary/guide assistance |
| Persistence/auth | Supabase Auth and PostgreSQL | Optional sign-in and saved-trip synchronisation |
| Maps/place data | OpenStreetMap, Overpass and geocoding provider | Mapped places and location discovery |
| Route data | OSRM and configurable Valhalla endpoint | Driving route and on-demand pedestrian route information |
| Weather | Open-Meteo | Current weather/forecast data when service responds |
| Optional provider | Google Places API (New) | Backend fallback when configured |
| Testing | Vitest and related test files | Unit tests for planning, budgets, validation, providers and trip storage |
| Delivery | Docker, Docker Compose, Nginx and GitHub Actions | Containerised deployment and CI checks |

## 3. User and data workflow

1. The user opens the React application and starts a trip or enters the Local Guide.
2. Input validation checks locations, dates and traveller details before the app uses them.
3. The trip planner calculates an estimated budget from explicit assumptions; it should distinguish group and per-person totals and refundable deposits.
4. For nearby discovery, the user explicitly requests a location search and grants browser location permission.
5. The backend obtains mapped places from OpenStreetMap/Overpass; when configured, a Google Places fallback may be used.
6. Driving distance/duration can be supplied by OSRM. Pedestrian routing is requested through the configured Valhalla service only when the user asks for a walking route.
7. The Local Guide can send a bounded nearby-result context and the user's question to the local Ollama model through the Python service.
8. A signed-in user can sync trips to Supabase after authentication is configured and the database migrations/policies are applied. Guest trips remain in local browser storage.
9. The UI should label source, estimate and availability status rather than implying a booking or verified fare.

## 4. Data-trust rules

- A public map result is not proof that a place is open, safe, accessible or complete.
- Straight-line distance is not a pedestrian route.
- Driving route data should not be described as a bus/train route.
- Outbound links to IRCTC, airline/hotel search, redBus or Maps are handoffs to external services, not integrated booking feeds.
- No real seat, room, vehicle inventory, fare or booking confirmation is assumed by the current implementation.
- Commercial pricing and inventory require authorised provider APIs and agreements.
- Local model output is generated guidance; it must not invent factual details.
- Public provider availability and rate limits can affect functionality.

## 5. Repository structure

- `src/`: React application, UI, budget/trip logic, validation, local storage, provider clients and tests.
- `src/components/LocalGuide.jsx`: Local Guide user experience.
- `src/services/`: trip planning, budgets, provider access, data provenance, guest/cloud trips and travel handoffs.
- `ai/`: Python FastAPI/Ollama integration and service tests.
- `supabase/migrations/`: schema, row-level security and authentication/trip sync migrations.
- `docs/DATA_TRUST_POLICY.md`: rules for source quality and freshness.
- `docs/IMPLEMENTATION_ROADMAP.md`: implemented vs pending phases.
- `Dockerfile`, `docker-compose.ai.yml`, `nginx.conf`: container and frontend serving configuration.
- `.github/workflows/ci.yml`: automated checks.

## 6. Local setup and verification

The exact environment variables and service commands are in `.env.example`, the main README and `ai/README.md`. Never put the Supabase service-role key or a Google Places key in a browser-exposed `VITE_*` variable.

Typical frontend setup:

```bash
npm install
npm run dev
npm test
npm run build
```

The local AI service has its own Python dependencies and requires Ollama/model setup. Docker Compose is available for the combined setup. Supabase synchronisation also requires a configured project, authentication redirect URLs and all listed SQL migrations.

## 7. Interview questions

**Why split the AI service from the frontend?**  
It keeps model/runtime dependencies out of the browser, allows the backend to protect model configuration, and separates AI-provider logic from UI code.

**Why use a local Ollama model?**  
It allows supported model inference to run in an independently managed local service rather than requiring a browser API key. It still depends on local compute, model availability and service configuration.

**What is data provenance?**  
It records where a fact came from and when it was checked, so the application can decide whether to present it as current, saved, estimated or unavailable.

**Why not show a fare for every route?**  
A reliable fare requires a provider with current data and terms. Guessing a price is worse than clearly showing that it is unavailable.

**What is the difference between guest and cloud trips?**  
Guest trips are stored in the browser. Cloud trips require an authenticated account, a configured Supabase project, database schema and row-level security.

**What is a limitation of open map data?**  
It can be incomplete or out of date. It cannot guarantee opening hours, safe pedestrian paths, public transport departures or real-world accessibility.

## 8. Suggested interview walkthrough

1. Create or edit a sample trip and show how budget assumptions are represented.
2. Open the Local Guide and explain the explicit location permission step.
3. Show nearby place results with source labels.
4. Request a walking route and distinguish route output from simple straight-line distance.
5. Explain where the local model service fits in the flow.
6. Show a Supabase migration and explain row-level security at a high level.
7. Finish by explaining why booking/fare availability is not claimed without authorised provider integration.

## 9. Honest implementation status

The code supports selected open-data lookups and local model calls when configured. Supabase cloud persistence depends on the user's own project configuration and migrations. Commercial booking, inventory, live fare comparisons and official pilgrimage data ingestion are pending integration/verification. A successful CI run does not mean third-party services or production credentials are provisioned.
