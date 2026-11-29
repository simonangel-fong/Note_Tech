# System Design - Ticket booking system

[Back](../system_design.md)

- [System Design - Ticket booking system](#system-design---ticket-booking-system)
  - [Ticket booking system](#ticket-booking-system)
  - [Step 1 - Requirements](#step-1---requirements)
    - [Estimation](#estimation)
  - [Step 2 - API design](#step-2---api-design)
  - [Step 3 - Data model](#step-3---data-model)
  - [Step 4 - high level](#step-4---high-level)
  - [Step 5 - details](#step-5---details)
    - [Reliability \& HA](#reliability--ha)
    - [performance](#performance)
    - [security](#security)
    - [Specific issues](#specific-issues)
    - [Flowchart](#flowchart)
    - [Diagram](#diagram)

---

## Ticket booking system

## Step 1 - Requirements

**Functional requirements**

- User search movie by key words
  - display recently movies now showing
- User select movie
  - display movies details with cities
- User select city
  - display cinemas within the selected city
- User select cinema
  - display show schedule
- User select show
  - display hall
- User select hall
  - display seats
- Uswer select seats
  - if available, confirm booknig, payment, completed, send confirm email
  - if pending, waiting
    - keep waiting
    - cancel
  - if no available & full booking, info(unavailable)

**Nonfunctional requirements**

- reliable & HA
- performance
- security

---

### Estimation

- **Assumptions**
  - views requests per month: 3B
  - sells tickets per month: 10M
  - cities: 500
  - cinmas per city: 10
  - seats per cinema: 2000
  - shows per day: 2
  - data size per booking: 50 bytes
- **Performance**:
  - read: 3B / (24 \*3600) / 30 = 1.2K rps
  - read peak: 2.4K rps
  - write: 10M / (24\*3600) / 30 = 4 rps
  - write peak: 8 rps
- **Storage**:
  - booking per day: 50bytes \* 2 \* 2000 \* 10 \* 500 = 1GB
  - booking in 5 years: 1GB \* 365 \* 5 = 1.9TB
- **Bandwith**:

---

## Step 2 - API design

- Feature: search
  - `GET /api/v1/search?movie=<key_word>`
  - header: api_token required
  - param:
    - key_word reuiqred
    - date
    - time
    - city
    - cinema
  - return:
    - movie list

---

- Feature: create a booking
  - endpoint: `POST /api/v1/booking`
  - header: api_token required
  - param:
    - list of seats
      - show_id
      - seat_id
      - user_id
  - return:
    - 203, redirect to payment

---

## Step 3 - Data model

- city tb
- cinema tb
- hall tb
- user tb
- movie tb

| field    | datatype | desc         |
| -------- | -------- | ------------ |
| movie_id | int      | movie id, pk |
| name     | varchar  | movie name   |

- seat tb

| field     | datatype | desc          |
| --------- | -------- | ------------- |
| seat_id   | int      | seat id, pk   |
| city_id   | int      | city id, fk   |
| cinema_id | int      | cinema id, fk |
| hall_id   | int      | hall id, fk   |

- show tb

| field      | datatype  | desc         |
| ---------- | --------- | ------------ |
| show_id    | int       | show id, pk  |
| movie_id   | int       | movie id, fk |
| start_time | timestamp | start time   |
| end_time   | timestamp | end time     |

- seat-show tb
  - one show has multi-seats

| field        | datatype | desc            |
| ------------ | -------- | --------------- |
| seat_show_id | int      | seat show id,pk |
| seat_id      | int      | seat id, fk     |
| show_id      | int      | show id, fk     |
| booking_id   | int      | booking id, fk  |

- booking tb

| field      | datatype | desc           |
| ---------- | -------- | -------------- |
| booking_id | int      | booking id, pk |
| show_id    | int      | show id, fk    |
| user_id    | int      | use id, fk     |

- booking-seatshow junction tb
  - one booking contains multi-seatshow

| field            | datatype | desc                 |
| ---------------- | -------- | -------------------- |
| book_seatshow_id | int      | booking seat show id |
| booking_id       | int      | booking id           |
| seatshow_id      | int      | seatshow_id          |

---

## Step 4 - high level

```
client -> app server -> database
```

---

## Step 5 - details

### Reliability & HA

- Issue: app server == SPOF
  - Solution: **LB**
    - Load balancer healcheck
    - route traffic to healthy app server

- Issue: database == SPOF
  - Solution: **master-standby**
    - if master fails, standby promote to master

---

### performance

- Issue: high volume request
  - Solution: **horizontal scaling**
    - multiple server respond request

- Issue: read request on DB
  - Solution: **master-replicas; partitioning**
    - write request -> master; read request -> relicas;
    - partitioning by booking id; multiple db server; improve query speed

- Issue: query pressure direct on DB
  - Solution: **Cache(redis)**
    - hit cache before db

---

### security

- Issue: anonymous request
  - Solution: **authentiation**
    - header api_token

- Issue: abusive request
  - Solution: **rate limiter**
    - limit request per second

### Specific issues

- Issue: booking state management
  - Solution: **pending;wait;complete;timeout;cancel**
    - click booking btn, booking created
      - if user select seat == available
        - bookign == **pending**; seat state become reserved for 15 minutes
        - if user checkout in 15 min, booking == **completed**
        - if user cannot finish in 15 min, booking == **timeout**; seat release
      - if user selected seat == pending;
        - booknig == **waiting** state; **long polling** to update the seat state
          - if seated is booked, booking is **closed**, then notified to reselect seat
          - if user cancel, then booking become **cancel**

- Issue: reserve state
  - Solution: **pending queue**
    - seatshow is lock for 15 min
    - consumer: background process checking timeout booking
      - update seat state -> avaiable
      - update booking state -> timeout
      - remove booking from queue
    - consumer: payment service
      - update booking state -> completed
      - update seat -> booking id
      - remove booking from queue

- Issue: seat pending
  - Solution: **waiting queue(FIFO)**
    - if seat is in reserve state, booking put into queue
    - first come, first out
      - if seat is released and available, the first user get notified and enter reserve queue

---

### Flowchart

```
client search -> LB -> app server -> DB
```

```
client booking -> LB -> app server -> booking server
    -> if available -> pending MQ -> payment service -> complete
    -> if unavailable -> waiting MQ
                        -> long polling, keep waiting
                        -> user cancel
                        -> become available -> pending MQ
```

---

### Diagram

![](./ticket.drawio.png)
