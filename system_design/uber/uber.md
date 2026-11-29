# System Design - Uber

[Back](../system_design.md)

- [System Design - Uber](#system-design---uber)
  - [Uber](#uber)
  - [Step 1 - Requirements](#step-1---requirements)
    - [Estimation](#estimation)
  - [Step 2 - API design](#step-2---api-design)
  - [Step 3 - Data model](#step-3---data-model)
  - [Step 4 - high level](#step-4---high-level)
  - [Step 5 - Details](#step-5---details)
    - [Reliability \& HA](#reliability--ha)
    - [Performance](#performance)
    - [Security](#security)
    - [Specific issue](#specific-issue)
    - [Flowchat](#flowchat)
    - [Diagram](#diagram)
  - [Step 6 - wrap up](#step-6---wrap-up)

---

## Uber

## Step 1 - Requirements

**Functional requirements**

- Customers see all the nearby available drivers.
- Drivers need to regularly notify the service about their current location and their availability to pick passengers.
- Customers request a ride; nearby drivers are notified that a customer is ready to be picked up
- Once a driver and a customer accept a ride, they can constantly see each other’s current location until the trip finishes.
- Upon reaching the destination, the driver marks the journey complete to become available for the next ride.
- Once a customer puts in a request for a ride, the system should be able to contact drivers in real-time.

---

### Estimation

- **Assume**:
  - Total customers: 300M
  - Total drivers: 1M
  - Daily active customers: 1M
  - Daily active drivers: 500k
  - Daily riders: 1M
  - active drivers notify their current location in every: 3s
    seconds.
- Performance:
  - driver update location: 0.5M / (24\*3600) / every 3s ~= 3 rps
  - peak: 2 \* 3 rps = 6

---

## Step 2 - API design

Feature: driver update location

- `PUT /api/v1/dirver/location`
- header: api_token required
- param:
  - loc_lat
  - loc_lon

---

Feature: driver accept ride

- `POST /api/vi/driver/ride`
- header: api_token required
- param:
  - ride_id

---

Feature: driver contact ride customer

- `Web socket /api/vi/ride/<ride_id>`
- header: api_token
- param:
  - ride_id

---

Feature: customer request ride

- `POST /api/v1/customer/ride`
- header: api_token required
- param:
  - pos_lat
  - pos_lon
  - dest_lat
  - dest_lon
  - dest_id: optional

---

Feature: customer contact ride customer

- `Web socket /api/vi/ride/<ride_id>`
- header: api_token
- param:
  - ride_id

---

## Step 3 - Data model

- client tb

| field      | datatype | desc      |
| ---------- | -------- | --------- |
| client_ide | int      | client id |
| tel        | varchar  | phone #   |

- driver tb

| field     | datatype | desc      |
| --------- | -------- | --------- |
| driver_id | int      | driver id |
| tel       | varchar  | phone #   |

- driver position

| field      | dt        | desc        |
| ---------- | --------- | ----------- |
| driver_id  | int       | driver id   |
| pos_lat    | float     | latitude    |
| pos_lon    | float     | longtitude  |
| updated_at | timestamp | update time |

- ride tb

| field       | datatype  | desc                 |
| ----------- | --------- | -------------------- |
| ride_id     | int       | ride id              |
| client_id   | int       | client id            |
| created_at  | timestamp | create time          |
| driver_id   | int       | driver id (if taken) |
| is_complete | boolean   | whehter completed    |
| fee         | float     | fee                  |

- transaction tb

| field          | dt    | desc           |
| -------------- | ----- | -------------- |
| transaction_id | int   | transaction id |
| ride_id        | int   | ride id        |
| amount         | float | fee            |

## Step 4 - high level

```
client / driver -> app server -> database
```

## Step 5 - Details

### Reliability & HA

- Issue: app server == SPOF
  - Solution: **multiple app server + LB**
    - LB healcheck app server
    - LB route traffic to health server

- Issue: database == SPOF
  - Solution: **primary-standby**
    - if primary fails, a standby promote to primary

### Performance

- Issue: high qps for app
  - Solution: **horizontal scaling**

- Issue: request direct to db
  - Solution: **caching(redis)**
    - try to hit cache before querying db

### Security

- Issue: anonymous request
  - Solution: **authentication**
    - header with api_token
- Issue: abusive request
  - Solution: **rate limiter**

### Specific issue

- Issue: data structure for 2D data
  - Solution: **QuadTree**
    - using a tree DS: O(log(n))
    - efficient for adjacent geo-data: leaf node with data, adjacent data in peer/neighbour node
- Issue: partition database
  - Solution: **Index server**
    - a server store database index
    - client request get node metadata from index server, then direct request the db node
- Issue: driver frequently update position
  - Solution: **cache+MQ**
    - write to cache, then publish to MQ, MQ write database
    - cache has latest data; MQ async the write; load leveling
- Issue: client notification
  - Solution: **aggregator server + MQ subscribe**
    - when client login, aggregator server collect nearby driver, subscribe client as consumer;
    - nearby driver live stream update position
    - client using web socket

---

### Flowchat

```
client login -> LB -> api server -> aggregate server -> MQ subscriber -> nearby driver
```

```
driver -> LB -> api server -> driver sever -> cache position -> database
```

---

### Diagram

![uber](./img/uber.drawio.png)

---

## Step 6 - wrap up
