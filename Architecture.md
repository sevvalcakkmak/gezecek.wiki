## System Architecture
```mermaid
flowchart LR
  subgraph Mobile["React Native App"]
    UI["Search & Plan UI"]
    Storage["AsyncStorage"]
  end

  UI -->|REST JSON| GW["api-gateway"]
  GW --> BFF["bff-mobile"]

  BFF --> FLT["flight-service"]
  BFF --> HTL["hotel-service"]
  BFF --> ITN["itinerary-service"]

  FLT --> BK["Booking.com via RapidAPI"]
  HTL --> BK
  ITN --> ORS["OpenRouteService"]

  UI --> Storage
  Storage --> UI
```
* **Mobile -> api-gateway:** HTTPS + JSON (REST). One front door: CORS, light rate-limit, versioning (`/api/v1`).
* **Gateway -> BFF:** Just routing. BFF shapes/merges data for mobile.
* **BFF -> flight-service / hotel-service / itinerary-service:** Internal REST. BFF delegates work and aggregates results.
* **flight-service -> Booking (RapidAPI):** Get flight prices/options.
* **hotel-service -> Booking (RapidAPI):** Get hotel results.
* **itinerary-service -> OpenRouteService:** Ask for POIs and travel times (matrix/directions) directly.
* **React Native - AsyncStorage:** Store last itinerary.

***

## Sequence — Generate Itinerary
```mermaid
sequenceDiagram
  participant App as "React Native"
  participant GW as "api-gateway"
  participant BFF as "bff-mobile"
  participant ITN as "itinerary-service"
  participant ORS as "OpenRouteService"

  App->>GW: POST /plan/generate {city, dates, interests, pace, hotelLocation}
  GW->>BFF: route
  BFF->>ITN: generatePlan(...)
  ITN->>ORS: POIs/Geocode (by city & categories)
  ORS-->>ITN: POI list (coords)
  ITN->>ORS: Matrix (time/distance between chosen POIs)
  ORS-->>ITN: matrix
  ITN->>ORS: (optional) Directions for final order
  ORS-->>ITN: routes/polylines
  ITN-->>BFF: Itinerary JSON (days -> stops -> times)
  BFF-->>App: map-friendly response
  App-->>App: Save to AsyncStorage
```
* App `POST /plan/generate` (city, dates, interests, pace, hotel location).
* BFF forwards to itinerary-service.
* itinerary-service calls OpenRouteService to:
  * get POI candidates for the city/categories,
  * get a time/distance matrix between chosen POIs (walk/drive as needed),
  * (optional) get directions for the final order (for polylines).
* itinerary-service orders POIs into days, respects opening hours and walking cap, computes ETAs.
* BFF returns a map-friendly payload -> App.
* App saves a copy to AsyncStorage.

***

## Sequence — Hotel Search
```mermaid
sequenceDiagram
  participant App as "React Native"
  participant GW as "api-gateway"
  participant BFF as "bff-mobile"
  participant HTL as "hotel-service"
  participant BK as "Booking.com (RapidAPI)"

  App->>GW: POST /search/hotels {city, checkIn, checkOut, filters}
  GW->>BFF: route
  BFF->>HTL: searchHotels(...)
  HTL->>BK: /hotels/search (RapidAPI)
  BK-->>HTL: results (price/night, rating, amenities)
  HTL-->>BFF: normalized hotels[]
  BFF-->>App: hotels[] (+ pins)
```
* App `POST /search/hotels` (city, dates, filters).
* BFF -> hotel-service -> Booking (RapidAPI).
* hotel-service normalizes to `HotelOption[]` -> BFF -> App (cards + map pins).
* On provider failure show a friendly message.

***

## Sequence — Flight Search
```mermaid
sequenceDiagram
  participant App as "React Native"
  participant GW as "api-gateway"
  participant BFF as "bff-mobile"
  participant FLT as "flight-service"
  participant BK as "Booking.com (RapidAPI)"

  App->>GW: POST /search/flights {origin, destination, departDate, returnDate, filters}
  GW->>BFF: route
  BFF->>FLT: searchFlights(...)
  FLT->>BK: /flights/search (RapidAPI)
  BK-->>FLT: results (price, duration, stops, legs)
  FLT-->>BFF: normalized flightOptions[]
  BFF-->>App: flightOptions[] (sortable/filterable)
```
* App `POST /search/flights` (origin, destination, depart/return, filters).
* BFF -> **flight-service** -> **Booking (RapidAPI)**.
* flight-service normalizes to **`FlightOption[]`** -> BFF -> App (sortable/filterable).
* On provider failure show a friendly message.

***

## Data Models (Canonical)
```mermaid
classDiagram
  class HotelOption {
    id: string
    name: string
    lat: number
    lon: number
    pricePerNight: number
    rating: number
    amenities: string[]
  }

  class FlightOption {
    id: string
    carrier: string
    totalPrice: number
    totalDurationMin: int
    stops: int
    outLeg: Segment[]
    inLeg: Segment[]
  }

  class POI {
    id: string
    name: string
    lat: number
    lon: number
    category: string
    rating: number
    openHours: string
  }

  class Itinerary {
    id: string
    city: string
    startDate: date
    endDate: date
    days: Day[]
  }

  class Day {
    date: date
    stops: Stop[]
  }

  class Stop {
    poiId: string
    eta: datetime
    stayMinutes: int
    legFromPrev: Leg
  }

  class Leg {
    distanceMeters: int
    durationSeconds: int
    mode: string
    polyline: string
  }

  Itinerary "1" o-- "*" Day
  Day "1" o-- "*" Stop
  Stop "1" --> "1" POI
```