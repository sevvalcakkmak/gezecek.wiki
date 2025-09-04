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

  FLT --> KW[Kiwi.com via RapidAPI]
  HTL --> BK["Booking.com via RapidAPI"]
  ITN --> ORS["OpenRouteService"]

  UI --> Storage
  Storage --> UI
```
* **Mobile -> api-gateway:** HTTPS + JSON (REST). One front door: CORS, light rate-limit, versioning (`/api/v1`).
* **Gateway -> BFF:** Just routing. BFF shapes/merges data for mobile.
* **BFF -> flight-service / hotel-service / itinerary-service:** Internal REST. BFF delegates work and aggregates results.
* **flight-service -> Kiwi (RapidAPI):** Get flight prices/options.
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

  App->>GW: POST /hotels/search {city, checkIn, checkOut, filters}
  GW->>BFF: route
  BFF->>HTL: searchHotels(...)
  HTL->>BK: /hotels/search (RapidAPI)
  BK-->>HTL: results (price/night, rating, amenities)
  HTL-->>BFF: normalized hotels[]
  BFF-->>App: hotels[] (+ pins)
```
* App `POST /hotels/search` (city, dates, filters).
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
  participant BK as "Kiwi.com (RapidAPI)"

  App->>GW: POST /flights/search {origin, destination, departDate, returnDate, filters}
  GW->>BFF: route
  BFF->>FLT: searchFlights(...)
  FLT->>BK: /flights/search (RapidAPI)
  BK-->>FLT: results (price, duration, stops, legs)
  FLT-->>BFF: normalized flightOptions[]
  BFF-->>App: flightOptions[] (sortable/filterable)
```
* App `POST /flights/search` (origin, destination, depart/return, filters).
* BFF -> **flight-service** -> **Kiwi (RapidAPI)**.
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

## Entity Relationship Diagram
```mermaid
erDiagram
    TravelPlan {
        string id PK
        string name
        string createdAt
        string updatedAt
        enum status
        enum tripType
        object dates
        object estimatedTotalCost
        string notes
        string[] tags
    }
    
    UserSession {
        string sessionId PK
        string createdAt
        string lastActivity
        object preferences
    }
    
    Location {
        string id PK
        string name
        string code
        enum type
        string countryCode
        object coordinates
    }
    
    Destination {
        string id PK
        string arrivalDate
        string departureDate  
    }
    
    FlightSearchParams {
        enum tripType
        string departureDate
        string returnDate
        enum cabinClass
        enum sortBy
        number maxStopsCount
        number priceStart
        number priceEnd
        string searchId
    }
    
    FlightOption {
        string id PK
        number price
        string currency
        string bookingUrl
        number quality
        number popularity
        boolean isRefundable
        string baggageInfo
    }
    
    FlightSearchResult {
        string searchId PK
        string timestamp
        number totalResults
    }
    
    HotelSearchParams {
        string checkIn
        string checkOut
        object guests
        object priceRange
        number[] starRating
        string[] amenities
        string searchId
    }
    
    HotelOption {
        string id PK
        number price
        string currency
        number totalPrice
        number pricePerNight
        string bookingUrl
        string cancellationPolicy
        boolean isRefundable
        number popularity
    }
    
    Hotel {
        string id PK
        string name
        string address
        object coordinates
        number starRating
        number rating
        number reviewCount
        string[] images
        string[] amenities
        string description
    }
    
    HotelRoom {
        string id PK
        string name
        string description
        object capacity
        string bedType
        string[] amenities
        string[] images
    }
    
    HotelSearchResult {
        string searchId PK
        string timestamp
        number totalResults
    }
    
    POISearchParams {
        number radius
        string[] categories
        number[] priceLevel
        number rating
        boolean isOpen
        string language
        string searchId
    }
    
    POI {
        string id PK
        string name
        string description
        string category
        string subcategory
        string address
        object coordinates
        number rating
        number reviewCount
        number priceLevel
        object openingHours
        string website
        string phone
        string[] images
        number recommendedDuration
        string[] bestTimeToVisit
        number distanceFromLocation
    }
    
    POISearchResult {
        string searchId PK
        string timestamp
        number totalResults
    }
    
    FlightSegment {
        string flightNumber
        string aircraft
        string departureTime
        string arrivalTime
        number duration
        enum cabinClass
    }
    
    Airport {
        string code PK
        string name
        string city
        string country
    }
    
    Carrier {
        string code PK
        string name
        string logo
    }
    
    %% Relationships
    UserSession ||--o{ TravelPlan : "saves"
    TravelPlan ||--o{ Destination : "has"
    TravelPlan ||--o{ FlightSearchResult : "caches"
    TravelPlan ||--o{ HotelSearchResult : "caches"
    TravelPlan ||--o{ POISearchResult : "caches"
    TravelPlan ||--o| FlightOption : "selectedFlight"
    TravelPlan ||--o{ HotelOption : "selectedHotels"
    TravelPlan ||--o{ POI : "selectedPOIs"
    
    Destination ||--o{ Location : "contains"
    
    FlightSearchParams ||--|| Destination : "origin"
    FlightSearchParams ||--|| Destination : "destination"
    FlightSearchResult ||--|| FlightSearchParams : "has"
    FlightSearchResult ||--o{ FlightOption : "contains"
    
    FlightOption ||--o{ FlightSegment : "has"
    FlightSegment ||--|| Airport : "origin"
    FlightSegment ||--|| Airport : "destination"
    FlightSegment ||--|| Carrier : "operatedBy"
    
    HotelSearchParams ||--|| Location : "at"
    HotelSearchResult ||--|| HotelSearchParams : "has"
    HotelSearchResult ||--o{ HotelOption : "contains"
    HotelOption ||--|| Hotel : "for"
    HotelOption ||--|| HotelRoom : "books"
    
    POISearchParams ||--|| Location : "near"
    POISearchResult ||--|| POISearchParams : "has"
    POISearchResult ||--o{ POI : "contains"
```

## System Flow Diagram
```mermaid
flowchart TD
    A[User Session Start] --> B[Initialize UserSession]
    B --> C[Create New TravelPlan]
    
    C --> D[Flight Search]
    D --> E[FlightSearchParams]
    E --> F[Call Flight API]
    F --> G[FlightSearchResult]
    G --> H[Cache Results]
    H --> I[Display Flight Options]
    
    I --> J{User Selects Flight?}
    J -->|Yes| K[Add FlightOption to TravelPlan]
    J -->|No| I
    
    K --> L[Hotel Search]
    L --> M[HotelSearchParams]
    M --> N[Call Hotel API]
    N --> O[HotelSearchResult]
    O --> P[Cache Results]
    P --> Q[Display Hotel Options]
    
    Q --> R{User Selects Hotel?}
    R -->|Yes| S[Add HotelOption to TravelPlan]
    R -->|No| Q
    
    S --> T[POI Search]
    T --> U[POISearchParams]
    U --> V[Call POI API]
    V --> W[POISearchResult]
    W --> X[Cache Results]
    X --> Y[Display POI Suggestions]
    
    Y --> Z{User Selects POIs?}
    Z -->|Yes| AA[Add POIs to TravelPlan]
    Z -->|No| Y
    
    AA --> BB[Calculate Total Cost]
    BB --> CC[Update Plan Status]
    CC --> DD[Save to UserSession]
    DD --> EE[Plan Complete]
    
    %% Styling
    classDef searchNode fill:#e1f5fe,stroke:#01579b,color:#000
    classDef resultNode fill:#f3e5f5,stroke:#4a148c,color:#000
    classDef decisionNode fill:#fff3e0,stroke:#e65100,color:#000
    classDef actionNode fill:#e8f5e8,stroke:#2e7d32,color:#000
    
    class D,L,T searchNode
    class G,O,W resultNode
    class J,R,Z decisionNode
    class K,S,AA,BB,CC,DD actionNode
```
## Architecture Overview
```mermaid
graph TB
    subgraph "User Layer"
        UI[User Interface]
        Cache[Browser Cache]
    end
    
    subgraph "Data Layer"
        Session[UserSession]
        Plans[TravelPlan Collection]
    end
    
    subgraph "Search Systems"
        FS[Flight Search System]
        HS[Hotel Search System]
        PS[POI Search System]
    end
    
    subgraph "External APIs"
        FA[Flight API]
        HA[Hotel API]
        PA[POI API]
    end
    
    subgraph "Data Models"
        FM[Flight Models]
        HM[Hotel Models]
        PM[POI Models]
        CM[Core Models]
    end
    
    UI --> Cache
    UI --> Session
    Session --> Plans
    
    UI --> FS
    UI --> HS
    UI --> PS
    
    FS --> FA
    HS --> HA
    PS --> PA
    
    FS --> FM
    HS --> HM
    PS --> PM
    
    Session --> CM
    Plans --> CM
    Plans --> FM
    Plans --> HM
    Plans --> PM
    
    Cache --> FS
    Cache --> HS
    Cache --> PS
    
    %% Styling
    classDef userLayer fill:#e3f2fd,stroke:#1976d2
    classDef dataLayer fill:#f1f8e9,stroke:#388e3c
    classDef searchLayer fill:#fff8e1,stroke:#f57c00
    classDef apiLayer fill:#fce4ec,stroke:#c2185b
    classDef modelLayer fill:#f3e5f5,stroke:#7b1fa2
    
    class UI,Cache userLayer
    class Session,Plans dataLayer
    class FS,HS,PS searchLayer
    class FA,HA,PA apiLayer
    class FM,HM,PM,CM modelLayer
```

## Core Entities Detail
```mermaid
classDiagram
    class TravelPlan {
        +string id
        +string name
        +Date createdAt
        +Date updatedAt
        +PlanStatus status
        +TripType tripType
        +Destination[] destinations
        +DateRange dates
        +FlightOption selectedFlight
        +HotelOption[] selectedHotels
        +POI[] selectedPOIs
        +CostEstimate estimatedTotalCost
        +string notes
        +string[] tags
        
        +calculateTotalCost()
        +addFlight(flight)
        +addHotel(hotel)
        +addPOI(poi)
        +updateStatus(status)
    }
    
    class UserSession {
        +string sessionId
        +Date createdAt
        +Date lastActivity
        +TravelPlan[] savedPlans
        +TravelPlan currentPlan
        +UserPreferences preferences
        
        +savePlan(plan)
        +loadPlan(planId)
        +deletePlan(planId)
        +updatePreferences(prefs)
    }
    
    class FlightOption {
        +string id
        +number price
        +string currency
        +string bookingUrl
        +FlightInfo flightInfo
        +number quality
        +boolean isRefundable
        
        +getFlightDetails()
        +calculateDuration()
        +getCarrierInfo()
    }
    
    class HotelOption {
        +string id
        +Hotel hotel
        +HotelRoom room
        +number price
        +string bookingUrl
        +boolean isRefundable
        
        +calculateTotalCost()
        +getAmenities()
        +getCancellationPolicy()
    }
    
    class POI {
        +string id
        +string name
        +string category
        +Location coordinates
        +number rating
        +number priceLevel
        +OpeningHours hours
        
        +isOpen(datetime)
        +getDistanceFrom(location)
        +getEstimatedVisitDuration()
    }
    
    class Location {
        +string id
        +string name
        +string code
        +LocationType type
        +Coordinates coordinates
        
        +getDistance(otherLocation)
        +isAirport()
        +isCity()
    }
    
    %% Relationships
    TravelPlan "1" --> "0..*" FlightOption
    TravelPlan "1" --> "0..*" HotelOption
    TravelPlan "1" --> "0..*" POI
    TravelPlan "1" --> "1..*" Location
    UserSession "1" --> "0..*" TravelPlan
    FlightOption --> Location : origin/destination
    HotelOption --> Location : location
    POI --> Location : location
```

## API Integration Pattern
```mermaid
graph LR
    subgraph "Search Flow"
        A[User Input] --> B[Validation]
        B --> C[Build Params]
        C --> D[Cache Check]
        D --> E{Cache Hit?}
        E -->|Yes| F[Return Cached]
        E -->|No| G[API Call]
        G --> H[Process Response]
        H --> I[Cache Result]
        I --> J[Return to UI]
        F --> J
    end
    
    subgraph "Error Handling"
        G --> K{API Error?}
        K -->|Yes| L[Fallback Strategy]
        K -->|No| H
        L --> M[Show Error Message]
        L --> N[Retry Option]
    end
    
    style A fill:#e8f5e8
    style J fill:#e8f5e8
    style K fill:#ffebee
    style L fill:#ffebee
```