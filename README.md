# Thủ Đức MapStay

**Mobile GIS for location-aware rental-room discovery in Thủ Đức, Ho Chi Minh City.**

A team-built application that helps students, workers and newcomers explore rental rooms on a map, filter listings by their needs, and understand accessibility based on the road network rather than straight-line distance alone.

> **Project status:** Academic mobile prototype | **My role:** Team leader & mobile geospatial interaction development

## Why this project?

A listing described as "near campus" may be far less convenient in practice because of alleys, road layout or travel distance. MapStay combines room attributes with spatial search and navigation to help users evaluate their options in a single mobile interface.

## User workflow

1. Select a search origin using an address, GPS position or a point on the map.
2. Choose the search distance and filter by rental price, occupancy and amenities.
3. Visualize a road-network-based search area using an OpenRouteService distance isochrone; fall back to a circular buffer when the service is unavailable.
4. Request matching room features through GeoServer WFS and display them as markers and a list.
5. Open a listing to examine its details and request driving directions using OSRM.

## Application architecture

```mermaid
flowchart TD
    A[Android / Ionic Angular app] --> L[Leaflet map interface]
    A --> GPS[Capacitor Geolocation]
    A --> N[Nominatim geocoding]
    A --> ORS[OpenRouteService isochrones]
    A --> OSRM[OSRM directions]
    A -->|WFS and CQL filters| GS[GeoServer]
    GS --> P[(PostgreSQL / PostGIS)]
```

The core mobile workflow uses GeoServer WFS with attribute and spatial filters, then renders returned GeoJSON on the map. The project also includes an experimental Flask/PostGIS proximity API. For the classroom Android demonstration, an HTTPS tunnel was used to reach a locally hosted GeoServer instance.

## Implementation highlights

| Feature | Technical approach |
| --- | --- |
| Mobile mapping | Leaflet map, touch rotation, selectable search origin and location marker |
| Device positioning | Capacitor Geolocation, permission handling, location watch and recentering |
| Geospatial filtering | Distance isochrones / circle fallback; WFS CQL intersection or distance filter combined with attributes |
| Room exploration | GeoJSON markers, room list and detail popups |
| Navigation | OSRM route geometry rendered as a Leaflet polyline, with a clearly approximate dashed-line fallback |
| Android deployment | Ionic/Angular, Capacitor and Android Studio |

The circular and straight-line fallbacks are explicitly approximations, not road-network travel distances.

## My contribution

As **team leader**, I coordinated development and the project handoff while directly implementing the spatial interaction features.

- Initialized the Leaflet map, adjusted the mobile controls and supported touch rotation and search-point selection.
- Integrated native device location through Capacitor, including permissions, real-time position updates and recentering.
- Implemented the OpenRouteService isochrone workflow, converted polygon coordinates for Leaflet and added the circular fallback.
- Developed the OSRM directions workflow, route-layer rendering and clearing, and recovery when routing requests failed.
- Tested the Android interaction workflow reported by the team, coordinated project documentation, and prepared the presentation and demo.

## Technology stack

**Languages:** `TypeScript` · `Python` · `SQL` · `HTML` · `SCSS`

| Area | Technologies |
| --- | --- |
| Mobile interface | Ionic, Angular, TypeScript, Capacitor |
| Interactive maps | Leaflet, OpenStreetMap |
| Spatial database and services | PostgreSQL, PostGIS, GeoServer WFS, CQL, GeoJSON |
| Location and routing | Capacitor Geolocation, Nominatim, OpenRouteService, OSRM |
| Development and delivery | Android Studio, Flask (experimental API), HTTPS tunnel for demo |

## Outcomes and next steps

The project report documents the Android prototype and core search/navigation interactions. It was developed for academic demonstration; this page does not claim an active production app, verified real-time availability or independently reproduced field accuracy. Future work includes verified up-to-date listings, stronger data privacy and deployment controls, and more robust accessibility calculations.

## Repository access

This public README is a project case study. The source code, service credentials, underlying rental data and private reports are not published here.
