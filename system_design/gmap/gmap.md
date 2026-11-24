# System Design - Google Map

[Back](../system_design.md)

- [System Design - Google Map](#system-design---google-map)
  - [Google Map](#google-map)
  - [Step 1 - requirements](#step-1---requirements)
    - [Estimation](#estimation)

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

- 