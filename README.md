<div align="center">

<img src="assets/banner.png" alt="ImmoPilot" width="100%">

**One shared space per residence, replacing phone calls, WhatsApp groups and Excel sheets.**

[Français](README.fr.md) · [Features](docs/features.md) · [Architecture](docs/architecture.md) · [Security & privacy](docs/security-and-privacy.md)

![Status](https://img.shields.io/badge/dashboard-complete-2ea44f) ![Status](https://img.shields.io/badge/resident%20app-in%20development-f59e0b) ![Languages](https://img.shields.io/badge/languages-AR%20%7C%20FR%20%7C%20EN-blue) ![Hosting](https://img.shields.io/badge/hosting-self--hosted-6e40c9)

</div>

> **This repository is a showcase.** It documents the product with screenshots, diagrams and write-ups. The source code is private. All data shown is a seeded demo dataset ("Adel Immo"), not real client data.

## What it is

ImmoPilot connects a property developer (promoteur), its residence managers and the residents of every residence it delivers. After the keys are handed over, a residence keeps calling: a leak on the third floor, an owner asking about a charge, an assembly to convene, a WhatsApp group with four hundred messages. ImmoPilot puts requests, charges, announcements, votes and documents in one place.

It is built for the Algerian market: **Arabic (RTL), French and English**, each user in their own language.

Pitch: *less chaos, not more features.* It is not a financial system, a security system or an ERP.

## Three parts

| Part | For | Built with |
| --- | --- | --- |
| **Staff dashboard** | Company owner and residence managers | Next.js, React, Tailwind CSS |
| **Resident app** | Owners and occupants (native and/or web build, under the developer's own brand) | Expo, React Native |
| **API** | Both of the above | NestJS, PostgreSQL |

One instance per developer, running on the developer's own server or VPS. The vendor never hosts the data.

## Why it is different

- **Portfolio view.** Collection rate, overdue aging, residence health and a ranked *needs attention* list across every residence, without phoning managers for numbers.
- **The developer's brand, not ours.** The resident app carries the developer's name and logo. Each residence has its own name, cover image and photo gallery.
- **Your server, your data.** Runs on the client's infrastructure. Data leaves only through push, SMS and email.
- **Provable trail.** Every change is audited. Announcements have a seen counter. Payments keep a proof-and-review trail.
- **Portable data.** Per-module CSV export and import with human-readable keys.

## Engineering at a glance

<p align="center">
  <img src="assets/stack.jpg" alt="ImmoPilot tech stack" width="100%">
</p>

- **Modular monolith** on NestJS 12 and PostgreSQL: a folder per domain, shared plumbing for authorisation, scoping, pagination and errors.
- **Event-driven.** Domain events go through a BullMQ-backed event bus. Notifications, audit entries and side effects react to events instead of being called inline.
- **Real-time.** Server-sent events (SSE) stream notifications to the dashboard through a same-origin proxy.
- **Two-layer access control.** CASL in the API plus Postgres row-level security, generated from one scoping config and checked by tests.
- **Async by rule.** CSV import and export, bulk updates and retention sweeps run as queued jobs, never inside a request.
- **Typed contract end to end.** OpenAPI emitted from the API, shared types generated from it, a stable machine-readable error `code` on every failure.
- **Test-driven.** Unit, integration (real Postgres via Testcontainers), end-to-end API, component and Playwright tests.
- **Safe deploys.** Snapshot, migrate, verify, automatic restore on failure.
- **Internationalised from day one.** Arabic RTL, French and English, in the dashboard and the app.

More in [Architecture](docs/architecture.md).



## Tour: staff dashboard

### Portfolio and residence overview

Live KPIs, a health score per residence, overdue aging, collection and maintenance trends.

<p align="center">
  <img src="assets/dashboard/01-portfolio.png" alt="Portfolio overview" width="100%">
</p>
<p align="center">
  <img src="assets/dashboard/02-collection.png" alt="Collection and overdue aging" width="49%">
  <img src="assets/dashboard/03-trends.png" alt="Trends and operations" width="49%">
</p>

### Charges and proof of payment

No money is handled. Residents upload proof, managers approve or reject with a reason.

<p align="center">
  <img src="assets/dashboard/04-charges.png" alt="Charges awaiting review" width="49%">
  <img src="assets/dashboard/05-charge-detail.png" alt="Charge detail" width="49%">
</p>

### Maintenance, from request to closure

Status, assignee, handler note, photos and a conversation. Requests untouched for seven days are flagged overdue.

<p align="center">
  <img src="assets/dashboard/06-maintenance.png" alt="Maintenance list" width="49%">
  <img src="assets/dashboard/07-ticket.png" alt="Maintenance ticket" width="49%">
</p>

### Announcements and messages

<p align="center">
  <img src="assets/dashboard/08-announcement.png" alt="Announcement" width="49%">
  <img src="assets/dashboard/09-conversation.png" alt="Message thread" width="49%">
</p>

### Planning and assemblies

Convocation, per-resolution votes, tally, one owner one vote. Votes cast at a paper meeting can be recorded by an admin and are flagged as such.

<p align="center">
  <img src="assets/dashboard/10-planning.png" alt="Planning calendar" width="49%">
  <img src="assets/dashboard/11-assembly.png" alt="Assembly with open vote" width="49%">
</p>

### Team, audit and compliance

Per-manager activity pages and a read-only audit log of every change.

<p align="center">
  <img src="assets/dashboard/12-manager.png" alt="Manager activity" width="49%">
  <img src="assets/dashboard/13-audit-log.png" alt="Audit log" width="49%">
</p>

### Properties, people and data portability

Every module exports and imports CSV with a column picker. A seven-step wizard creates a residence.

<p align="center">
  <img src="assets/dashboard/14-apartments.png" alt="Apartments" width="49%">
  <img src="assets/dashboard/15-accounts.png" alt="Accounts" width="49%">
</p>

### Dark mode, French, Arabic (RTL)

<p align="center">
  <img src="assets/dashboard/16-dark.png" alt="Dark mode" width="32%">
  <img src="assets/dashboard/17-french.png" alt="French" width="32%">
  <img src="assets/dashboard/18-arabic-rtl.png" alt="Arabic RTL" width="32%">
</p>

## Tour: resident app

Native app for owners and occupants (Expo, React Native). The same account sees only their own apartment.

<p align="center">
  <img src="assets/mobile/home.png" alt="Home" width="24%">
  <img src="assets/mobile/services.png" alt="Services" width="24%">
  <img src="assets/mobile/charges.png" alt="Charges" width="24%">
  <img src="assets/mobile/charge-detail.png" alt="Payment proof" width="24%">
</p>
<p align="center">
  <img src="assets/mobile/maintenance.png" alt="Maintenance requests" width="24%">
  <img src="assets/mobile/messages.png" alt="Messages" width="24%">
  <img src="assets/mobile/assembly-detail.png" alt="Assembly vote" width="24%">
  <img src="assets/mobile/profile.png" alt="Profile" width="24%">
</p>

<p align="center"><sub>Home · Services · Charges · Payment proof<br>Maintenance · Messages · Assembly vote · Profile</sub></p>

## Roles

| Role | Scope |
| --- | --- |
| Company owner | Whole portfolio, staff, audit log, settings |
| Residence administrator | Assigned residences only |
| Owner / primary occupant | Own apartment, including charges and votes |
| Secondary occupant | Own apartment, without money or legal notices |

Permissions are enforced twice: in the API and by database row-level security. See [Architecture](docs/architecture.md).

## Contact

Interested in a demo, or in working together?

**Adel Hammouche** · [LinkedIn](https://www.linkedin.com/in/adel-hammouche-aa4b5a1b4/)

---

<sub>© ImmoPilot. All rights reserved. Screenshots and text may not be reused without permission.</sub>
