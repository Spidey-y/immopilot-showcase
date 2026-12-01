# Features

[← Back to README](../README.md)

## Structure

A company (the developer) owns **residences**. A residence has **buildings** and **apartments**. People hold a **membership** on an apartment as owner, primary occupant or secondary occupant. The apartment record stays when people change, so history survives staff and occupant turnover. Nothing is hard-deleted by default.

## Modules

| Module | What it does |
| --- | --- |
| **Dashboards** | Portfolio and single-residence views: occupancy, collection rate, money collected and outstanding, overdue aging, delivery pipeline, health per residence, trends and a ranked *needs attention* list that links to the page that resolves each item |
| **Apartments and people** | Apartment records, invites by code or QR, add-user wizard, household view, occupant changes with archival |
| **Charges** | Charges per apartment or per building, proof-of-payment upload, approve or reject with a reason, reminders. Visibility only: no money is processed |
| **Maintenance** | Requests with photos, status, assignee, handler note and conversation. Untouched for 7 days means overdue, flagged to managers |
| **Messages** | Threads between residents and staff, claim and assign, attachments, close and archive |
| **Announcements** | Cover images, audience targeting, per-category channels (in-app, push, SMS, email), attachments and a seen counter |
| **Planning** | Table, month, week and year views of events and assemblies |
| **Assemblies** | Convocation, resolutions, one owner one vote, tally, admin-recorded paper votes. Staff see who voted but not the choices until the vote closes |
| **Documents** | Archive with visibility levels, storage statistics by type |
| **Audit log** | Read-only record of every change, with actor, action, date and residence |
| **Manager activity** | Per-manager KPIs, daily trend, action mix, workload and heatmap |
| **Notifications** | In-app inbox with unread state, live stream, per-channel configuration |
| **Settings and branding** | Company logo, per-residence name, cover and gallery, authentication method, retention windows, notification channels |
| **CSV export and import** | Every admin module: column picker, filters, natural-key references so a file from one instance imports into another |

## Resident app

Home hub with quick actions filtered by role, updates inbox, messages with staff, services grouped by requests, money and community, and a full profile: photo, homes, personal details, password, appearance, sessions, a copy of one's own data and account deletion requests. Light and dark themes. Arabic, French and English.

## Visibility levels

| Level | Sees |
| --- | --- |
| Owner and primary occupant | Charges, owner documents, legal notices, assemblies (owner votes) |
| Secondary occupant | Announcements and their own general threads, without money or owner documents |

## Languages

Arabic (right-to-left), French and English across dashboard and app, switchable at runtime with no layout flash. Any country phone code, so owners abroad and foreign residents can use it.

## Deliberately out of scope

Payment processing, invoicing, parking, visitor and gate access, CRM, open-ended polls and service-provider tracking. Keeping them out keeps the learning curve short and the system cheap to run.
