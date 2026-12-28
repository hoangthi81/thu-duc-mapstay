# Thủ Đức MapStay

**Find a room by road-network accessibility, not just distance on a map.**

Thủ Đức, Ho Chi Minh City · Academic team project · June 2026  
My role: **Team leader and mobile geospatial interaction development**

## Why this project matters

Imagine two rooms that are equally close to a campus on a map. One may be directly accessible, while the other requires a long detour along connecting roads. A straight-line radius treats them similarly.

MapStay was designed around this difference between geographic proximity and road-network access. The Android prototype combines rental preferences, location-aware search and road-based directions so users can explore rooms according to their practical travel needs, rather than browsing a list of addresses alone.

## What makes it different

- **Accessibility as a search criterion.** MapStay uses a driving-distance isochrone to estimate a reachable area, then combines the spatial boundary with room attributes such as rent, occupancy and amenities.
- **Search and navigation in one interaction.** The chosen search origin defines the discovery area. The device's current location, when available, can then be used for directions to a selected room.
- **Graceful service failure.** When the accessibility service is unavailable, a circular buffer keeps proximity search available. When routing fails, a dashed straight line provides approximate orientation, visually distinct from a road route. The two approximations have different meanings and are not presented as equivalent to the main result.

## My contribution

As team leader, I coordinated the team’s work and directly developed the mobile map, positioning, accessibility and route interactions. In particular, I addressed two Android-specific issues identified during development.

| Challenge I addressed | What I implemented | Why it mattered |
| :--- | :--- | :--- |
| Browser geolocation did not work reliably in the APK | Integrated Capacitor Geolocation, Android location permissions, position watching and recentering. | Connects the map to the user's actual device location. |
| A circular search cannot represent road connectivity | Integrated OpenRouteService driving-distance polygons, coordinate-order conversion and a circular fallback. | Supports a modeled network-reach search rather than geometric proximity alone. |
| Routing controls encountered Android WebView issues | Requested OSRM route geometry directly over HTTPS and rendered it as Leaflet polylines, with route clearing and error recovery. | Gives the application control over the display and makes failures less disruptive. |
| Mobile workflows needed consistent interaction and presentation | Configured touch rotation, selectable origin and reset controls; coordinated reports, slides and the demonstration. | Connects the technical components into a coherent user workflow. |

## System architecture

The mobile app integrates a standards-based spatial data service and separate external services for geocoding, accessibility and directions.

```mermaid
flowchart LR
    M["Ionic / Leaflet<br/>Capacitor GPS"] -->|WFS| G["GeoServer"] --> D[("PostGIS")]
    M --> S["Location services<br/>Nominatim · ORS · OSRM"]
```

GeoServer WFS retrieves features with combined CQL conditions, and Leaflet renders returned locations and route geometry. The classroom Android demonstration accessed a locally hosted GeoServer through an HTTPS tunnel. An experimental Flask/PostGIS proximity API was explored separately; it is not the main search path.

## From search origin to rental decision

```mermaid
flowchart LR
    A["Choose origin"] --> B["Search area<br/>+ preferences"]
    B --> C["Browse rooms"]
    C --> D["Get directions"]
```

The user selects an origin, sets a travel distance and rental preferences, views matching room features and requests directions to a selected room.

**Under the hood:** the later implementation requests a driving-distance isochrone, converts the boundary for visualization and uses a simplified polygon in a WFS intersection query, combined with rental attributes. A point-in-polygon check further filters returned room locations. Simplification approximates the boundary; it does not guarantee exact real-world accessibility. When the polygon is unavailable, the distance filter uses the selected centre and radius in metres.

## Results and validation

The course report documents the Android prototype's map rotation, search-origin selection, device-position permissions and recentering, spatial and attribute-filtering workflow, listing details, route visualization and fallback behaviors.

**What this demonstrates:** applying spatial analysis to a familiar daily decision and integrating it with real mobile constraints, including permissions, coordinate handling and unreliable external services.

This is not a live rental marketplace or an independently validated travel-distance model. Listing freshness, data privacy, service availability and accessibility estimates would need further verification before production use. The earlier private source archive is not claimed to reproduce every feature in the later classroom demonstration.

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

Based on the June 2026 course report *Mobile GIS Application for Smart Rental-Room Search*, Chapters 3–4 (architecture, workflow and deployment) and Chapter 5 (individual work and reported outcomes), together with the later supplied application snapshot. No independently reproduced accuracy or reliability metric is claimed.

## Repository access

This public case study documents the project and my contribution. Application source, private rental records, service configuration and credentials are kept private.
