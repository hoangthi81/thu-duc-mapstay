# Thủ Đức MapStay

**Mobile GIS for accessibility-first rental-room discovery.**

Thủ Đức, Ho Chi Minh City, Vietnam · Academic team project · June 2026

## Project overview

Two rental rooms may appear equally close to a university on a map, yet take different routes to reach because of the surrounding road network. MapStay brings this difference into the room-search experience by combining **spatial accessibility, rental preferences and mobile navigation**.

Designed for students, workers and newcomers to Thủ Đức, the Android application lets users select a search origin, define a travel-distance limit, filter room listings by rent, occupancy and amenities, and explore the results directly on a map. A selected room can then be connected to the user's current location through road-network directions.

## My contribution

As team leader, I coordinated project development and directly implemented the mobile geospatial interactions.

- **Mobile map & positioning:** Developed the Leaflet map, touch rotation, selectable search origin, recentering and reset controls. Integrated Capacitor Geolocation and Android location permissions to support real-device positioning.
- **Spatial accessibility:** Implemented OpenRouteService driving-distance isochrones, coordinate-order conversion, polygon visualization and a circular search fallback when the service is unavailable.
- **Navigation:** Integrated OSRM routing directly over HTTPS, rendered route geometry as Leaflet polylines and handled route clearing and failure recovery.
- **Team coordination:** Coordinated the implementation, testing and presentation of the Android prototype.

## System architecture

MapStay uses a three-layer architecture: **PostgreSQL/PostGIS** stores room attributes and geometry, **GeoServer** provides spatial services, and the **Ionic/Leaflet** mobile interface manages user interaction.

<p align="center">
  <img src="architecture.svg" alt="Three-layer MapStay architecture linking PostGIS, GeoServer, the Ionic mobile app, user interaction, map and location services, and external routing APIs." width="850" />
</p>

The application requests room features through GeoServer WFS with combined spatial and attribute filters. GeoJSON results are rendered on the map, without connecting the mobile app directly to the database. An HTTPS tunnel connected the Android APK to the local GeoServer during demonstration.

## Accessibility-first search

Instead of relying solely on a radius around a search point, the application estimates a reachable area along the road network. It then combines that area with the user's rental preferences to narrow the available choices.

| Stage | Method | Role in the workflow |
| :--- | :--- | :--- |
| Select search origin | Map interaction, GPS or Nominatim geocoding | Define where the user wants to search. |
| Model accessibility | OpenRouteService driving-distance isochrone | Estimate locations reachable within the selected road-network distance. |
| Find matching rooms | GeoServer WFS, CQL and spatial intersection | Combine the search polygon with rent, occupancy and amenity conditions. |
| Review room details | Leaflet markers and popups | Explore the resulting room locations and their attributes on the map. |
| Navigate to a selected room | OSRM route geometry | Calculate directions from the current device location when available. |

The search origin and navigation origin are deliberately distinct. A user can search around a university or workplace, then plan a journey from their actual position when visiting a room.

## Mobile interaction & fallback logic

The Android deployment introduced challenges beyond developing the web map itself: browser geolocation may not work reliably in an APK, and route controls may behave differently inside an Android WebView.

| Situation | Primary approach | Alternative or recovery |
| :--- | :--- | :--- |
| Device positioning | Capacitor Geolocation with Android permissions | Use the selected search origin when device position is unavailable. |
| Reachable search area | OpenRouteService isochrone | Use a circular buffer as an approximate proximity search. |
| Route rendering | Direct OSRM HTTPS request and Leaflet polyline | If routing fails, show a dashed straight-line connection for orientation. |
| Access to local GeoServer from Android | HTTPS connection through ngrok during demonstration | Maintain a stable service URL across network changes. |

A circular buffer is not equivalent to a network isochrone, and a straight line is not a route. Distinct visual representations preserve that distinction while keeping the main interaction usable when external services fail.

## Validation & practical application

The team developed and demonstrated an Android APK with device positioning, selectable search areas, spatial and attribute filtering, room details and route visualization. The combination of network-based accessibility and mobile map interaction supports more informed rental decisions than an address list or straight-line search alone.

MapStay is an academic prototype. Reachability and routes are modeled estimates, and a practical deployment would require up-to-date rental listings and additional service and data-quality validation.

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Mobile application | Ionic, Angular, Capacitor, Android Studio |
| Interactive maps | Leaflet, OpenStreetMap |
| Spatial storage & services | PostgreSQL, PostGIS, GeoServer WFS, CQL, GeoJSON |
| Accessibility & routing | Nominatim, OpenRouteService, OSRM, Capacitor Geolocation |
| Deployment | HTTPS, ngrok |

**Languages:** TypeScript · JavaScript · SQL · HTML · SCSS · Python (prototyped proximity API)
