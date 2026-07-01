# 🏟️ CourtSide — Sports Venue Booking Platform

> A microservices-based sports venue booking platform for Rajkot/Gujarat, built around real-time slot locking and group cost-splitting — solving the two biggest pain points in local sports booking: double-bookings and the hassle of collecting money from teammates.

**Status:** 🚧 In Progress

---

## 🎯 Why This Exists

Existing platforms (Playo, Hudle, KheloMore) handle venue discovery and booking well, but none solve the *social* problem of casual sports groups: someone has to book the slot, pay upfront, and then chase 5–9 friends for their share. CourtSide is built around **player pooling** — friends join a booking, the cost splits automatically, and payment collection is handled in-app.

## ✨ Core Features

- **Real-time venue discovery** — search and filter turf/court availability by location, sport, and time slot
- **Player pooling** — create or join a group booking; costs split automatically among confirmed players
- **Split payments via Razorpay** — each player pays their share independently; booking confirms only once payment thresholds are met
- **Zero double-booking guarantee** — distributed slot locking ensures two groups can never book the same slot, even under high concurrent demand
- **Booking lifecycle management** — pending → partially paid → confirmed → completed/cancelled, with automatic slot release on payment timeout

## 🏗️ Architecture

Built as a set of independently deployable microservices rather than a monolith, to isolate the highest-risk component (slot locking) from the rest of the system:

```
                        ┌─────────────────┐
                        │   API Gateway     │
                        └────────┬─────────┘
           ┌───────────┬─────────┼─────────┬───────────┐
           ▼           ▼         ▼         ▼           ▼
     ┌─────────┐ ┌───────────┐ ┌───────┐ ┌────────┐ ┌──────────┐
     │  User    │ │  Venue    │ │Booking│ │Payment │ │Notification│
     │  Service │ │  Service  │ │Service│ │Service │ │  Service   │
     └─────────┘ └───────────┘ └───┬───┘ └───┬────┘ └──────────┘
                                    │         │
                              ┌─────▼───┐ ┌───▼────┐
                              │  Redis   │ │Razorpay│
                              │(Slot     │ │  API   │
                              │ Locking) │ └────────┘
                              └─────┬───┘
                                    │
                              ┌─────▼─────┐
                              │ PostgreSQL │
                              └───────────┘
```

| Service | Responsibility |
|---|---|
| **User Service** | Auth, profiles, player groups |
| **Venue Service** | Venue/court listings, availability calendar |
| **Booking Service** | Slot reservation, locking, booking state machine |
| **Payment Service** | Split-payment orchestration via Razorpay, partial-payment tracking |
| **Notification Service** | Booking confirmations, payment reminders, slot-release alerts |

## 🔒 The Hard Engineering Problem: Distributed Slot Locking

The core challenge: **two groups hitting "book" on the same slot at the same millisecond must never both succeed.**

Approach:
- A **Redis-based distributed lock** (`SET NX PX`) is acquired on `venue_id:date:slot_id` before any booking write is attempted
- The lock is held only long enough to validate availability and create a `PENDING` booking row in PostgreSQL — the source of truth
- If payment isn't completed within a configurable TTL, a background reaper releases the lock and reverts the slot to `AVAILABLE`
- Designed to survive lock-holder crashes without deadlocking the slot indefinitely (TTL-bound locks, no manual unlock dependency)

## 💸 Split Payments

- A booking can be created against a **group**, not just a single payer
- Each member gets an independent Razorpay payment link for their share
- Booking transitions from `PENDING` → `CONFIRMED` only when the payment threshold (configurable: e.g. 100% or first N players) is met
- Handles partial-payment failure gracefully — if the group doesn't fully pay within the hold window, the slot releases and paid members are refunded

## 🛠️ Tech Stack

- **Frontend:** React Native
- **Backend:** Java, Spring Boot (microservices)
- **Database:** PostgreSQL
- **Caching / Distributed Locking:** Redis
- **Payments:** Razorpay (split payment flow)
- **Infra (planned):** Docker, API Gateway

## 📍 Market Context

Built after competitor research on Playo, Hudle, KheloMore, and Bookforsport, with a focus on the Rajkot/Gujarat market — validated via a market survey targeting local casual sports groups before implementation began.


---

*This project is under active development. Contributions, feedback, and issue reports are welcome once the initial services are pushed.*
