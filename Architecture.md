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
  ITN --> RTG["routing-service"]
  RTG --> ORS["OpenRouteService"]

  FLT --> BK["Booking.com via RapidAPI"]
  HTL --> BK

  UI --> Storage
  Storage --> UI
```

***

## Sequence — Generate Itinerary
```mermaid
sequenceDiagram
  participant App as "React Native"
  participant GW as "api-gateway"
  participant BFF as "bff-mobile"
  participant ITN as "itinerary-service"
  participant RTG as "routing-service"
  participant ORS as "OpenRouteService"

  App->>GW: POST /plan/generate {city, dates, prefs, hotelLocation?}
  GW->>BFF: route
  BFF->>ITN: generatePlan(...)
  ITN->>RTG: fetchPOICandidates(city, categories, bounds)
  RTG->>ORS: POIs / Geocode
  ORS-->>RTG: POI list (coords, hours)
  RTG-->>ITN: candidates[]
  ITN->>RTG: buildMatrix(candidates, mode=walk/public)
  RTG->>ORS: Matrix/Directions
  ORS-->>RTG: time/distance matrix
  RTG-->>ITN: matrix
  ITN-->>BFF: itinerary JSON (days -> stops -> times)
  BFF-->>App: itinerary + map-ready coordinates
  App-->>App: Save to AsyncStorage
```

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