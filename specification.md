
# OpenGeoMesh Protocol — Specification (Draft)

**Version:** 0.1
**Status:** Informational Draft

## 1. Introduction

OpenGeoMesh is a lightweight, standards-based protocol for federated sharing and collaboration on private situation maps. It was designed to allow secure exchange and joint work on geospatial maps between organisations and tools during incidents or cross-agency operations. ([opengeomesh.org][1])

## 2. Scope

This specification defines how to share geospatial map data between federated systems, relying on existing standards for share negotiation and data access. It does **not** define a proprietary data model; instead it builds on:

* **OpenCloudMesh** for share negotiation/discovery
* **OGC API** for geospatial data access
* **Situation Data Exchange Format (SDXF)** for representing situation maps in GeoJSON ([opengeomesh.org][2])

## 3. Architecture & Workflow

OpenGeoMesh consists of:

1. **Share negotiation** using OpenCloudMesh shares
2. **Data access** via OGC API endpoints (typically Features)
3. **Situation map representation** based on SDXF GeoJSON conventions

Typical flow:

* A sender shares a specific map collection
* The receiver accepts via OpenCloudMesh protocol
* The receiver fetches shared map data via OGC API endpoints
* Shared situation maps conform to SDXF GeoJSON representation ([opengeomesh.org][2])

## 4. Standards Dependencies

### 4.1 OpenCloudMesh

OpenCloudMesh is used to exchange share invitations and rights between servers. This enables federated share negotiation without pre-sharing credentials or endpoints. ([opengeomesh.org][2])

### 4.2 OGC API – Features

Once a share is established, map data is accessed using OGC API – Features endpoints such as:

* `/collections` – list map layers
* `/collections/{id}` – metadata
* `/collections/{id}/items` – GeoJSON features ([opengeomesh.org][2])

### 4.3 Situation Data Exchange Format (SDXF)

The **Situation Data Exchange Format (SDXF)** is a modular convention for exchanging situation information between systems in the context of emergency management and situational awareness. It includes a specification for **situation maps based on GeoJSON** (`situationmap.schema.json`). ([GitHub][3])

SDXF defines:

* A set of JSON Schema files for various modules (metadata, incident, units, etc.)
* A **GeoJSON-based situation map schema** under the name `situationmap.schema.json`, used to represent georeferenced situation maps in a standardised way. ([GitHub][4])

This format ensures consistency of geospatial features and associated properties when embedding SDXF-compliant map data within OGC API responses.

## 5. Protocol Concepts

### 5.1 Share Message

Shares contain:

* Owner identity
* Protocol identifier (e.g., `"opengeomesh"`)
* Resource URI
* Shared secret/token
* Resource type (e.g., `"ogcapi"`) ([opengeomesh.org][2])

### 5.2 Discovery & Access

Discovery metadata indicates available OGC API endpoints and requirements for access (authentication/authorization). The receiver then uses standard HTTP or OGC API clients to retrieve shared data after negotiation.

### 5.3 Authentication

Shared resources are accessed via bearer tokens or other secure credentials. OGC API security best practices apply.

## 6. Situation Map Representation

Maps exchanged under OpenGeoMesh follow SDXF’s GeoJSON conventions:

* Use of standard GeoJSON types (Point, LineString, FeatureCollection)
* Schema constraints defined by `situationmap.schema.json`
* UUIDs used for unique feature identification within the situation map ([GitHub][3])

This allows clients retrieving OGC API data to parse situation maps reliably and integrate them into their internal UI/workflows.

## 7. Security

* Federation uses secure share negotiation
* Data access adheres to HTTPS/TLS and API token practices
* Optional additional controls (OAuth2, mTLS) as implemented

## 8. Compliance Criteria

An implementation is considered **OpenGeoMesh-compliant** if it:

1. Supports OpenCloudMesh share negotiation
2. Serves or consumes geospatial data via OGC API
3. Produces/consumes SDXF GeoJSON-based map representations

## 9. Terminology

| Term     | Meaning                                               |
| -------- | ----------------------------------------------------- |
| Share    | Federated share of a map resource                     |
| Sender   | Originating server                                    |
| Receiver | Consumer of the shared data                           |
| OGC API  | Standard for geospatial data access                   |
| SDXF     | Situation Data Exchange Format for map representation |

## 10. References

* OpenGeoMesh official site — federated map sharing protocol description ([opengeomesh.org][1])
* OpenGeoMesh concept draft — share and API integration ([opengeomesh.org][2])
* SDXF GitHub — modular JSON Schema including situation map GeoJSON schema ([GitHub][3])

---

If you’d like, I can also add **example JSON payloads** or **sequence diagrams** illustrating the share negotiation and map retrieval flows.

[1]: https://opengeomesh.org/en/ "OpenGeoMesh"
[2]: https://opengeomesh.org/posts/concept "Konzept (Entwurf)"
[3]: https://github.com/einsatzverwaltung/SituationDataXchangeFormat "Situation Data Xchange Format (SDXF)"
[4]: https://github.com/einsatzverwaltung/SituationDataXchangeFormat/blob/main/SituationMapJson.md "SituationDataXchangeFormat/SituationMapJson.md at main"

