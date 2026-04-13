# Guest Access for videocall-rs

**Date:** 2026-04-13
**Branch:** `feat/guest-access`
**Fork:** `GonzRon/videocall-rs`

## Problem

videocall-rs requires all meeting participants to authenticate via OAuth. There is no way for unauthenticated guests to join a meeting via a shared link. The host wants to share a meeting link with guests who can join without creating an account, while the host remains the only authenticated user who can create and manage meetings.

## Design

### Approach

Minimal change (Option A): make the `join_meeting`, `get_my_status`, and `leave_meeting` backend endpoints accept optional authentication. Unauthenticated users are assigned a guest identity and always routed to the waiting room. The frontend skips the login redirect for unauthenticated users on the meeting page and shows the display name prompt instead.

### Security Properties

- Only authenticated users can create meetings (become host)
- Guests always enter the waiting room — never auto-admitted, never become host
- Meeting IDs are 12 random alphanumeric characters (36^12 ≈ 4.7×10^18 combinations) — not guessable
- Guest user IDs are `guest-<uuid4>` — no collision with email-based authenticated IDs
- All other endpoints (create, delete, update, list, admit, reject) remain auth-required
- Authentik policy still restricts OAuth login to `lcstyle` only

### Backend Changes

#### 1. `meeting-api/src/auth.rs` — Add `OptionalAuthUser` extractor

New struct `OptionalAuthUser(pub Option<AuthUser>)` that implements `FromRequestParts<AppState>`. Same token extraction logic as `AuthUser`, but returns `Ok(OptionalAuthUser(None))` instead of `Err(401)` when no valid credentials are found.

#### 2. `meeting-api/src/routes/participants.rs` — Guest join flow

**`join_meeting`**: Change parameter from `AuthUser` to `OptionalAuthUser`.

When authenticated (`Some(AuthUser)`):
- Existing behavior unchanged

When unauthenticated (`None`):
- Require `display_name` in request body — return 400 if missing
- Generate `guest-<uuid4>` as user_id
- Look up meeting — if it doesn't exist, return 404 (guests cannot create meetings)
- If meeting exists but is not active, return `waiting_for_meeting` status with observer token
- If meeting is active, always route to waiting room via `join_attendee` (never auto-admit)

**`get_my_status`**: Change to `OptionalAuthUser`. When unauthenticated, extract `user_id` from a `X-Guest-Id` request header (set by frontend from localStorage). This allows guests to poll their waiting room status.

**`leave_meeting`**: Same pattern as `get_my_status` — accept `OptionalAuthUser`, fall back to `X-Guest-Id` header.

#### 3. Guest ID persistence

The frontend stores the guest UUID in localStorage (`vc_guest_id`). On subsequent requests (status polling, leave), the frontend sends this as `X-Guest-Id` header so the backend can identify the guest across requests without a session cookie.

### Frontend Changes

#### 1. `dioxus-ui/src/pages/meeting.rs` — Skip login redirect for guests

The auth check effect (lines 81-115) currently redirects to `/login` when the session check fails. Change: when session check fails, set `auth_checked = true` anyway (don't redirect). The user sees the display name prompt and can join as a guest.

#### 2. `dioxus-ui/src/meeting_api.rs` — Add guest ID header

When no OAuth session exists, include `X-Guest-Id` header from localStorage on join/status/leave requests. The `MeetingApiClient` in cookie mode already sends credentials if present — no cookies means no auth, which triggers the guest path on the backend.

#### 3. `dioxus-ui/src/context.rs` — Guest ID utility

Add `get_or_create_guest_id()` function that reads/writes `vc_guest_id` from localStorage. This is separate from the existing `get_or_create_local_user_id()` which generates a different format.

### Files Modified

| File | Change |
|------|--------|
| `meeting-api/src/auth.rs` | Add `OptionalAuthUser` extractor (~20 lines) |
| `meeting-api/src/routes/participants.rs` | Guest logic in join/status/leave (~60 lines) |
| `dioxus-ui/src/pages/meeting.rs` | Skip redirect on auth failure (~5 lines) |
| `dioxus-ui/src/meeting_api.rs` | Add guest ID header support (~15 lines) |
| `dioxus-ui/src/context.rs` | Add `get_or_create_guest_id()` (~10 lines) |

### What Does NOT Change

- Meeting ID generation
- Host creation flow (auth required)
- Waiting room admit/reject mechanics
- All meeting CRUD endpoints (auth required)
- OAuth configuration and Authentik integration
- WebSocket/WebTransport connection layer
- Docker image structure (same Dockerfiles)

### Build & Deploy

1. Build custom images on ICESWORD (8 cores, 62GB RAM)
2. Tag as `ghcr.io/gonzron/videocall-meeting-api:guest-access` and `ghcr.io/gonzron/videocall-dioxus-ui:guest-access`
3. Push to GHCR (or `docker save`/`docker load` to VPS)
4. Update `/opt/docker/videocall/docker-compose.yml` on VPS to use custom images
5. `docker compose up -d` — no migration needed (no schema changes)

### Testing

- Authenticated user creates meeting → becomes host (unchanged)
- Unauthenticated user visits meeting link → sees display name prompt → joins waiting room
- Host admits guest → guest enters meeting
- Guest with no meeting link → 404 (cannot create meetings)
- Multiple guests can join same waiting room
- Guest leaving and rejoining gets new guest ID (no persistent identity)
