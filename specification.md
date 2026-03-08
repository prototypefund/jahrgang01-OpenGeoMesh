
# OpenGeoMesh Protocol — Specification (Draft)

**Version:** 0.1

**Status:** Informational Draft

[1. Introduction](#1-introduction)

[2. Scope](#2-scope)

[3. Standards Dependencies](#3-standards-dependencies)

[4. Protocol Concepts](#4-protocol-concepts)

## 1. Introduction

OpenGeoMesh is a lightweight, standards-based protocol for federated sharing and collaboration on 
private geospatial data. It allows secure exchange and joint work on geospatial maps between 
organisations and tools, e.g. during incidents between emergency services.

## 2. Scope

This specification defines how to share geospatial map data between federated systems, relying on 
existing standards for share negotiation and data access. It does **not** define a proprietary data 
model; instead it builds on:

* **OpenCloudMesh** for share negotiation/discovery
* **OGC API** for geospatial data access
* (optional) **Situation Data Exchange Format (SDXF)** for representing situation maps in GeoJSON

Typical flow:

* A sender shares access to a specific map collection from the Sending Server via a OpenCloudMesh
  share containing metadata and access credentials
* The receiver accepts via OpenCloudMesh protocol
* The receiver fetches shared map data via OGC API endpoints on the Receiving Server. The Receiving
  Server proxies OGC API requests to the Sending Server using the Share Credentials.
* Shared situation maps are rendered using the SituationDataXchangeFormat.

```mermaid
sequenceDiagram
    actor Sender
    participant OGC_API_Server@{ "type" : "database" }

    Sender ->> SendingServer: Share a map collection

    rect rgb(200, 200, 200)
        note right of SendingServer: OpenCloudmesh
        SendingServer ->> ReceivingServer: NewShare

        participant MapClient
        actor Receiver
        ReceivingServer -) Receiver: Notify Receiver of Share

        Receiver -->> ReceivingServer: Accept Share
        ReceivingServer -->> SendingServer: Acceptance Notification
    end

    Receiver ->> MapClient: Access Share
    rect rgb(200, 200, 200)
        note right of OGC_API_Server: OGC API
        MapClient ->> ReceivingServer: Get collection
        ReceivingServer ->> SendingServer: Get Collection
        SendingServer ->> OGC_API_Server: Get Collection
        OGC_API_Server -->> SendingServer: Collection
        SendingServer -->> ReceivingServer: Collection
        ReceivingServer -->> MapClient: Collection

    end
        opt SDXF
            MapClient -->> MapClient: Render SDXF
        end
        MapClient -->> Receiver: Map Display
```

## 3. Standards Dependencies

### 3.1 OpenCloudMesh

[OpenCloudMesh][5] is used to exchange share invitations and rights between servers.  This enables 
federated share negotiation without pre-sharing credentials or endpoints. The current speci

The minimum required supported version of OpenCloudMesh is [1.2.0][6].

OpenGeoMesh requires the support of share protocol `opengeomesh` and resourceType `ogcapi`.

### 3.2 OGC API – Features

Once a share is established, map data is accessed using OGC API – Features endpoints such as:

* `/collections` – list map layers
* `/collections/{id}` – layer metadata
* `/collections/{id}/items` – GeoJSON features

The OGC API Standards are structured in separate interfaces and building blocks. OpenGeoMesh requires
at least following interfaces and building blocks. 
The implementation of additional OGC API interfaces and building blocks is possible to enable 
additional features.

* [OGC API - Common](https://ogcapi.ogc.org/common/)
  * [OGC API - Common - Part 1: Core](https://docs.ogc.org/is/19-072/19-072.html)
  * [OGC API - Common - Part 2: Collections](http://docs.ogc.org/DRAFTS/20-024.html)
* [OGC API - Features](https://ogcapi.ogc.org/features/) 
  * [OGC API - Features - Part 1: Core Version 1.0.1](https://docs.opengeospatial.org/is/17-069r4/17-069r4.html)
  * [OGC API - Features - Part 4: Create, Replace, Update and Delete 1.0.0-draft](https://docs.ogc.org/DRAFTS/20-002r1.html) (for writable shares)

OpenGeoMesh only mandates the Encoding [JSON](https://docs.ogc.org/DRAFTS/20-024.html#rc_json) for 
collections and [GeoJSON](https://docs.ogc.org/is/17-069r4/17-069r4.html#_requirements_class_geojson)
for items.

> See the [OGC API Workshop](https://ogcapi-workshop.ogc.org/api-deep-dive/features/) for an approachable
> summary. Existing implementations can be found at [https://features.developer.ogc.org/#implementations].


### 3.3 Situation Data Exchange Format (SDXF)

The **Situation Data Exchange Format (SDXF)** is a modular convention for exchanging situation 
information between systems in the context of emergency management and situational awareness. It 
includes a specification for situation maps based on GeoJSON (`situationmap.schema.json`). ([GitHub][3])

SDXF defines:

* A set of JSON Schema files for various modules (metadata, incident, units, etc.)
* A GeoJSON-based situation map schema under the name `situationmap.schema.json`, used to 
represent georeferenced situation maps in a standardised way. ([GitHub][4])

This format ensures consistency of geospatial features and associated properties when embedding 
SDXF-compliant map data within OGC API responses.

## 4. Protocol Concepts

### 4.1 Share Negotiation

While most implementations of OpenCloudMesh use WebDAV (`Protocol`) for file (`ResourceType`) 
sharing, OpenCloudMesh is capable of exchanging shares for arbitrary protocols. OpenGeoMesh 
specifies an additional protocol and resource type to enable the exchange of shares of OGC API 
collections.

<!-- {% mermaid() %} -->
```mermaid
---
config:
  layout: elk
---
flowchart LR
 subgraph ocm_a["OpenCloudMesh"]
        P["Protocol<br>*opengeomesh*"]
  end
 subgraph a["Sending Server"]
        ocm_a
        R["Resource<br>*ogcapi*"]
  end
 subgraph b["Receiving Server"]
        ocm_b["OpenCloudMesh"]
        pc["Protocol Client"]
  end
    R --> P
    ocm_a -- send share --> ocm_b
    ocm_a -- Discovery --> ocm_b
    ocm_b -- protocol<br>properties --> pc
    P <== data access ==> pc
```
<!-- {% end %} -->

## ResourceType `ogcapi`

OpenGeoMesh defines the new `ResourceType` `"ogcapi"` which represents an individual OGC API
collection which can be shared.

## Protocol `opengeomesh`

OpenGeoMesh defines the new `Protocol` `"opengeomesh"` for accessing a shared `"ogcapi"` resource. 
Shares with protocol `"opengeomesh"` will provide an URI for accessing the share, a shared secret
which needs to be included in requests as "Authorization: Bearer" Header.
The URI can be either absolute or relative to basepath advertised for `opengeomesh` in Discovery.
Optionally an URI to an OpenAPI description for the shared collection can be provided, also
requiring authorization via the shared secret.

Support for the `opengeomesh` protocol and `ogcapi` resources MUST be advertised via the Discovery 
Endpoint at https://fqdn/.well-known/ocm

```json
{
  "enabled": true,
  "apiVersion": "1.2.2",
  "endPoint": "https://receiving-server.example.org",
  "provider": "Freiwillige Feuerwehr Musterstadt",
  "resourceTypes": [
    {
      "name": "ogcapi",
      "shareTypes": [
        "user"
      ],
      "protocols": {
        "opengeomesh": "/ogm"
      }
    }
  ],
  "capabilities": [
    "protocol-object"
  ],
  "criteria": [
    "http-request-signatures"
  ],
  "publicKey": {
    "keyId": "https://receiving-server.example.org/.well-known/ocm#signature",
    "publicKeyPem": "-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEAYAl7r+4Dg9oXCRqsLmVzSYk90WXsd/9VWGCvtrgtToM=\n-----END PUBLIC KEY-----\n"
  }
}
```

OpenGeoMesh Shares can be sent to supporting OCM Servers as follows:

```json
{
    "name": "Collection Title",
    "owner": "owner@sending-server.example.org",
    "protocol": {
        "name": "multi",
        "opengeomesh": {
            // Shared Secret
            "sharedSecret": "62t9uHwRuhu6AQRoNDLqsSEM6iAGniPf6",    
            // Share is accessible at https://sending-server.example.org/ogm/883fbc59-2dd8-4c12-b827-387e2d56c9f8
            "uri": "883fbc59-2dd8-4c12-b827-387e2d56c9f8",          
            // OpenAPI Spec is accessible at https://sending-server.example.org/ogm/883fbc59-2dd8-4c12-b827-387e2d56c9f8/api
            "service-desc": "883fbc59-2dd8-4c12-b827-387e2d56c9f8/api"
        },
    },
    "providerId": "883fbc59-2dd8-4c12-b827-387e2d56c9f8",
    "resourceType": "ogcapi",
    "sender": "sender@sending-server.example.org",
    "shareType": "user",
    "shareWith": "recipient@receiving-server.example.org",
}
```

### 4.2 Discovery & Access

Discovery metadata indicates available OGC API endpoints and requirements for access 
(authentication/authorization). The receiver then uses standard HTTP or OGC API clients to retrieve 
shared data after negotiation.

### 4.3 Authentication

Shared resources are accessed via bearer tokens or other secure credentials. OGC API security best 
practices apply.

## 5. Situation Map Representation

Maps exchanged under OpenGeoMesh follow SDXF’s GeoJSON conventions:

* Use of standard GeoJSON types (Point, LineString, FeatureCollection)
* Schema constraints defined by `situationmap.schema.json`
* UUIDs used for unique feature identification within the situation map ([GitHub][3])

This allows clients retrieving OGC API data to parse situation maps reliably and integrate them into 
their internal UI/workflows.

## 6. Security

* Federation uses secure share negotiation
* Data access adheres to HTTPS/TLS and API token practices
* Optional additional controls (OAuth2, mTLS) as implemented

## 7. Compliance Criteria

An implementation is considered **OpenGeoMesh-compliant** if it:

1. Supports OpenCloudMesh share negotiation
2. Serves or consumes geospatial data via OGC API
3. Produces/consumes SDXF GeoJSON-based map representations

## 8. Terminology

| Term     | Meaning                                               |
| -------- | ----------------------------------------------------- |
| Share    | Federated share of a map resource                     |
| Sender   | Originating server                                    |
| Receiver | Consumer of the shared data                           |
| OGC API  | Standard for geospatial data access                   |
| SDXF     | Situation Data Exchange Format for map representation |

## 9. References

* OpenGeoMesh official site — federated map sharing protocol description ([opengeomesh.org][1])
* OpenGeoMesh concept draft — share and API integration ([opengeomesh.org][2])
* SDXF GitHub — modular JSON Schema including situation map GeoJSON schema ([GitHub][3])

[1]: https://opengeomesh.org/en/ "OpenGeoMesh"
[2]: https://opengeomesh.org/posts/concept "Konzept (Entwurf)"
[3]: https://github.com/einsatzverwaltung/SituationDataXchangeFormat "Situation Data Xchange Format (SDXF)"
[4]: https://github.com/einsatzverwaltung/SituationDataXchangeFormat/blob/main/SituationMapJson.md "SituationDataXchangeFormat/SituationMapJson.md at main"
[5]: https://github.com/cs3org/OCM-API "OpenCloudMesh"
[6]: https://github.com/cs3org/OCM-API/blob/v1.2.0/IETF-RFC.md "OpenCloudMesh Version 1.2.0"

