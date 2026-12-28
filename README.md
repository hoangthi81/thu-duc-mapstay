# Thủ Đức MapStay
**A location-aware mobile GIS for finding rental rooms beyond straight-line distance**

Thủ Đức, Ho Chi Minh City · Academic team project · June 2026  
My role: **Team leader and mobile geospatial interaction development**

## Project insight

Two rooms at the same straight-line distance from a campus can have very different travel distances because of the road network. MapStay connects rental attributes with location, accessibility and route visualization so users can make a more informed choice from a single map-based mobile interface.

The project brings together three challenges: retrieving relevant listings, computing a meaningful search area and keeping mobile map interactions usable when device permissions or external services fail.


## System architecture

The Android prototype uses a mobile-first client and a standards-based spatial service. Geocoding, accessibility and routing are separate external services with distinct responsibilities.

```mermaid
flowchart LR
    M["Ionic / Leaflet<br/>Capacitor GPS"] -->|WFS| G["GeoServer"] --> D[("PostGIS")]
    M --> S["Location services<br/>Nominatim · ORS · OSRM"]
```

GeoServer WFS performs feature retrieval using combined CQL conditions, while Leaflet renders returned locations and routes. The course demo accessed a locally hosted GeoServer through an HTTPS tunnel from the Android client. An experimental Flask/PostGIS proximity API was explored separately; it is not the main search path shown above.

## Product walkthrough: from search origin to a rental decision

```mermaid
flowchart LR
    A["Choose origin"] --> B["Search area<br/>+ preferences"]
    B --> C["Browse rooms"]
    C --> D["Get directions"]
```

**Key distinction:** an isochrone describes the area reachable through the road network within a selected distance. A circular buffer represents geometric proximity instead. The fallback keeps a search area available but does not have the same accessibility meaning. Likewise, the dashed straight-line indication is not a navigable route.

## Data and spatial logic

Room features carry a location and descriptive attributes such as rent, capacity and amenities. Spatial and preference filters are combined before results are mapped. Contact data is not included in this public case study.

- **Network search:** the later implementation requests a driving-distance isochrone, converts its boundary coordinates and creates a simplified polygon for the WFS intersection filter. A client-side point-in-polygon check further filters the returned features. Simplification is an approximation, not a guarantee of exact road-network reachability.
- **Fallback search:** when the network polygon is unavailable, a distance filter uses the chosen centre and radius in metres.
- **Directions:** the user's current device location is preferred as the route origin; the selected search marker is used when a device position is unavailable.

## Technical decisions

| Challenge | Design decision | Practical value |
| :--- | :--- | :--- |
| Straight-line distance ignores road connectivity | Request a distance-based OpenRouteService driving isochrone and use its polygon for spatial filtering. | Search results better reflect the modeled road network when the service is available. |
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

## Evidence and scope

Based on the June 2026 course report *Mobile GIS Application for Smart Rental-Room Search*, Chapter 3 (architecture and data), Chapter 4 (application workflow and deployment), and Chapter 5 (individual work and reported outcomes). The design decisions are consistent with the later supplied application snapshot; no independently reproduced accuracy or reliability metric is claimed.

## Repository access

This repository is a public project case study. Application source, private rental records, service configuration and credentials are not published here.
