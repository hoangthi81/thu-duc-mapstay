# Thủ Đức MapStay

**Mobile GIS for road-network-based rental discovery**

Thủ Đức, Ho Chi Minh City, Vietnam · Academic team project · June 2026

## Project overview

A room within a short straight-line distance of a campus may still be difficult to reach because of the surrounding road network. Thủ Đức MapStay is an Android application prototype designed to make this distinction part of the rental search.

The application combines a selectable search location, filters for rent, occupancy and amenities, and spatial accessibility analysis. Users can explore rooms within a modeled reachable area, view listing details on the map, and request road-network directions to a selected room. This connects the search for a suitable room with the practical question of how to get there.

## My contribution

**Team leader · Mobile GIS development**

My technical work focused on the spatial interaction of the mobile application, together with coordinating the team's development and demonstration.

- **Map interaction:** Configured Leaflet's mobile map controls, touch rotation, selectable search origin, recentering and route reset.
- **Device positioning:** Integrated Capacitor Geolocation, Android location permissions and position updates to support GPS-based interaction in the APK.
- **Accessibility analysis:** Integrated OpenRouteService isochrones, converted coordinate order for polygon visualization and implemented a circular search fallback.
- **Navigation:** Integrated direct OSRM requests and rendered the returned route as a Leaflet polyline, with route clearing and a dashed-line alternative when routing was unavailable.

## System architecture

The system follows a three-layer architecture: PostgreSQL/PostGIS stores room attributes and geometry; GeoServer publishes spatial features; and the Ionic/Leaflet application handles mobile map interaction.

<p align="center">
  <img src="architecture.svg" alt="MapStay architecture showing the PostGIS database, GeoServer, Android mobile application, user, positioning and external mapping services." width="850" />
</p>

GeoServer WFS provides the spatial and attribute-filtered listings as GeoJSON. Nominatim, OpenRouteService and OSRM support geocoding, accessibility analysis and routing, respectively. An HTTPS tunnel was used to connect the APK to the local GeoServer during the team's demonstration.

## Spatial search and navigation

The distinction between geometric proximity and network accessibility determines how the application searches for rooms. The selected origin and travel-distance limit define a driving-distance isochrone. Rental attributes are combined with spatial filtering to identify suitable listings. A user can search around a chosen campus or workplace, then use their current device location for directions when GPS is available.

| Function | Approach | Result or fallback |
| :--- | :--- | :--- |
| Location | GPS or manually selected search origin | Search and navigation can use the selected origin when GPS is unavailable. |
| Search area | ORS driving-distance isochrone | Fall back to a circular proximity search. |
| Room filtering | GeoServer WFS with CQL spatial and attribute conditions | Display matching room locations and details. |
| Directions | OSRM road-network route | Display a dashed straight line for orientation. |

The circular fallback represents proximity, while the dashed line represents direction rather than road travel. Keeping these representations distinct is important to the interaction design.

## Project outcome

The team packaged the prototype as an Android APK, integrating location-aware search, rental filters, listing details and route visualization in one mobile workflow. By combining room attributes with a reachable-area search, MapStay helps users narrow the search according to their daily travel needs rather than distance on the map alone. When network services are unavailable, the fallback remains explicitly a proximity or orientation aid, not a guarantee of travel accessibility.

The recovered final-submission Ionic/Angular web source was independently rebuilt after removal of the original service credentials and private endpoint. This verifies the web build; GPS behavior, the Android package and live GeoServer integration require the original authorized services for end-to-end verification.

## Application preview

<p align="center">
  <img src="mapstay-application-preview.png" alt="Actual local MapStay application displaying its rental filters, selected search location and circular proximity fallback on an OpenStreetMap basemap." width="860" />
</p>

*Local browser run of the final application: circular proximity fallback with the original GeoServer and ORS services unconfigured. No rental listings or network routes are presented. Basemap © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Mobile app | Ionic, Angular, Capacitor, Android Studio |
| Map & location | Leaflet, OpenStreetMap, Capacitor Geolocation, Nominatim |
| Spatial services | GeoServer, WFS, CQL, GeoJSON |
| Spatial database | PostgreSQL, PostGIS |
| Accessibility & routing | OpenRouteService, OSRM |
| Languages | TypeScript, JavaScript, SQL, HTML, SCSS |


