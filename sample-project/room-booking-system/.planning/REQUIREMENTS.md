# Requirements — Campus Room Booking System

## Functional Requirements

- **F01:** Users can register with email and password.
- **F02:** Users can log in and log out (JWT session).
- **F03:** Logged-in users can view rooms with capacity and availability.
- **F04:** Users can submit a booking request (room, date, start, end, purpose).
- **F05:** Admins can approve or reject pending requests (rejection needs a reason).
- **F06:** The system blocks approval of overlapping bookings for the same room.
- **F07:** Users can view their own bookings and statuses.

## Non-Functional Requirements

- **NF01:** Pages load in under 2 seconds.
- **NF02:** Passwords hashed (bcrypt); JWT secret in env var; sessions expire in 24h.
- **NF03:** Works on Chrome and Firefox latest (desktop + mobile web).
- **NF04:** Backend/frontend separated; all endpoints have tests.
