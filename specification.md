
# OpenGeoMesh Protocol — Specification (Draft)


**Version:** 0.1 ([Latest](https://opengeomesh.org/spec))

**Status:** Informational Draft

<!--toc:start-->
  - [1. Introduction](#1-introduction)
  - [2. Scope](#2-scope)
  - [3. Standards Dependencies](#3-standards-dependencies)
    - [3.1 OpenCloudMesh](#3-1-opencloudmesh)
    - [3.2 OGC API – Features](#3-2-ogc-api-features)
    - [3.3 Situation Data Exchange Format (SDXF)](#33-situation-data-exchange-format-sdxf)
  - [4. Protocol Concepts](#4-protocol-concepts)
    - [4.1 Share Negotiation](#4-1-share-negotiation)
    - [4.2 Providing access to a shared resource](#4-2-providing-access-to-a-shared-resource)
    - [4.3 Accessing a received share](#4-3-accessing-a-received-share)
    - [4.4 Accepting, Declining or Deleting a Share](#4-4-accepting-declining-or-deleting-a-share)
  - [5. Security Considerations](#5-security-considerations)
    - [5.1 Transfer Encryption](#5-1-transfer-encryption)
    - [5.2 Request Authentication](#5-2-request-authentication)
    - [5.3. Network separation](#5-3-network-separation)
  - [6. Change Management](#6-change-management)
  - [7. References](#7-references)
<!--toc:end-->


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
  share containing metadata and access credentials ([4.1](#4-1-share-negotiation))
* The receiver accepts via OpenCloudMesh protocol. ([4.4](#4-4-accepting-declining-or-deleting-a-share))
* The receiver fetches shared map data via OGC API endpoints on the Receiving Server. ([4.2](#4-2-providing-access-to-a-shared-resource))
* The Receiving Server proxies OGC API requests to the Sending Server using the Share Credentials ([4.3](#4-3-accessing-a-received-share))
* Shared situation maps are rendered using the SituationDataXchangeFormat ([3.3](#33-situation-data-exchange-format-sdxf))

```mermaid
---
title: OpenGeoMesh Typical Share Flow
---
sequenceDiagram
    actor Sender
    participant OGC_API_Server@{ "type" : "database" }

    Sender ->> SendingServer: Share a map collection

    rect rgb(200, 200, 200)
        note right of SendingServer: OpenCloudmesh
        SendingServer ->> ReceivingServer: Discovery
        ReceivingServer -->> SendingServer: Endpoints and Capabilities
        SendingServer ->> ReceivingServer: NewShare

        participant MapClient
        actor Recipient 
        ReceivingServer -) Recipient: Notify Recipient of Share

        Recipient -->> ReceivingServer: Accept Share
        ReceivingServer -->> SendingServer: Acceptance Notification
    end

    Recipient ->> MapClient: Access Share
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
        MapClient -->> Recipient: Map Display
```

## 3. Standards Dependencies

### 3.1 OpenCloudMesh

[OpenCloudMesh][5] is used to exchange share invitations and rights between servers.  This enables 
federated share negotiation without pre-sharing credentials or endpoints.

The minimum required supported version of OpenCloudMesh is [1.3.0][6].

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

> [!INFO] See the [OGC API Workshop](https://ogcapi-workshop.ogc.org/api-deep-dive/features/) for an approachable
> summary. Existing implementations can be found at <https://features.developer.ogc.org/#implementations>.


### 3.3 Situation Data Exchange Format (SDXF)

The [Situation Data Exchange Format (SDXF)][3] is a JSON based format for exchanging information 
on incidents, units and patients between emergency management systems. It 
includes a specification for situation maps based on GeoJSON (`situationmap.schema.json`).

[SituationMapJson v0.3][4] defines custom GeoJSON properties for styling geometries to represent
situation maps:

* Representation of tactical signs according to DV102 as GeoJSON Point Features.
* Representation of affected areas according to DV102 as GeoJSON Polygon Features.
* Representation of fronts and evacuation ways as GeoJSON LineString Features.
* Fallback to [Simplestyle Spec v1.1](https://github.com/mapbox/simplestyle-spec/tree/master/1.1.0)
  to style arbitrary GeoJSON Features.

This format ensures consistency of geospatial features and associated properties when embedding 
SDXF-compliant map data within OGC API responses.

## 4. Protocol Concepts

### 4.1 Share Negotiation

In order to send a share the sender needs to provide the OCM Address of the recipient, e.g. 
`user@receiving-server.example.org` to their server.
The Sending Server discovers capabilities, supported protocols, resource types and endpoints
via the FQDN part of the OCM Address at `https://<FQDN>/.well-known/ocm`. See the [section on
Discovery](https://www.ietf.org/archive/id/draft-ietf-ocm-open-cloud-mesh-03.html#name-ocm-api-discovery) 
in the OCM Specification for binding details. 

While most implementations of OpenCloudMesh use WebDAV (`Protocol`) for file (`ResourceType`) 
sharing, OpenCloudMesh is capable of exchanging shares for arbitrary protocols. OpenGeoMesh 
specifies an additional protocol and resource type to enable the exchange of shares of OGC API 
collections.

*  ResourceType `ogcapi`

    OpenGeoMesh defines the new `ResourceType` `"ogcapi"` which represents an individual OGC API
    collection which can be shared. This includes the collection details as well as all subresources
    of this collection like the content and the /items subpath.

* Protocol `opengeomesh`

    OpenGeoMesh defines the new `Protocol` `"opengeomesh"` for accessing a shared `"ogcapi"` resource. 
    Shares with protocol `"opengeomesh"` will provide an URI for accessing the share and a shared secret
    which needs to be included in requests as "Authorization: Bearer" Header.
    The URI can be either absolute or relative to basepath advertised for `opengeomesh` in Discovery.
    Optionally an URI to an OpenAPI description for the shared collection can be provided, also
    requiring authorization via the shared secret.

Support for the `opengeomesh` protocol and `ogcapi` resources MUST be advertised via the Discovery 
Endpoint at https://fqdn/.well-known/ocm

#### Discovery Payload Example
```json
{
  "enabled": true,
  "apiVersion": "1.3.0",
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
    "http-request-signatures" // OpenGeoMesh Servers SHOULD require request signatures to authenticate remote OGM Servers.
  ],
  "publicKey": {
    "keyId": "https://receiving-server.example.org/.well-known/ocm#signature",
    "publicKeyPem": "-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEAYAl7r+4Dg9oXCRqsLmVzSYk90WXsd/9VWGCvtrgtToM=\n-----END PUBLIC KEY-----\n"
  }
}
```

OpenGeoMesh Shares can be sent to supporting OCM Servers as follows:

#### New Share Example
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

### 4.2 Providing access to a shared resource

The SendingServer needs to provide access to the shared resource to the ReceivingServer. This can
be delegated to separate services by providing an absolute URI in the share, or by providing an
absolute URI to that service in Discovery via `protocol["opengeomesh"].uri`.

Requests MUST be authorized using the sharedSecret as `Authentication: Bearer` Header.

Responses to the ReceivingServer SHOULD contain appropriate Cache Headers to minimized transfer
volume and reduce load. 

For `"ogcapi"` shares the contained links MUST point the endpoint via which the resource is
accessed.

### 4.3 Accessing a received share

The ReceivingServer SHOULD provide the recipient with some interface to access the received
`opengeomesh` share.

To support these interfaces the ReceivingServer sends corresponding requests to the SendingServer
using the URI from the received share in `protocol["opengeomesh"].uri`. If this URI is relative it
needs to be based relative to the endpoint published by the SendingServer via `Discovery` at
`resourceTypes['name' == "ogcapi"].protocols["opengeomesh"]`.

Requests to this endpoint MUST be authenticated using the secret provided in the share 
`protocol["opengeomesh"].sharedSecret` as `Authentication: Bearer` Header.
<!-- TODO TOKEN authentication -->
<!-- TODO clarify if resource requests should also be signed, my take: no -->

To minimize transfer volume and load Cache Headers SHOULD be respected if sent by the SendingServer.
<!-- TODO reference Cache HEADERs Spec -->

If the ReceivingServer needs to provide an OGC API for the share to the recipient, the links in the 
OGC API Payloads MUST be re-written to point to the ReceivingServer.

### 4.4 Accepting, Declining or Deleting a Share

Incoming shares can be accepted, declined or deleted using OCM Notifications. 

See OCM [Share Acceptance Notification](https://datatracker.ietf.org/doc/html/draft-ietf-ocm-open-cloud-mesh-04#name-share-acceptance-notificati)
for accepting or declining a share. Use the [`SHARE_UNSHARED`](https://datatracker.ietf.org/doc/html/draft-ietf-ocm-open-cloud-mesh-04#name-share-deletion)
Notification to delete a share.

## 5. Security Considerations

### 5.1 Transfer Encryption

All requests between OGM Servers MUST be encrypted using HTTPS as requests contain the shared
secret for accessing and modifying a share either in the payload when creating a new share or in the
Authentication header when accessing a share.

### 5.2 Request Authentication

OGM Servers receive unsolicited requests to create and modify shares. The origin of these requests
MUST be authenticated via HTTP Signatures as specified in [OCM](https://datatracker.ietf.org/doc/html/draft-ietf-ocm-open-cloud-mesh-04#name-appendix-b-jwks-and-http-si).
Public Keys from remote OGM Servers MUST be resolved using HTTPS to validate their origin.

### 5.3. Network separation

Users on your instance can send shares to recipients on arbitrary origns. This can be abused to 
probe hosts in your local network. Avoid this by placing the OGM Server in a DMZ or by restricting 
recipients to origins on an allowlist.

## 6. Change Management 

While OpenGeoMesh prioritizes stability and interoperability, it is important to us to evolve with
future requirements and to fix existing shortcomings. 

You are free to extend the existing standard in a backwards compatible way. It's recommended to base
additional features on the existing set of backing standards, e.g. by adding OGC API building blocks.
To avoid fragmentation and ensure interoperability, discuss your changes in our channel or create an 
[issue](https://codeberg.org/OpenGeoMesh/OpenGeoMesh/issues) for incorporation in OpenGeoMesh.

Notable topics currently in discussion are:
 
* [Realtime Collaboration](https://codeberg.org/OpenGeoMesh/OpenGeoMesh/issues/32)
* [Referencing and Sharing of additional resources](https://codeberg.org/OpenGeoMesh/OpenGeoMesh/issues/31)
* [Using the OCM Token Flow instead of shared secrets](https://codeberg.org/OpenGeoMesh/OpenGeoMesh/issues/33)

Breaking changes are possible when approved by a significant portion of implementers and will result
in a new major version of this specification document.




## 7. References

* OpenGeoMesh official site — federated map sharing protocol description ([opengeomesh.org][1])
* OpenGeoMesh concept draft — share and API integration ([opengeomesh.org][2])
* SDXF GitHub — modular JSON Schema including situation map GeoJSON schema ([GitHub][3])

[1]: https://opengeomesh.org/en/ "OpenGeoMesh"
[2]: https://opengeomesh.org/posts/concept "Konzept (Entwurf)"
[3]: https://github.com/einsatzverwaltung/SituationDataXchangeFormat "Situation Data Xchange Format (SDXF)"
[4]: https://github.com/einsatzverwaltung/SituationDataXchangeFormat/blob/main/SituationMapJson.md "SituationDataXchangeFormat/SituationMapJson.md"
[5]: https://github.com/cs3org/OCM-API "OpenCloudMesh"
[6]: https://github.com/cs3org/OCM-API/blob/v1.3.0/IETF-RFC.md "OpenCloudMesh Version 1.3.0"

