# Guest Access Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Allow unauthenticated guests to join meetings via shared links, entering the waiting room for host approval.

**Architecture:** Add `OptionalAuthUser` extractor to meeting-api that returns `Option<AuthUser>` instead of rejecting. Guest join/status/leave handlers generate a `guest-<random>` identity. Frontend skips login redirect when session check fails on the meeting page, showing the display name prompt instead.

**Tech Stack:** Rust (axum, rand), Dioxus (WASM), Docker multi-stage builds

**Spec:** `docs/superpowers/specs/2026-04-13-guest-access-design.md`

---

### Task 1: Add `OptionalAuthUser` extractor to meeting-api

**Files:**
- Modify: `meeting-api/src/auth.rs`

- [ ] **Step 1: Add `OptionalAuthUser` struct and `FromRequestParts` impl**

Add after the existing `AuthUser` impl (after line 65):

```rust
/// Optional authentication extractor. Returns `None` for unauthenticated
/// requests instead of rejecting with 401.
///
/// Usage in a handler:
/// ```ignore
/// async fn my_handler(OptionalAuthUser(user): OptionalAuthUser) { ... }
/// ```
#[derive(Debug)]
pub struct OptionalAuthUser(pub Option<AuthUser>);

impl FromRequestParts<AppState> for OptionalAuthUser {
    type Rejection = AppError;

    async fn from_request_parts(
        parts: &mut Parts,
        state: &AppState,
    ) -> Result<Self, Self::Rejection> {
        let token = match extract_session_token(parts, &state.cookie_name) {
            Some(t) => t,
            None => return Ok(OptionalAuthUser(None)),
        };

        match token::decode_session_token(&state.jwt_secret, &token) {
            Ok(claims) => Ok(OptionalAuthUser(Some(AuthUser {
                user_id: claims.sub,
                name: claims.name,
            }))),
            Err(_) => Ok(OptionalAuthUser(None)),
        }
    }
}
```

- [ ] **Step 2: Verify it compiles**

Run from repo root:
```bash
cd /tmp/videocall-rs && cargo check -p meeting-api 2>&1 | tail -5
```
Expected: compiles without errors (may show warnings)

- [ ] **Step 3: Commit**

```bash
git add meeting-api/src/auth.rs
git commit -m "feat(meeting-api): add OptionalAuthUser extractor for guest access"
```

---

### Task 2: Add guest ID generation helper

**Files:**
- Modify: `meeting-api/src/routes/participants.rs`

- [ ] **Step 1: Add guest ID generation function and X-Guest-Id extraction**

Add these imports at the top of `participants.rs` (merge with existing imports):

```rust
use axum::http::HeaderMap;
```

Add before the `join_meeting` function:

```rust
/// Generate a random guest user ID in the format `guest-<12 random hex chars>`.
fn generate_guest_id() -> String {
    use rand::Rng;
    let mut rng = rand::thread_rng();
    let hex: String = (0..12)
        .map(|_| format!("{:x}", rng.gen_range(0u8..16)))
        .collect();
    format!("guest-{hex}")
}

/// Extract guest ID from the `X-Guest-Id` header, if present.
fn extract_guest_id(headers: &HeaderMap) -> Option<String> {
    headers
        .get("X-Guest-Id")
        .and_then(|v| v.to_str().ok())
        .map(|s| s.trim().to_string())
        .filter(|s| !s.is_empty() && s.starts_with("guest-"))
}
```

- [ ] **Step 2: Verify it compiles**

```bash
cd /tmp/videocall-rs && cargo check -p meeting-api 2>&1 | tail -5
```

- [ ] **Step 3: Commit**

```bash
git add meeting-api/src/routes/participants.rs
git commit -m "feat(meeting-api): add guest ID generation and extraction helpers"
```

---

### Task 3: Modify `join_meeting` to accept optional auth

**Files:**
- Modify: `meeting-api/src/routes/participants.rs`

- [ ] **Step 1: Replace `AuthUser` with `OptionalAuthUser` in join_meeting**

Replace the entire `join_meeting` function with:

```rust
/// POST /api/v1/meetings/{meeting_id}/join
///
/// If the meeting doesn't exist and the user is authenticated, create it with
/// the joining user as host. Hosts are auto-admitted and receive a room_token
/// immediately. Attendees enter the waiting room.
///
/// Unauthenticated guests must provide a display_name. They cannot create
/// meetings and always enter the waiting room.
pub async fn join_meeting(
    State(state): State<AppState>,
    OptionalAuthUser(auth_user): OptionalAuthUser,
    headers: HeaderMap,
    Path(meeting_id): Path<String>,
    body: Option<Json<JoinMeetingRequest>>,
) -> Result<Json<APIResponse<ParticipantStatusResponse>>, AppError> {
    let display_name = body.as_ref().and_then(|b| b.display_name.as_deref());

    // Determine user identity: authenticated user or guest.
    let (user_id, is_guest) = match &auth_user {
        Some(au) => (au.user_id.clone(), false),
        None => {
            // Guests must provide a display name.
            if display_name.is_none() || display_name.map(|s| s.trim().is_empty()).unwrap_or(true) {
                return Err(AppError::new(
                    StatusCode::BAD_REQUEST,
                    APIError::bad_request("Display name is required for guest users"),
                ));
            }
            // Reuse guest ID from header if present, otherwise generate new one.
            let guest_id = extract_guest_id(&headers).unwrap_or_else(generate_guest_id);
            (guest_id, true)
        }
    };

    let meeting = match db_meetings::get_by_room_id(&state.db, &meeting_id).await? {
        Some(m) => m,
        None => {
            if is_guest {
                // Guests cannot create meetings.
                return Err(AppError::meeting_not_found(&meeting_id));
            }
            // Auto-create meeting with this user as host.
            let attendees = serde_json::Value::Array(vec![]);
            db_meetings::create(&state.db, &meeting_id, &user_id, None, &attendees).await?
        }
    };

    let is_host = !is_guest && meeting.creator_id.as_deref() == Some(user_id.as_str());

    if is_host {
        // Activate the meeting if it's idle or ended.
        let current_state = meeting.state.as_deref().unwrap_or("idle");
        if current_state != "active" {
            db_meetings::activate(&state.db, meeting.id).await?;
            nats_events::publish_meeting_activated(state.nats.as_ref(), &meeting_id).await;
        }

        if let Some(dn) = display_name {
            db_meetings::set_host_display_name(&state.db, meeting.id, dn).await?;
        }

        let row =
            db_participants::upsert_host(&state.db, meeting.id, &user_id, display_name).await?;

        let token = generate_room_token(
            &state.jwt_secret,
            state.token_ttl_secs,
            &user_id,
            &meeting_id,
            true,
            display_name.unwrap_or(&user_id),
        )?;

        let mut resp = row.into_participant_status(Some(token));
        resp.waiting_room_enabled = Some(meeting.waiting_room_enabled);
        resp.host_display_name = display_name.map(String::from).or(meeting.host_display_name);
        resp.host_user_id = meeting.creator_id;
        Ok(Json(APIResponse::ok(resp)))
    } else {
        // Attendee (authenticated or guest): must wait for admission.
        let current_state = meeting.state.as_deref().unwrap_or("idle");
        if current_state != "active" {
            let dn = display_name.unwrap_or(&user_id);
            let observer = generate_observer_token(&state.jwt_secret, &user_id, &meeting_id, dn)?;
            let resp = ParticipantStatusResponse {
                user_id: user_id.clone(),
                display_name: display_name.map(String::from),
                status: "waiting_for_meeting".to_string(),
                is_host: false,
                joined_at: Utc::now().timestamp(),
                admitted_at: None,
                room_token: None,
                observer_token: Some(observer),
                waiting_room_enabled: Some(meeting.waiting_room_enabled),
                host_display_name: meeting.host_display_name,
                host_user_id: meeting.creator_id,
            };
            return Ok(Json(APIResponse::ok(resp)));
        }

        let (auto_admitted, row, waiting_room_enabled) =
            db_participants::join_attendee(&state.db, meeting.id, &user_id, display_name).await?;

        // Guests are never auto-admitted even if waiting room is disabled.
        let effectively_admitted = auto_admitted && !is_guest;

        let token = if effectively_admitted {
            Some(generate_room_token(
                &state.jwt_secret,
                state.token_ttl_secs,
                &user_id,
                &meeting_id,
                false,
                display_name.unwrap_or(&user_id),
            )?)
        } else {
            None
        };

        let mut resp = row.into_participant_status(token);

        // If guest was auto-admitted by DB but we're overriding, fix the status.
        if auto_admitted && is_guest {
            resp.status = "waiting".to_string();
        }

        if !effectively_admitted {
            let dn = display_name.unwrap_or(&user_id);
            resp.observer_token = Some(generate_observer_token(
                &state.jwt_secret,
                &user_id,
                &meeting_id,
                dn,
            )?);
            nats_events::publish_waiting_room_updated(state.nats.as_ref(), &meeting_id).await;
        }
        resp.waiting_room_enabled = Some(waiting_room_enabled);
        resp.host_display_name = meeting.host_display_name;
        resp.host_user_id = meeting.creator_id;
        Ok(Json(APIResponse::ok(resp)))
    }
}
```

- [ ] **Step 2: Update imports at top of file**

Replace the existing import block with:

```rust
use axum::{
    extract::{Path, State},
    http::{HeaderMap, StatusCode},
    Json,
};
use chrono::Utc;
use videocall_meeting_types::{
    requests::JoinMeetingRequest,
    responses::{APIResponse, ParticipantStatusResponse},
    APIError,
};

use crate::auth::OptionalAuthUser;
use crate::db::{meetings as db_meetings, participants as db_participants};
use crate::error::AppError;
use crate::nats_events;
use crate::state::AppState;
use crate::token::{generate_observer_token, generate_room_token};
```

- [ ] **Step 3: Verify it compiles**

```bash
cd /tmp/videocall-rs && cargo check -p meeting-api 2>&1 | tail -10
```

- [ ] **Step 4: Commit**

```bash
git add meeting-api/src/routes/participants.rs
git commit -m "feat(meeting-api): allow unauthenticated guests to join meetings"
```

---

### Task 4: Modify `get_my_status` and `leave_meeting` for guest support

**Files:**
- Modify: `meeting-api/src/routes/participants.rs`

- [ ] **Step 1: Replace `get_my_status` function**

```rust
/// GET /api/v1/meetings/{meeting_id}/status
///
/// Polling endpoint. When status is 'admitted', the response includes the room_token.
/// Supports both authenticated users and guests (via X-Guest-Id header).
pub async fn get_my_status(
    State(state): State<AppState>,
    OptionalAuthUser(auth_user): OptionalAuthUser,
    headers: HeaderMap,
    Path(meeting_id): Path<String>,
) -> Result<Json<APIResponse<ParticipantStatusResponse>>, AppError> {
    let user_id = match &auth_user {
        Some(au) => au.user_id.clone(),
        None => extract_guest_id(&headers)
            .ok_or_else(|| AppError::unauthorized_msg("No session or guest ID"))?,
    };

    let meeting = db_meetings::get_by_room_id(&state.db, &meeting_id)
        .await?
        .ok_or_else(|| AppError::meeting_not_found(&meeting_id))?;

    if meeting.state.as_deref() == Some("ended") {
        return Err(AppError::meeting_not_active(&meeting_id));
    }

    let row = db_participants::get_status(&state.db, meeting.id, &user_id)
        .await?
        .ok_or_else(AppError::not_in_meeting)?;

    let token = if row.status == "admitted" {
        Some(generate_room_token(
            &state.jwt_secret,
            state.token_ttl_secs,
            &user_id,
            &meeting_id,
            row.is_host,
            row.display_name.as_deref().unwrap_or(&user_id),
        )?)
    } else {
        None
    };

    let mut resp = row.into_participant_status(token);
    resp.waiting_room_enabled = Some(meeting.waiting_room_enabled);
    resp.host_display_name = meeting.host_display_name;
    resp.host_user_id = meeting.creator_id;
    Ok(Json(APIResponse::ok(resp)))
}
```

- [ ] **Step 2: Replace `leave_meeting` function**

```rust
/// POST /api/v1/meetings/{meeting_id}/leave
/// Supports both authenticated users and guests (via X-Guest-Id header).
pub async fn leave_meeting(
    State(state): State<AppState>,
    OptionalAuthUser(auth_user): OptionalAuthUser,
    headers: HeaderMap,
    Path(meeting_id): Path<String>,
) -> Result<Json<APIResponse<ParticipantStatusResponse>>, AppError> {
    let user_id = match &auth_user {
        Some(au) => au.user_id.clone(),
        None => extract_guest_id(&headers)
            .ok_or_else(|| AppError::unauthorized_msg("No session or guest ID"))?,
    };

    let meeting = db_meetings::get_by_room_id(&state.db, &meeting_id)
        .await?
        .ok_or_else(|| AppError::meeting_not_found(&meeting_id))?;

    let row = db_participants::leave(&state.db, meeting.id, &user_id)
        .await?
        .ok_or_else(AppError::not_in_meeting)?;

    let is_host = meeting.creator_id.as_deref() == Some(user_id.as_str());
    if is_host {
        db_meetings::end_meeting(&state.db, meeting.id).await?;
    } else {
        let remaining = db_participants::count_admitted(&state.db, meeting.id).await?;
        if remaining == 0 {
            db_meetings::end_meeting(&state.db, meeting.id).await?;
        }
    }

    Ok(Json(APIResponse::ok(row.into_participant_status(None))))
}
```

- [ ] **Step 3: Remove old `use crate::auth::AuthUser` import if no longer needed**

Check that `AuthUser` is still used by `get_participants`. It is — `get_participants` still requires `AuthUser` (only authenticated users can list participants). So keep the import but also import `OptionalAuthUser`:

The imports from Task 3 Step 2 already include `OptionalAuthUser`. Verify `AuthUser` is still imported for `get_participants`:

Add back `AuthUser` to the imports if it was removed:
```rust
use crate::auth::{AuthUser, OptionalAuthUser};
```

- [ ] **Step 4: Verify it compiles**

```bash
cd /tmp/videocall-rs && cargo check -p meeting-api 2>&1 | tail -10
```

- [ ] **Step 5: Commit**

```bash
git add meeting-api/src/routes/participants.rs
git commit -m "feat(meeting-api): support guests in status and leave endpoints"
```

---

### Task 5: Add `bad_request` helper to APIError type

**Files:**
- Modify: `videocall-meeting-types/src/error.rs`

- [ ] **Step 1: Find and add `bad_request` constructor**

First locate the `APIError` definition:

```bash
grep -rn "pub fn unauthorized" /tmp/videocall-rs/videocall-meeting-types/src/
```

Add a `bad_request` constructor next to the existing error constructors if it doesn't already exist:

```rust
pub fn bad_request(message: &str) -> Self {
    Self {
        code: "BAD_REQUEST".to_string(),
        message: message.to_string(),
        engineering_error: None,
    }
}
```

- [ ] **Step 2: Verify it compiles**

```bash
cd /tmp/videocall-rs && cargo check -p meeting-api 2>&1 | tail -10
```

- [ ] **Step 3: Commit**

```bash
git add videocall-meeting-types/
git commit -m "feat(meeting-types): add bad_request error constructor"
```

---

### Task 6: Frontend — skip login redirect for guests on meeting page

**Files:**
- Modify: `dioxus-ui/src/pages/meeting.rs`

- [ ] **Step 1: Modify the auth check effect**

Replace lines 81-115 (the `use_effect` block for auth checking) with:

```rust
    // Auth check effect
    use_effect(move || {
        if oauth_enabled().unwrap_or(false) {
            wasm_bindgen_futures::spawn_local(async move {
                match check_session().await {
                    Ok(_) => auth_checked.set(true),
                    Err(_) => {
                        // Guest path: skip login redirect, allow joining without auth.
                        // The display name prompt will be shown instead.
                        log::info!("No active session — continuing as guest");
                        auth_checked.set(true);
                    }
                }
            });
        } else {
            auth_checked.set(true);
        }
    });
```

- [ ] **Step 2: Verify it compiles**

```bash
cd /tmp/videocall-rs && cargo check -p dioxus-ui 2>&1 | tail -10
```

Note: This requires a WASM target. If not installed locally, this will be verified during the Docker build on ICESWORD.

- [ ] **Step 3: Commit**

```bash
git add dioxus-ui/src/pages/meeting.rs
git commit -m "feat(dioxus-ui): allow guests to join meetings without login redirect"
```

---

### Task 7: Frontend — add guest ID persistence and header support

**Files:**
- Modify: `dioxus-ui/src/context.rs`
- Modify: `dioxus-ui/src/meeting_api.rs`
- Modify: `dioxus-ui/src/constants.rs`

- [ ] **Step 1: Add guest ID helpers to `context.rs`**

Add after the `generate_local_id()` function (around line 131):

```rust
// ---------------------------------------------------------------------------
// Guest ID for unauthenticated meeting participants
// ---------------------------------------------------------------------------

const GUEST_ID_STORAGE_KEY: &str = "vc_guest_id";

/// Get or create a guest ID for unauthenticated users.
///
/// Guest IDs are stored in localStorage so the same guest can poll status
/// and leave without a session cookie. The format is `guest-<random hex>`.
pub fn get_or_create_guest_id() -> String {
    let window = web_sys::window().expect("no window");
    if let Some(storage) = window.local_storage().ok().flatten() {
        if let Ok(Some(id)) = storage.get_item(GUEST_ID_STORAGE_KEY) {
            if !id.is_empty() && id.starts_with("guest-") {
                return id;
            }
        }
        let id = format!("guest-{}", generate_local_id());
        let _ = storage.set_item(GUEST_ID_STORAGE_KEY, &id);
        id
    } else {
        format!("guest-{}", generate_local_id())
    }
}

/// Clear the guest ID from localStorage (e.g. after logging in).
pub fn clear_guest_id_from_storage() {
    if let Some(storage) = web_sys::window().and_then(|w| w.local_storage().ok().flatten()) {
        let _ = storage.remove_item(GUEST_ID_STORAGE_KEY);
    }
}
```

- [ ] **Step 2: Update `meeting_api_client()` in `constants.rs` to support guest headers**

Replace the `meeting_api_client` function in `constants.rs`:

```rust
pub fn meeting_api_client() -> Result<videocall_meeting_client::MeetingApiClient, String> {
    let base_url = meeting_api_base_url()?;
    // Check if we have an active OAuth session by looking for the session cookie.
    // If not, create a client that sends the guest ID header.
    let guest_id = crate::context::get_or_create_guest_id();
    Ok(videocall_meeting_client::MeetingApiClient::new_with_guest_id(
        &base_url,
        videocall_meeting_client::AuthMode::Cookie,
        Some(guest_id),
    ))
}
```

- [ ] **Step 3: Add `new_with_guest_id` to `MeetingApiClient`**

Modify `videocall-meeting-client/src/lib.rs`. Add after the existing `new` method:

```rust
    /// Create a new client with an optional guest ID header.
    ///
    /// When `guest_id` is `Some`, the client includes `X-Guest-Id` on every
    /// request. This allows unauthenticated guests to identify themselves
    /// across requests.
    pub fn new_with_guest_id(base_url: &str, auth: AuthMode, guest_id: Option<String>) -> Self {
        Self {
            base_url: base_url.trim_end_matches('/').to_string(),
            auth,
            guest_id,
            http: Client::new(),
        }
    }
```

Add `guest_id` field to the struct:

```rust
pub struct MeetingApiClient {
    base_url: String,
    auth: AuthMode,
    guest_id: Option<String>,
    http: Client,
}
```

Update the existing `new` method to set `guest_id: None`:

```rust
    pub fn new(base_url: &str, auth: AuthMode) -> Self {
        Self {
            base_url: base_url.trim_end_matches('/').to_string(),
            auth,
            guest_id: None,
            http: Client::new(),
        }
    }
```

Update `apply_auth` to include the guest ID header:

```rust
    fn apply_auth(&self, builder: reqwest::RequestBuilder) -> reqwest::RequestBuilder {
        let builder = match &self.auth {
            AuthMode::Cookie => {
                #[cfg(target_arch = "wasm32")]
                {
                    builder.fetch_credentials_include()
                }
                #[cfg(not(target_arch = "wasm32"))]
                {
                    builder
                }
            }
            AuthMode::Bearer(token) => {
                builder.header(reqwest::header::AUTHORIZATION, format!("Bearer {token}"))
            }
        };
        // Attach guest ID header if present.
        if let Some(ref guest_id) = self.guest_id {
            builder.header("X-Guest-Id", guest_id.as_str())
        } else {
            builder
        }
    }
```

- [ ] **Step 4: Verify it compiles**

```bash
cd /tmp/videocall-rs && cargo check -p videocall-meeting-client 2>&1 | tail -5
cd /tmp/videocall-rs && cargo check -p meeting-api 2>&1 | tail -5
```

- [ ] **Step 5: Commit**

```bash
git add dioxus-ui/src/context.rs dioxus-ui/src/constants.rs videocall-meeting-client/src/lib.rs
git commit -m "feat: add guest ID persistence and header support across client stack"
```

---

### Task 8: Push branch and build on ICESWORD

**Files:** None (build and deploy)

- [ ] **Step 1: Push the branch to the fork**

```bash
cd /tmp/videocall-rs
git push origin feat/guest-access
```

- [ ] **Step 2: Clone on ICESWORD and build meeting-api image**

Run on ICESWORD:

```bash
cd ~/Projects
git clone -b feat/guest-access https://github.com/GonzRon/videocall-rs.git videocall-rs-guest
cd videocall-rs-guest

# Build meeting-api
docker build \
  -f Dockerfile.meeting-api \
  --build-arg GIT_SHA=$(git rev-parse --short HEAD) \
  --build-arg GIT_BRANCH=feat/guest-access \
  --build-arg BUILD_TIMESTAMP=$(date -Iseconds) \
  -t videocall-meeting-api:guest-access \
  .
```

- [ ] **Step 3: Build dioxus-ui image on ICESWORD**

```bash
docker build \
  -f Dockerfile.dioxus \
  --build-arg GIT_SHA=$(git rev-parse --short HEAD) \
  --build-arg GIT_BRANCH=feat/guest-access \
  --build-arg BUILD_TIMESTAMP=$(date -Iseconds) \
  -t videocall-dioxus-ui:guest-access \
  .
```

- [ ] **Step 4: Transfer images to VPS**

```bash
docker save videocall-meeting-api:guest-access videocall-dioxus-ui:guest-access | ssh hetzner-vps "docker load"
```

- [ ] **Step 5: Update docker-compose on VPS**

On VPS, edit `/opt/docker/videocall/docker-compose.yml`:
- Change `image: securityunion/videocall-meeting-api:latest` to `image: videocall-meeting-api:guest-access`
- Change `image: securityunion/videocall-dioxus-ui:latest` to `image: videocall-dioxus-ui:guest-access`

- [ ] **Step 6: Restart stack and verify**

```bash
ssh hetzner-vps "cd /opt/docker/videocall && docker compose up -d"
```

- [ ] **Step 7: Smoke test**

1. Open `https://videocall.ctrlaltrevolt.net/login` → authenticate via Authentik → create a meeting
2. Open the meeting link in an incognito window → should see display name prompt (NOT login redirect)
3. Enter display name → should enter waiting room
4. Admit from host window → guest should join meeting
