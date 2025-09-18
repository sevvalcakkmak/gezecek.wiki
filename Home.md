# Project Wiki: Gezecek

## Table of Contents
1. [Overview](#overview)
2. [Functional Requirements](#functional-requirements)
   1. [MVP (Phase 1 – Must Have)](#mvp-phase-1--must-have)
   2. [Phase 2 – Nice to Have](#phase-2--nice-to-have)
3. [System Architecture (High-Level)](#system-architecture-high-level)
4. [API Integrations](#api-integrations)
5. [Data Models](#data-models)
6. [User Interface (UI) Flow](#user-interface-ui-flow)
7. [Glossary](#glossary)

## Overview

The **Travel Planner** is a mobil application designed to simplify trip planning. It allows users to search for flights and hotels, and its core differentiator is an intelligent itinerary generator that recommends Points of Interest (POIs) based on user preferences and optimizes their daily schedule to minimize travel time.

## Functional Requirements

### MVP (Phase 1 – Must Have)

These are the essential features required for the first release.

| Feature | Description | User Story |
|---------|-------------|------------|
| **Flight Search** | Basic search for one-way and round-trip flights. | *As a user, I want to search for flights by date and destination so I can book my travel.* |
| | - Search by origin, destination, and departure/return dates.<br>- Display results with price, duration, and number of stops.<br>- Sort and filter results (price, duration, stops). | |
| **Hotel Search** | Basic search for hotels in a destination. | *As a user, I want to find a hotel in my destination that fits my budget and needs.* |
| | - Search by destination and dates.<br>- Display nightly rate and user rating.<br>- Filter by star rating and key amenities (Wi-Fi, breakfast, parking).<br>- Sort by price or rating. | |
| **POI & Itinerary** | The core intelligent planning feature. | *As a user, I want a personalized daily plan that efficiently groups activities I'm interested in, so I don't have to figure it out myself.* |
| | - **Preferences Form:** Collect user interests (e.g., museums, parks, shopping, landmarks).<br>- **POI Recommendations:** Generate a list of POIs based on preferences.<br>- **Route Optimization:** Algorithmically arrange POIs in an efficient order to minimize travel time between them.<br>- **Map Integration:** Display the optimized route and all POIs on an interactive map.<br>- **Travel Time Estimates:** Show estimated transit time (walking/driving) between each activity. | |
| **Trip Plan & Sharing** | Ability to review and save the complete plan. | *As a user, I want to see a summary of my entire trip and save it for later.* |
| | - **Trip Summary Page:** View all selected flights, hotels, and the optimized itinerary.<br>- **Save Functionality:** Persist the trip plan to the browser's local storage (no auth required for MVP). | |

### Phase 2 – Nice to Have

Features planned for future iterations after the MVP is launched.

| Feature | Description |
|---------|-------------|
| **Authentication & Profile** | User accounts to manage trips across devices.<br>- User registration/login (email/password).<br>- JWT-based authentication for API security.<br>- "My Trips" dashboard to view, edit, and delete saved plans. |
| **Extended Trip Planning** | Support for more complex trips.<br>- **Multi-City Trips:** Define trips with multiple destinations (e.g., Paris → Rome → Barcelona).<br>- **Cross-City Optimization:** Expand route optimization to sequence cities efficiently.<br>- **Manual Customization:** Allow users to drag-and-drop to reorder, skip, or add custom activities to the auto-generated itinerary. |
| **Dynamic Updates** | Ensure price and availability data is fresh.<br>- Implement a caching mechanism for API calls (e.g., flight search results).<br>- Automatically refresh results if they are older than a set threshold (e.g., 10 minutes). |
| **Travel Inspiration** | Help users discover new places.<br>- **Inspiration Feed:** Curated list of popular destinations and sample itineraries.<br>- **Personalized Suggestions:** Recommend destinations based on the user's past trips and stated preferences.<br>- **Shareable Links:** Generate a unique, public URL for a trip plan that can be shared with friends and family. |

## System Architecture (High-Level)

*[This section to be completed based on technical requirements]*

## API Integrations

**USER-SESSION-CONTROLLER**
*@RequestMapping("/sessions")*
   - @PostMapping("/create")
   - @GetMapping("/")
   - @GetMapping("/{sessionId}")
   - @DeleteMapping("/{sessionId")

**FLIGHT-CONTROLLER**
*@RequestMapping("/api/flights")*
   - @PostMapping("/round-trip")
   - @PostMapping("/one-way")
   - @GetMapping("/{searchId}")
   - @GetMapping("/test")


*@RequestMapping("/api/v1/hotels")*
   - @PostMapping("/search")
   - @GetMapping("/search/{searchId}")
   - @PostMapping("/search/{searchId}/filter")
   - @GetMapping("/{hotelId}/details")
   - @GetMapping("/{hotelId}/rooms")


*@RequestMapping("/api/v1/pois")*
   - @PostMapping("/search")
   - @GetMapping("/categories")
   - @GetMapping("/popular")
   - @PostMapping("/{poiId}/reviews")


*@RequestMapping("/api/v1/plans")*
   - @PostMapping
   - @GetMapping
   - @GetMapping("/{planId}")
   - @PutMapping("/{planId}")
   - @PostMapping("/{planId}/flights")
   - @PostMapping("/{planId}/hotels")
   - @PostMapping("/{planId}/pois")
   - @DeleteMapping("/{planId}")
   - @PostMapping("/{planId}/duplicate")
   - @GetMapping("/{planId}/cost-breakdown")
   - @PostMapping("/{planId}/share")
   - @GetMapping("/shared/{shareToken}")


*@RequestMapping("/api/v1/locations")*
   - @GetMapping("/search")
   - @GetMapping("/popular")
   - @GetMapping("/{locationId}/weather")


*@RequestMapping("/api/v1/admin")*
   - @GetMapping("/health")
   - @PostMapping("/cache/clear")
   - @GetMapping("/stats")

## Data Models

*[This section to be completed with database schema and data structures]*

## User Interface (UI) Flow

*[This section to be completed with wireframes and user journey maps]*

## Glossary

*[This section to be completed with project-specific terminology and definitions]*