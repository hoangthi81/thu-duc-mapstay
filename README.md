# Thủ Đức MapStay
**A location-aware mobile GIS for finding rental rooms beyond straight-line distance**

Thủ Đức, Ho Chi Minh City · Academic team project · June 2026  
My role: **Team leader and mobile geospatial interaction development**

## Project insight

Two rooms at the same straight-line distance from a campus can have very different travel distances because of the road network. MapStay connects rental attributes with location, accessibility and route visualization so users can make a more informed choice from a single map-based mobile interface.

The project brings together three challenges: retrieving relevant listings, computing a meaningful search area and keeping mobile map interactions usable when device permissions or external services fail.

| User need | MapStay's approach |
| :--- | :--- |
| Find a room near a chosen location | GPS, address search or a manually selected map point. |
| Search based on travel distance | A driving-distance isochrone rather than relying only on a circular radius. |
| Match practical preferences | Price, occupancy and amenities combined with spatial filtering. |
| Understand how to get there | Road-network directions displayed inside the mobile map. |

## System architecture

The Android prototype uses a mobile-first client and a standards-based spatial service. Geocoding, accessibility and routing are separate external services with distinct responsibilities.

```mermaid
flowchart TB
    U["User"] --> APP
    subgraph CLIENT["Mobile application"]
        APP["Ionic / Angular and Capacitor"]
        APP --> MAP["Leaflet map interaction"]
        APP --> GPS["Native geolocation"]
        APP --> FILTER["Spatial and attribute filters"]
    end
    subgraph DATA["Spatial data services"]
        GS["GeoServer WFS / CQL"] --> DB[("PostgreSQL / PostGIS")]
    end
    subgraph NETWORK["External location services"]
        N["Nominatim<br/>Address lookup"]
        ORS["OpenRouteService<br/>Distance isochrone"]
        OSRM["OSRM<br/>Driving directions"]
    end
    APP -->|"Address"| N
    FILTER -->|"Origin and distance in metres"| ORS
    FILTER -->|"Polygon or distance + attributes"| GS
    GS -->|"GeoJSON rooms"| MAP
    MAP -->|"Selected property and origin"| OSRM
    OSRM -->|"Route geometry"| MAP
```

GeoServer WFS performs feature retrieval using combined CQL conditions, while Leaflet renders returned locations and routes. The course demo accessed a locally hosted GeoServer through an HTTPS tunnel from the Android client. An experimental Flask/PostGIS proximity API was explored separately; it is not the main search path shown above.

## Product walkthrough: from search origin to a rental decision

```mermaid
flowchart TD
    O["Choose origin: GPS, address or map point"] --> P["Set distance and rental preferences"]
    P --> Q{"Road-network area available?"}
    Q -->|"Yes"| A["Driving-distance isochrone"]
    Q -->|"No"| B["Circular distance approximation"]
    A --> C["Apply spatial and attribute filters"]
    B --> C
    C --> D["Display matching rooms and listing details"]
    D --> E["Select room and request directions"]
    E --> F{"Route available?"}
    F -->|"Yes"| G["Road-network route"]
    F -->|"No"| H["Dashed straight-line approximation"]
```

**Key distinction:** an isochrone describes the area reachable through the road network within a selected distance. A circular buffer represents geometric proximity instead. The fallback keeps a search area available but does not have the same accessibility meaning. Likewise, the dashed straight-line indication is not a navigable route.

## Technical decisions

| Challenge | Design decision | Practical value |
| :--- | :--- | :--- |
| Straight-line distance ignores road connectivity | Request a distance-based OpenRouteService driving isochrone and use its polygon for spatial filtering. | Search results better reflect the modeled road network when the service is available. |
| Spatial and rental filters must work together | Build combined CQL conditions for attributes and location using intersection or distance. | Users do not have to inspect irrelevant locations one by one. |
| Browser geolocation was unreliable in the APK | Use Capacitor Geolocation with Android permissions, position watching and recentering. | Makes location interaction suitable for a native mobile build. |
| Routing control had Android WebView issues | Request OSRM route geometry directly over HTTPS and render it with Leaflet. | Gives the application direct control over route display and map bounds. |
| External services can fail | Provide a circular search fallback and a visually distinct dashed-line route fallback. | Keeps the interface responsive without presenting approximations as road-network routes. |

## My contribution

As team leader, I coordinated the project while directly developing the map interaction and mobile location workflows.

**Mobile map and positioning.** I configured the Leaflet interface, touch rotation, selectable search origin and map reset controls. I integrated native geolocation permission handling, real-time location updates and recentering for Android.

**Accessibility modeling.** I implemented the OpenRouteService isochrone request, converted returned polygon coordinates into the order expected by Leaflet and added the circular buffer fallback.

**Navigation and resilience.** After encountering routing-control issues in Android WebView, I used the OSRM service directly, converted route geometry into map polylines, managed route removal and bounds, and added a dashed-line fallback for failed requests.

**Project coordination.** I aligned the team report, slides and presentation with the documented application flow, and coordinated the final demonstration.

## Results and validation

The course report records an Android prototype that combined spatial search, listing details, live device position and routing in a single map interface.

| Validation area | Reported evidence |
| :--- | :--- |
| Mobile interaction | Map rotation, search-point selection, location permission and recentering implemented. |
| Spatial search | Isochrone and circular fallback workflows connected to location and attribute filtering. |
| Results interface | Markers, listing details and route visualizations documented. |
| Recovery behavior | Direct OSRM integration, dashed-line fallback, route clearing and map reset documented. |

This demonstrates a functional academic workflow, not a production rental marketplace. Listing freshness, real-world access estimates, service availability and verified accuracy need further evaluation. The earlier private source archive is not claimed to reproduce every feature of the later documented classroom demo.

## Technology stack

**Languages:** TypeScript · Python · SQL · HTML · SCSS

| Layer | Technologies |
| :--- | :--- |
| Mobile application | Ionic, Angular, Capacitor, Android Studio |
| Interactive maps | Leaflet, OpenStreetMap |
| Spatial storage and services | PostgreSQL, PostGIS, GeoServer WFS, CQL, GeoJSON |
| Location and routing | Capacitor Geolocation, Nominatim, OpenRouteService, OSRM |
| Additional explored component | Flask and PostGIS proximity API |

## Repository access

This repository is a public project case study. Application source, private rental records, service configuration and credentials are not published here.
