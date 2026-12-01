# Security and privacy

[← Back to README](../README.md)

## Access control

- **Roles:** company owner, residence administrator, owner, primary occupant, secondary occupant.
- **Scoping:** every request is scoped to a residence, and for residents to an apartment, by a global guard.
- **Database row-level security** repeats the same scope inside Postgres, set per request in the same transaction. Both layers are generated from one configuration so they cannot drift.
- **Visibility levels** are enforced in the permission layer, not in scattered role checks. A secondary occupant never reaches charges or owner documents.
- **Vote secrecy:** while an assembly is open, staff see who voted, never the choice.

## Sessions and authentication

- Staff sign in with email and password. Residents join through an invite code or QR, then use email or SMS one-time codes and set a password.
- Sessions are checked against the database on every request. Removing an occupant or an account revokes access on the next request.
- Cookies are httpOnly. No token is readable from browser code.
- The browser talks only to the dashboard's own origin. A server-side proxy forwards to the API, which keeps the cookie first-party and the API origin private.
- Rate limiting on the authentication surface.

## Auditability

Every change made through the product is recorded: who, what, when and in which residence. The log is read-only. A company owner sees all of it, a manager sees their own residences.

## Data ownership and location

One instance per developer, on the developer's server. The vendor never hosts client data. Data leaves only through the push, SMS and email channels the client configures.

## Privacy by design

Aligned with the data-protection law that applies to the developer, with Algerian Law 18-07 as the reference. The developer is the data controller.

- **Soft delete by default.** Archive, never erase, in normal operation.
- **Deletion requests** route through an administrator, who chooses to anonymise or erase permanently. Records under a legal retention obligation, such as payment history, are kept without the link to the person.
- **Retention windows** are configurable per data class by the company owner.
- **Own-data copy:** a resident can download a copy of their own data from the app, automatically and without admin approval. It contains only that person's records.
- **Files** are deleted from storage by a background sweep, never inside the request that drops their last reference, so a rollback never loses a file.

This page describes product behaviour, not legal advice. The developer's counsel confirms retention periods.

## Safe operations

- Every deploy snapshots the database first, migrates, verifies, and restores automatically on failure while the previous release keeps running.
- Slow and bulk work runs in a queue, not in a request.
- Queue storage persists to disk, so accepted jobs survive a restart.
