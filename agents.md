# 🤖 Wanderlust — AI Agents Documentation

> **Project:** Wanderlust AI-Powered Travel Planner  
> **File:** `agents.md`  
> **Version:** 1.0.0  
> **Last Updated:** 2025-06-11

---

## Overview

Wanderlust uses a multi-agent architecture where specialised AI agents collaborate to deliver a seamless, personalised travel planning experience. Each agent has a clearly defined role, input contract, output contract, and escalation path.

```
User Input
    │
    ▼
┌─────────────────────┐
│  Orchestrator Agent │  ← Coordinates all agents
└─────────┬───────────┘
          │
    ┌─────┴──────┬──────────────┬──────────────┐
    ▼            ▼              ▼              ▼
Itinerary    Pricing       Destination    Safety &
  Agent       Agent          Agent        Risk Agent
    │            │              │              │
    └─────┬──────┴──────────────┴──────────────┘
          ▼
   Response Formatter
          │
          ▼
     User Interface
```

---

## Agent Index

| # | Agent Name | Role | Status |
|---|-----------|------|--------|
| 1 | [Orchestrator Agent](#1-orchestrator-agent) | Coordinates all agents, manages context | ✅ Active |
| 2 | [Itinerary Agent](#2-itinerary-agent) | Generates day-by-day travel plans | ✅ Active |
| 3 | [Pricing Agent](#3-pricing-agent) | Fetches live flight & hotel prices | ✅ Active |
| 4 | [Destination Agent](#4-destination-agent) | Provides destination knowledge & tips | ✅ Active |
| 5 | [Safety & Risk Agent](#5-safety--risk-agent) | Assesses travel safety, advisories | ✅ Active |
| 6 | [Personalisation Agent](#6-personalisation-agent) | Learns user preferences over time | 🔄 Beta |
| 7 | [Response Formatter Agent](#7-response-formatter-agent) | Formats agent outputs for the UI | ✅ Active |

---

## 1. Orchestrator Agent

### Purpose
The central coordinator that receives the user's raw trip request, decomposes it into sub-tasks, delegates to the appropriate specialist agents, aggregates their responses, and returns a unified result to the UI.

### Trigger
- User submits the **"Generate Itinerary"** form on `index.html`
- User clicks a destination card (quick itinerary preview)

### Inputs

```json
{
  "origin": "string",          // e.g. "London"
  "destination": "string",     // e.g. "Santorini"
  "departureDate": "YYYY-MM-DD",
  "returnDate": "YYYY-MM-DD",
  "travellers": "number | string", // e.g. 2 or "3-4"
  "budget": "budget | mid | luxury",
  "interests": ["culture", "food", "beach"],
  "notes": "string"            // free-text special requests
}
```

### Outputs

```json
{
  "itinerary": { ... },        // From Itinerary Agent
  "pricing": { ... },          // From Pricing Agent
  "destinationInfo": { ... },  // From Destination Agent
  "safetyReport": { ... },     // From Safety Agent
  "formattedResponse": { ... } // From Response Formatter
}
```

### Behaviour
1. Validates and sanitises user input.
2. Calls **Destination Agent** to confirm the destination exists and gather context.
3. Calls **Safety & Risk Agent** to check for travel advisories.
4. If safe, calls **Itinerary Agent** with destination context.
5. Calls **Pricing Agent** in parallel with the Itinerary Agent.
6. Merges all results and passes to **Response Formatter Agent**.
7. Returns the final formatted response to the UI.

### Error Handling
- If any downstream agent fails, the Orchestrator retries once, then gracefully degrades (returns partial results).
- Logs all failures to the internal monitoring service.

---

## 2. Itinerary Agent

### Purpose
Generates an intelligent, day-by-day travel itinerary tailored to the user's destination, duration, budget tier, travel style (interests), and special requests.

### Inputs

```json
{
  "destination": "string",
  "durationDays": "number",
  "budget": "budget | mid | luxury",
  "interests": ["string"],
  "travellers": "number",
  "destinationContext": { ... }, // Injected by Orchestrator from Destination Agent
  "notes": "string"
}
```

### Outputs

```json
{
  "tripTitle": "Santorini Escape — 5 Days",
  "days": [
    {
      "day": 1,
      "title": "Arrival & Oia Sunset Walk",
      "description": "Check in to your cliffside suite...",
      "activities": [
        {
          "name": "Oia Village Stroll",
          "duration": "2h",
          "cost": "Free",
          "type": "culture"
        }
      ],
      "accommodation": {
        "name": "Grace Santorini Hotel",
        "stars": 5,
        "pricePerNight": 420
      },
      "meals": ["Breakfast at hotel", "Lunch at To Psaraki", "Dinner at Argo"]
    }
  ],
  "totalEstimatedCost": 2850,
  "currency": "USD"
}
```

### Key Logic
- **Interest Weighting:** Activities are scored against the user's selected interest chips and ranked accordingly.
- **Budget Tiering:**
  - `budget` → Hostels, street food, free attractions
  - `mid` → 3–4 star hotels, mid-range restaurants, paid excursions
  - `luxury` → 5-star resorts, fine dining, private tours
- **Pacing Algorithm:** Ensures a healthy mix of activity and rest. Avoids over-scheduling (max 3 major activities per day).
- **Special Requests NLP:** Parses `notes` field to extract constraints (e.g. "no red-eye flights", "vegetarian meals").

---

## 3. Pricing Agent

### Purpose
Fetches and aggregates real-time pricing data for flights, accommodations, and activities. Tracks price trends and alerts users to price drops.

### Data Sources
- ✈️ Flight APIs: Skyscanner API, Google Flights API
- 🏨 Hotel APIs: Booking.com API, Hotels.com API
- 🎟️ Activities: Viator API, GetYourGuide API

### Inputs

```json
{
  "origin": "string",
  "destination": "string",
  "departureDate": "YYYY-MM-DD",
  "returnDate": "YYYY-MM-DD",
  "travellers": "number",
  "budget": "budget | mid | luxury"
}
```

### Outputs

```json
{
  "flights": {
    "cheapest": {
      "price": 420,
      "currency": "USD",
      "airline": "EasyJet",
      "duration": "3h 45m",
      "stops": 0
    },
    "recommended": { ... },
    "priceHistory": [
      { "date": "2025-05-01", "price": 510 },
      { "date": "2025-06-01", "price": 420 }
    ]
  },
  "accommodation": {
    "options": [
      {
        "name": "Santorini Princess Spa Hotel",
        "stars": 4,
        "pricePerNight": 185,
        "rating": 4.7
      }
    ]
  },
  "totalEstimate": {
    "min": 1299,
    "max": 2100,
    "currency": "USD"
  }
}
```

### Price Tracking
- Stores price snapshots in a time-series database every 6 hours.
- Triggers a **Price Drop Notification** if a price falls >10% from the last observed value.
- Users can subscribe to alerts via email or push notification.

---

## 4. Destination Agent

### Purpose
Acts as the authoritative knowledge base for all destination-related information. Provides cultural context, local tips, best time to visit, visa requirements, language, currency, and hidden gems.

### Knowledge Base
- Covers **10,000+ destinations** worldwide.
- Data sourced from: Wikidata, Lonely Planet API, local tourism board feeds.
- Updated quarterly with community contributions.

### Inputs

```json
{
  "destination": "string",
  "travelDates": {
    "from": "YYYY-MM-DD",
    "to": "YYYY-MM-DD"
  },
  "originCountry": "string"  // For visa requirement checks
}
```

### Outputs

```json
{
  "destination": "Santorini, Greece",
  "country": "Greece",
  "region": "South Aegean",
  "language": "Greek",
  "currency": "Euro (€)",
  "timezone": "EET (UTC+2)",
  "visaRequired": false,
  "bestTimeToVisit": "April–June, September–October",
  "currentSeason": "Peak Summer",
  "weatherSummary": "Hot and dry, 28–34°C in July",
  "topAttractions": [
    "Oia Village",
    "Akrotiri Archaeological Site",
    "Red Beach",
    "Caldera Viewpoints"
  ],
  "localTips": [
    "Book sunset-view restaurants weeks in advance.",
    "Avoid August for fewer crowds and lower prices.",
    "Rent an ATV for flexible island exploration."
  ],
  "hiddenGems": [
    "Pyrgos village — fewer tourists, stunning caldera views",
    "Vlychada Beach — volcanic rock formations, almost empty"
  ],
  "emergencyNumbers": {
    "police": "100",
    "ambulance": "166",
    "tourist": "1571"
  }
}
```

---

## 5. Safety & Risk Agent

### Purpose
Evaluates travel safety for a given destination based on government advisories, recent events, health alerts, and community safety scores. Ensures the platform surfaces relevant risk information before confirming an itinerary.

### Data Sources
- 🏛️ Government advisories: UK FCDO, US State Department, Australian DFAT
- 🏥 Health: WHO travel health notices, CDC travel advisories
- 📰 Real-time events: News API (filtered for safety-relevant events)

### Inputs

```json
{
  "destination": "string",
  "travelDates": {
    "from": "YYYY-MM-DD",
    "to": "YYYY-MM-DD"
  },
  "originCountry": "string"
}
```

### Outputs

```json
{
  "overallRiskLevel": "LOW | MODERATE | HIGH | CRITICAL",
  "governmentAdvisory": {
    "level": 1,
    "description": "Exercise normal precautions",
    "source": "UK FCDO",
    "lastUpdated": "2025-05-15"
  },
  "healthAdvisories": [],
  "safetyScore": 8.4,
  "warnings": [],
  "recommendation": "Safe to travel. No active advisories."
}
```

### Risk Level Actions
| Level | Action |
|-------|--------|
| `LOW` | Proceed with itinerary generation |
| `MODERATE` | Show advisory banner in UI, proceed |
| `HIGH` | Block itinerary generation, show full advisory |
| `CRITICAL` | Block all booking, show emergency guidance |

---

## 6. Personalisation Agent

### Purpose
Learns from a user's past trips, saved destinations, feedback ratings, and interaction patterns to improve future recommendations. Powers the "For You" personalised destination feed.

> **Status:** 🔄 Beta — available to registered users only.

### Data Collected (with consent)
- Destinations searched and saved
- Itineraries generated and rated
- Interest chips selected over time
- Budget tier preferences
- Feedback submitted (thumbs up/down on suggestions)

### Inputs

```json
{
  "userId": "string",
  "sessionContext": {
    "currentSearch": { ... },
    "deviceType": "desktop | mobile"
  }
}
```

### Outputs

```json
{
  "recommendedDestinations": [
    { "name": "Amalfi Coast, Italy", "score": 0.94 },
    { "name": "Kyoto, Japan", "score": 0.91 }
  ],
  "preferredBudget": "mid",
  "travelStyle": ["culture", "food"],
  "suggestedDeparturePeriod": "April–May"
}
```

### Privacy
- All personal data is stored encrypted (AES-256).
- Users can view, export, or delete their profile data at any time.
- No data is shared with third parties without explicit consent.

---

## 7. Response Formatter Agent

### Purpose
Takes the raw, structured JSON outputs from all specialist agents and transforms them into display-ready formats for the Wanderlust UI — including the itinerary modal, destination cards, and pricing summaries.

### Inputs

```json
{
  "itinerary": { ... },
  "pricing": { ... },
  "destinationInfo": { ... },
  "safetyReport": { ... }
}
```

### Outputs

```json
{
  "modal": {
    "title": "Your AI Itinerary",
    "destinationLabel": "✈ Santorini — 5-Day Highlights",
    "days": [
      { "day": 1, "activity": "Arrive & Oia sunset walk..." }
    ]
  },
  "summaryCard": {
    "tripTitle": "Santorini Escape — 5 Days",
    "meta": ["5 nights", "2 travellers", "Mid-range", "4.9 rated"],
    "priceRange": "$1,299 – $2,100"
  },
  "safetyBanner": null
}
```

---

## Agent Communication Protocol

All inter-agent communication uses a structured message envelope:

```json
{
  "messageId": "uuid-v4",
  "fromAgent": "orchestrator",
  "toAgent": "itinerary",
  "timestamp": "ISO-8601",
  "payload": { ... },
  "priority": "normal | high",
  "timeoutMs": 5000
}
```

### Timeout Policy
- Each agent has a **5-second response timeout**.
- If an agent exceeds its timeout, the Orchestrator uses cached data (if available) or skips that agent's result gracefully.

---

## Error Codes

| Code | Agent | Meaning | Recovery |
|------|-------|---------|----------|
| `E001` | Itinerary | Destination not found in knowledge base | Return closest match or ask user to refine |
| `E002` | Pricing | External API rate limit exceeded | Retry with exponential backoff (max 3 attempts) |
| `E003` | Safety | Advisory service unavailable | Skip safety check, show "Advisory unavailable" warning |
| `E004` | Destination | Destination has no entries | Ask user to check spelling |
| `E005` | Orchestrator | Downstream agent timeout | Return partial result with degraded warning |

---

## Files in This Project

```
d:\Travel planner1\
├── index.html              ← Main web app (all HTML, CSS, JS)
├── agents.md               ← This file — AI agent documentation
├── dest_santorini.png      ← Destination image: Santorini, Greece
├── dest_tokyo.png          ← Destination image: Tokyo, Japan
└── hero_travel_banner.png  ← Hero section banner (Maldives aerial)
```

---

## Future Agents (Roadmap)

| Agent | Description | ETA |
|-------|-------------|-----|
| **Visa Agent** | Auto-fills visa application forms, tracks processing times | Q3 2025 |
| **Weather Agent** | Provides hyper-local forecasts, packing suggestions | Q3 2025 |
| **Budget Tracker Agent** | Real-time spend tracking during the trip | Q4 2025 |
| **Photo Agent** | Suggests Instagram-worthy photo spots at each destination | Q4 2025 |
| **Language Agent** | Provides key phrases, offline translation for 50+ languages | Q1 2026 |

---

*© 2025 Wanderlust Travel Planner — Internal Documentation*
