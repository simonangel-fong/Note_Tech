# System Design - Google Map

[Back](../system_design.md)

- [System Design - Google Map](#system-design---google-map)
  - [Google Map](#google-map)
  - [Step 1 - requirements](#step-1---requirements)
    - [Estimation](#estimation)
  - [Step 2 - API design](#step-2---api-design)
  - [Step 3 - Data model](#step-3---data-model)
  - [Step 4 - high level](#step-4---high-level)
  - [Step 5 - details](#step-5---details)
    - [Reliability \& HA](#reliability--ha)
    - [performance](#performance)
    - [Security](#security)
    - [Specific issue](#specific-issue)
    - [Flowchart](#flowchart)
    - [Diagram](#diagram)
  - [Step 6 - wrap up](#step-6---wrap-up)

---

## Google Map

## Step 1 - requirements

**Functional Requirements:**

1. Users should be able to add/delete/update Places.
2. Given their location (longitude/latitude), users should be able to **find all nearby places** within a given radius.
3. Users should be able to **add feedback/review** about a place. The feedback can have pictures, text, and a rating.

**Non-functional Requirements:**

1. Users should have a real-time search experience with minimum latency.
2. Our service should support a heavy search load. There will be a lot of search requests compared to adding a new place.

---

### Estimation

- **Assume**
  - 500M places
  - 100K qps

---

## Step 2 - API design

Feature: position management

- `POST /api/v1/position`: create
- `GET /api/v1/position?id=<position_id>`: get
- `PUT /api/v1/position?id=<position_id>`: update
- `DELETE /api/v1/position?id=<position_id>`: delete
  - header: api_token optional
  - param:
    - coordinates(lat, lon)
    - name
    - description
    - type

---

Feature: search position

- `GET /api/vi/search?kw=key_word&lat=lat_val&lon=lon_valu&radius-lat=radius_lat`
- header: api_token optional
- param:
  - lat_value: latitude
  - lon_value: longitude
  - radius_lat: radius latitude
  - radius_lon: radius longitude
  - key_word: key word optional

---

## Step 3 - Data model

- user info table

| Field   | datatype | desc    |
| ------- | -------- | ------- |
| user_id | int      | user id |
| email   | varchar  | email   |

- position info table

| Field       | datatype  | desc             |
| ----------- | --------- | ---------------- |
| position_id | int       | position id      |
| name        | varchar   | position name    |
| description | varchar   | Description      |
| latitude    | float     | latitude         |
| longitude   | float     | longitude        |
| created_at  | timestamp | create timestamp |
| updated_at  | timestamp | update timestamp |

---

## Step 4 - high level

```
client -> app server -> database
```

---

## Step 5 - details

### Reliability & HA

- Issue: app server == spof
  - Solution: app server **horizontal scaling + LB**
    - app server horizontal scaling
    - LB distribute traffic mutilple app server; health check
    - route traffic to healthy app server

- Issue: DB == SPOF
  - Solution: **master-standby** database
    - if master fails, standby promote as master

### performance

- Issue: high rps
  - Solution: **horizontal scaling**
    - more app server handle more traffic

- Issue: database handle high query
  - Solution: **master-repliac**
    - Write -> master; read -> replicas

- Issue: query pressue to db
  - Solution: **Caching(redis)**
    - query try cache first before reach DB

### Security

- Issue: anonymous position access
  - Solution: **Authentication**
    - api_token

- Issue: abusive request
  - Solution: **rate limiter**
    - throttle request rate

### Specific issue

- Issue: data structure for geographical position(requery fast enough for adjacent position within an area)
  - Solution: **QuadTree**
    - each node has 4 subnodes, each of which represent 4 subgrid.
    - maximum size of leaf node = 500; if > 500, create new subnodes.
    - O(log(n))
    - when query neighboring grids, query peer leaves/subnode

---

### Flowchart

```
user -> LB -> API server(auth/rate-limiter) -> cache -> database
```

---

### Diagram

![](./img/gmap.drawio.png)

---

## Step 6 - wrap up
