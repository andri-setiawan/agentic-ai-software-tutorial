# Project — Campus Room Booking System (CRBS)

## Summary
A web-based system for students, lecturers, and faculty admins to book campus
rooms. Replaces informal WhatsApp-based booking with a centralized, reviewable
system that prevents double-bookings.

## Problem
No central room booking record. Double-bookings happen. Approvals are slow.

## Users
- Student, Lecturer, Faculty Admin.

## Scope (MVP)
Registration, login, room listing, booking request, admin approval, booking history.

## Tech Stack
- Frontend: React + Vite + Tailwind CSS
- Backend: FastAPI (Python 3.11)
- Database: SQLite (dev), PostgreSQL (prod)
- ORM: SQLAlchemy
- Auth: JWT (python-jose + passlib)
- Testing: Pytest (backend), Vitest (frontend)
- Deployment: Render + Vercel

## Constraints
- 14-week deadline, 4-person team, intermediate skill, free hosting only.

## Success Criteria
- Booking in under 1 minute. Admin sees all pending. No overlapping approvals. Full demo works.
