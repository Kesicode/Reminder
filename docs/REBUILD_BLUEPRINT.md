# Rebuild Blueprint — Cross-Platform Personal & Group Reminder Platform

Status: Proposed baseline specification
Date: 2026-12-26
Repository: https://github.com/Kesicode/Reminder
Default branch observed: master

## 1. Product direction

Rebuild the existing reminder application as a cross-platform, offline-first reminder platform supporting:
- Personal reminders
- Shared group reminders
- Multi-member assignments
- Per-member acknowledgement and completion policies
- Reliable local and remote notifications
- Recurring schedules
- Cross-device synchronization
- Web, Android, iOS and Windows access

Product name, branding and final visual system are intentionally undecided.

## 2. Reference repositories and reuse policy

Primary product/domain reference:
- https://github.com/Kesicode/Reminder
  - Existing Next.js/TypeScript/Firebase application
  - Personal and group reminders
  - Group invitations, owner/admin/member roles
  - Assignment and visibility restrictions
  - Calendar, dashboard, activity and notification centre
  - Firestore rules, Functions and architecture documents

Secondary references:
- https://github.com/Casvt/MIND
  - Precision scheduling, cron, time-zone-aware reminders, Apprise notification integration
  - GPL-3.0; do not copy/derive code without complying with GPL obligations.
- https://github.com/mtzanidakis/dodo
  - Recurring tasks, snooze, completion actions, Telegram and browser notification patterns
  - MIT.
- https://github.com/KenWeTech/My-Nudgr
  - RRULE, multiple alert lead-times, confirmation, relentless nudging, webhook integrations
  - License must be verified before copying code.

Do not merge repositories wholesale. Reimplement selected behaviors with clean-room domain modules, preserve attribution where required, and audit dependency/code licenses.

## 3. Audit findings in existing repository

The repository README describes an enterprise collaborative reminder platform and lists Next.js 15, Tailwind v4, Zustand, React Hook Form, Zod, Firebase Auth, Firestore, Cloud Functions and FCM. The current frontend package manifest actually specifies Next.js 16.2.9, React 19.2.4 and Firebase 12.14.0; docs and package versions should be reconciled.

Observed implementation issues:
1. Cloud scheduler runs every 15 minutes and checks a time window; it is not suitable for precise delivery and can duplicate sends.
2. Current recurrence supports none/daily/weekly/monthly and generates next reminder on completion; recurrence needs a proper rule + occurrence model.
3. Firestore rules permit overly broad authenticated reads/creates for groups, memberships and invitations. Tighten authorization and recipient scoping.
4. Current reminder form only offers basic recurrence choices and no robust timezone/RRULE configuration.
5. FCM token is stored as an array on user doc; move to per-device registration with token refresh, platform and permission metadata.
6. Browser notification setup requests permission during hook initialization; request only after user intent/context and support platform-specific paths.
7. Firestore realtime listeners do not constitute a complete local-first offline architecture. Add durable SQLite data, operation outbox and deterministic sync.
8. Group completion and snooze semantics need explicit policies and per-member state.
9. Group deletion currently batches group, members and reminders in the client. Move destructive/cascading operations to trusted backend jobs with pagination and audit.
10. Current group read rules are broader than membership-based privacy should permit; do not rely on UI hiding to enforce access.
11. Current group invite accept flow must be verified server-side against authenticated email/invite token; never allow arbitrary membership document creation.
12. Current scheduler uses UTC date conversion and server-local hour comparisons; persist explicit timezone and calculate instants consistently.

## 4. Product capabilities

### Personal reminders
- Create/edit/delete/archive/complete
- Title, description, due instant, timezone, priority, tags and category
- One-time and recurring rules
- Multiple alert offsets
- Snooze, dismiss, complete, postpone
- Reminder history and audit
- Overdue, today, upcoming, completed views

### Group reminders
- Create private groups and invite members
- Secure invitations via email or expiring invite link
- Roles: owner, admin, member
- Group-wide reminders visible to all authorized members
- Assigned reminders for one or multiple members
- Visibility modes: all group members; assignees + admins; creator + admins (where allowed)
- Realtime group updates/activity timeline
- Assignment and due-date change notifications
- Group-level default timezone/notification policy, overridable per reminder
- Remove/leave group revokes access and future notification eligibility

### Completion policies
Each group reminder defines one policy:
- ANY_MEMBER: one authorized member completion completes the shared occurrence
- EVERY_MEMBER: each active eligible member must acknowledge/complete
- ASSIGNED_MEMBERS: only current assignees count toward completion
- OWNER_CONFIRMATION: members can mark done, but owner/admin confirms final completion

Keep per-member acknowledgement separate from occurrence completion. Record actor, timestamp, action and idempotency key.

### Snooze
Default to per-user snooze. A user's snooze must not silence or move another member's notification. Optional group-wide snooze may be introduced only as an explicit group policy with role/permission checks.

### Notifications
- Android local notifications
- iOS local notifications
- Web Push/service-worker notifications
- FCM/APNs for server-originated events and sync changes
- Optional email/Telegram/Apprise-style integrations
- Action buttons: complete, acknowledge, snooze, open
- Multiple lead-time alerts
- Priority and escalation rules
- Retry and dead-letter handling
- Delivery audit, deduplication and per-device settings
- Permissions onboarding and fallback status

Do not promise exact delivery under OS restrictions. Device-local notifications are primary for an already-synchronized timed reminder; push is used for remote changes/assignments and backend-originated events. Handle platform-specific permissions and limits.

## 5. Architecture baseline

Recommended initial architecture:
- Frontend: Next.js + TypeScript + Tailwind
- Native shell: Capacitor for Android/iOS
- PWA: web installation on supported browsers; Windows access via PWA
- Local persistence: SQLite via platform-appropriate adapter
- Cloud identity: Firebase Auth
- Cloud database/realtime: Firestore
- Trusted backend: Firebase Cloud Functions (server-side authorization, invitation, scheduling jobs, notification fanout, deletion and sync validation)
- Push: FCM/APNs and Web Push
- Validation/contracts: Zod on client; trusted server validation
- State: Zustand for UI/application state, not as data source of truth
- Testing: Vitest, Playwright, Firebase Emulator Suite, platform/device notification tests

Keep domain interfaces provider-agnostic to permit later migration to another backend/database. Do not introduce FastAPI/PostgreSQL at the same time as a Firebase rebuild unless a documented requirement justifies it.

## 6. Domain architecture

Separate modules:
- identity
- profiles
- devices
- groups
- membership
- invitations
- reminders
- recurrence
- occurrences
- assignments
- acknowledgements
- notification-preferences
- notification-delivery
- sync
- activity/audit
- calendar
- administration
- integrations

Keep domain logic independent of React, Firestore SDK and native notification APIs. Define adapters for persistence, remote sync, clock/timezone, notification delivery and recurrence computation.

## 7. Proposed data entities

users:
- id, email, displayName, avatarUrl, createdAt, updatedAt, status

devices:
- id, userId, platform, installationId, pushToken, tokenUpdatedAt, localNotificationCapability, pushPermission, timezone, appVersion, lastSeenAt, revokedAt

groups:
- id, name, description, ownerId, defaultTimezone, settings, createdAt, updatedAt, archivedAt

groupMembers:
- id, groupId, userId, role, status, joinedAt, removedAt

invitations:
- id, groupId, normalizedEmail, invitedBy, tokenHash, role, status, expiresAt, acceptedBy, createdAt

reminders:
- id, scope (PERSONAL|GROUP), ownerId, groupId nullable, title, description, priority, timezone, startAt, recurrenceRule, endAt, visibilityPolicy, completionPolicy, status, version, createdAt, updatedAt, deletedAt

reminderAssignments:
- id, reminderId, occurrenceId nullable, userId, assignedBy, status, assignedAt

reminderOccurrences:
- id, reminderId, recurrenceId, scheduledAtUtc, timezone, status, generatedAt, version
- unique key on reminderId + recurrenceId

acknowledgements:
- id, occurrenceId, userId, state, actedAt, note, idempotencyKey
- unique key on occurrenceId + userId + action scope

notificationPreferences:
- userId, deviceId nullable, channel, enabled, quietHours, sound, leadTimes, escalationPolicy

notificationDeliveries:
- id, occurrenceId, recipientUserId, deviceId nullable, channel, scheduledAt, attemptedAt, deliveredAt, status, attemptCount, idempotencyKey, providerMessageId, errorCode

syncOperations:
- id, actorUserId, deviceId, entityType, entityId, operation, baseVersion, payload, createdAt, state, serverVersion, conflictId

activityEvents:
- id, groupId nullable, actorId, entityType, entityId, action, metadata, createdAt

All entities need server timestamps, stable IDs, versioning and deletion/tombstone policy as appropriate. Avoid denormalized user-visible fields as authority for access decisions.

## 8. Time and recurrence model

- Store scheduled instants in UTC and IANA timezone separately.
- Persist local wall-clock recurrence intent and timezone; do not convert a recurring 9 AM local reminder into a fixed UTC time.
- Use RFC 5545 RRULE semantics for recurrence, with clear supported subset and validation.
- Model recurrence definition separately from generated occurrences.
- Generate a bounded rolling occurrence horizon.
- Use idempotent occurrence generation.
- Define DST gap/overlap handling and month-end semantics.
- Every delivery should be based on an occurrence + recipient + channel idempotency key.
- Reschedule pending local notifications after changes, app launch, permission changes and OS reboot where supported.
- Do not use a 15-minute polling window as the core notification scheduler.

## 9. Offline-first synchronization

- Local SQLite is the immediate source for the user's offline view/actions.
- Each mutation writes transactionally to local DB and durable outbox.
- Sync worker sends operations with entity ID, operation ID, base version and payload.
- Server validates authorization and applies accepted operations idempotently.
- Remote changes update local DB through cursor/version sync.
- Use optimistic UI, but preserve pending/sync-failed/conflict states.
- Conflict policy must be entity-specific:
  - Reminder text/metadata: explicit field-level merge or last-writer with server version and audit.
  - Schedule edits: conflict surfaced if two devices change recurrence/time incompatibly.
  - Completion/acknowledgements: append-only/idempotent, never overwrite another member's action.
  - Membership/roles: server-authoritative only.
- Deletions use tombstones until all active sync cursors have safely advanced.
- Group offline edits may be queued, but access must be revalidated on reconnect; never assume a removed member's queued mutation is still authorized.

## 10. Group security model

- No client may create arbitrary memberships, change roles or accept invites without trusted authorization.
- Verify invitation token, expiry, recipient identity and group status on server.
- Restrict reads by membership and reminder visibility; Firestore rules must be query-compatible and tested in emulator.
- Treat group role and membership status as server-controlled.
- Ensure notification fanout independently checks current membership, visibility and assignment at send time.
- Revoking membership stops future delivery, removes access to realtime queries and invalidates relevant client cache.
- Avoid leaking private reminder titles/metadata through notification previews, search, calendar aggregation or activity logs.
- Super-admin actions require custom claims and audit logs.
- Rate limit invitation, group creation and reminder fanout endpoints.
- App Check is defense in depth, not a substitute for authorization.

## 11. Reference-specific design learnings

MIND:
- Fine-grained scheduling, cron, timezone support and notification provider abstraction.
- Separate reminder management from delivery provider integrations.

Dodo:
- Snooze and complete from notification action.
- Repeat until complete as a policy, not an uncontrolled timer.
- PWA and Telegram as additional delivery channels.

My Nudgr:
- Reminder lead times, escalation and confirm links.
- RRULE recurrence and webhook/import/export design.

Existing Reminder:
- Retain product concepts: groups, group pages, role model, activity, calendar, admin.
- Rebuild access rules, scheduler, recurrence, offline persistence and delivery registration.

## 12. Roadmap / milestone gates

M0 — Audit/spec:
- Document current behavior, dependency/license audit, threat model, schemas, architecture and acceptance tests.

M1 — Domain + local core:
- Domain types, SQLite migrations, personal reminder CRUD, calendar and local data tests.

M2 — Recurrence/scheduling:
- RRULE subset, timezone/DST tests, occurrence generator, deduplication and recovery.

M3 — Device notifications:
- Android, iOS, web adapters; permissions; action callbacks; reboot/restart tests.

M4 — Groups:
- Invitations, secure RBAC, group visibility, assignments, acknowledgement policies, group activity.

M5 — Sync:
- Durable outbox, delta sync, versioning, conflict policy, tombstones, revoked membership tests.

M6 — Advanced:
- escalation, notification channels, integrations, analytics, import/export, optional AI.

M7 — Release hardening:
- security rules suite, load tests, accessibility, device matrix, backups, observability and release builds.

No milestone is complete merely because a screen exists. It requires unit, integration and acceptance tests for its behaviors.

## 13. Definition of done

- Personal reminders can be created/edited offline and sync later.
- Group reminders are visible only to authorized users.
- Each group member receives only intended notifications.
- Personal snooze does not affect other members.
- Completion policy is correctly enforced and concurrency-safe.
- Recurrence creates one occurrence per recurrence ID, even under retries.
- A device can reconstruct future local notification schedules from local data.
- Server delivery uses deduplication and delivery status.
- Reboot/restart/permission changes are handled within OS capabilities.
- Role/invitation/access revocation is tested against forged client requests.
- Web, Android and iOS behavior has platform-specific test evidence.

## 14. Explicit non-goals for the first implementation

- No chat/messaging system.
- No file/media uploads.
- No premature AI features.
- No blind repository merge.
- No unverified claims of guaranteed alarm delivery on all OS states.
- No simultaneous Firebase-to-FastAPI/PostgreSQL migration without a demonstrated need.

## 15. Source links

- https://github.com/Kesicode/Reminder
- https://github.com/Casvt/MIND
- https://github.com/mtzanidakis/dodo
- https://github.com/KenWeTech/My-Nudgr
- https://datatracker.ietf.org/doc/html/rfc5545
- https://capacitorjs.com/docs/apis/local-notifications
- https://firebase.google.com/docs/firestore/manage-data/enable-offline
- https://firebase.google.com/docs/cloud-messaging
