# Quill

Multi-tenant chat backend. Built to replace TalkJS in `urbancare_monolith` and be reused by future apps.

**Status: live.** Prod `quill.urbancare.ge` and dev `quill-dev.urbancare.ge` run on the urbancare VM, deployed on push; urbancare is tenant #1. This file began as the design spec and is kept as the source of truth for the code; operations (environments, deploy, env, local-dev safety) are in the folder map `../CLAUDE.md`.

**Other projects learn Quill from the `learn-quill` skill** (`~/.claude/skills/learn-quill`, outside this repo). Anything an integrating app could notice (a route, event, field, limit, error key, signature, callback or delivery behaviour) changes the skill in the same piece of work, without being asked. How: `../CLAUDE.md`, "The learn-quill skill".

---

## Why this exists

Urbancare used TalkJS for apartment-wide group chat. Reasons for replacing it:

- **Cost** — TalkJS's pricing scales with MAU; the apartment-management product would hit the paywall quickly.
- **Design control** — `<Chatbox>` styling is constrained; chat UI never matched the rest of urbancare's surfaces.
- **Vendor lock-in not a primary driver** — but byproducts (messages stored on TalkJS's side, identity sync overhead) go away with this build.

**What's kept from the TalkJS mental model**: rooms are an abstract "N-participant container" — could be 1:1, group of 5, or apartment-wide. The chat backend knows nothing about apartments or what an app's users represent. It only knows users (opaque IDs) and rooms.

**Reusability is intentional.** Quill is designed multi-tenant from day one. Urbancare is App #1. Each future product gets its own `appId` + `privateKey` and the same chat backend serves them all in isolation.

---

## Scope of MVP

In:
- Rooms with arbitrary participant sets (1+ users).
- Send + receive messages with real-time delivery.
- History pagination.
- Read receipts (`lastReadAt` per participant).
- Typing indicators.
- Image / file attachments (delegated to the calling app's file storage).
- Push notification fan-out (delegated back to calling app's push pipeline).

Out (initially):
- A built-in admin UI. The operator console is a separate app, **quill-admin** (repo `quill-admin`, checked out as `../quill_admin`, live at `quill-admin(-dev).urbancare.ge` since 2026-10-16); it only calls `/admin/**`.
- Voice recording and the **composer** emoji picker: these live in **the calling app's frontend**, not in Quill. See "Frontend features" below. (Message *reactions* are a different thing and are in Quill; see "Limits on message reactions".)
- Threaded replies, search. Defer. (Message edit/delete shipped; quote-reply rides the app-owned `metadata` bag and needs no Quill change.)
- Distributed scaling (Redis adapter, multi-instance). Single instance until proven necessary.
- Multi-instance cache invalidation. AppRegistry mutations update the local cache directly; for multi-instance deployment, add Mongo change streams on `chat_apps`.

---

## Tech stack

```
Runtime:          Node 24 (the VM and the deploy workflow)
Framework:        NestJS 11.x
WebSocket:        @nestjs/websockets + @nestjs/platform-socket.io (Socket.IO v4)
HTTP:             @nestjs/platform-express
Database:         MongoDB (Quill's own database, `QUILL_DB_NAME`: `quill-prod`, `quill-dev`)
ODM:              @nestjs/mongoose + mongoose 8.x
Validation:       class-validator + class-transformer
JWT/signing:      Node's built-in `crypto.createHmac` (no jsonwebtoken needed)
Config:           @nestjs/config (env-driven)
Logging:          Nest's built-in `Logger` (pino is NOT a dependency)
Package manager:  npm (package-lock.json — there is no pnpm lockfile)
Build:            Nest CLI → dist/
Deploy:           port 8086 (dev 8087). GitHub Actions (`.github/workflows/deploy.yml`)
                  builds on a push to `dev` / `prod` and ships the release to the VM's
                  `ops/ci-receive.sh` (urbancare monolith), which runs it from
                  `~/deploy/quill-<env>/current` (README.md → Deploy, `../CLAUDE.md`).
                  The VM builds nothing. The systemd units and nginx vhosts live only
                  on the VM, not in this repo.
```

⚠️ **The Dockerfile does not build.** It runs `corepack enable && pnpm install
--frozen-lockfile` against `COPY package.json pnpm-lock.yaml* ./`, but the repo
is npm-managed — the glob matches nothing and pnpm aborts on a missing lockfile
with that flag. The pnpm lockfile was deliberately removed; the Dockerfile was
not updated to match. Switch it to `npm ci` before relying on a container build.

**Why not Kotlin + Spring** (matching the monolith): briefly considered. Rejected because (a) Socket.IO is genuinely the best-in-class chat library and rewriting its primitives in raw Spring WS is busy work; (b) TypeScript shares with urbancare_front, so message-event type definitions can be shared between client and server; (c) ~10× lighter idle memory than another Spring app on the same VPS.

**Cost taken**: a third language in the ops surface (Kotlin / TypeScript / Dart already). Acceptable because the chat service shares a language with the frontend.

---

## Multi-tenancy

**Tenant = app.** Identified by `appId`.

Each registered app has:
- `appId` — public identifier, safe to ship in client bundles.
- `privateKey` — server-only shared secret. Lives on (a) the app's own backend, (b) Quill's app registry. Never touches clients.

The `appId` is a partition key — every Mongoose schema (`Room`, `Participant`, `Message`) carries it, every query filters by it. **User IDs are scoped per app** — `userId = "abc"` in app A is a different user from `userId = "abc"` in app B. Cross-app contamination is impossible by construction.

### App registry

**Source of truth is `chat_apps` (Mongo).** Each row carries the appId (= `_id`), label, and the app's private key envelope-encrypted under `QUILL_MASTER_KEY` (see `chat_apps` schema). On boot, `AppRegistry.onModuleInit` reads every non-revoked row, decrypts each `encryptedKey`, and caches plaintext keys in memory.

Guards look keys up in that cache (`getKey`, `findAppByKey`). The admin mutations (`register`, `rotate`, `unregister`) write Mongo first, then the cache; `register` and `rotate` return the plaintext key once. `reload()` rebuilds the cache. See `src/auth/app-registry.service.ts`.

**Required env vars** — boot crashes if any is missing or malformed:

```
MONGO_URI=<connection string>        # QuillConfig.mongoUri throws when unset
QUILL_MASTER_KEY=<64 hex chars>      # 32 random bytes — encrypts every app's key in chat_apps
QUILL_ADMIN_TOKEN=<long random hex>  # bearer for /admin endpoints
```

Optional: `PORT` (8086), `QUILL_DB_NAME` (overrides the DB in the URI),
`QUILL_CORS_ORIGINS` (default `*`, **HTTP only** — the WS gateway hardcodes
`origin: '*'` in its decorator, so this does not restrict socket origins),
`QUILL_LINK_PREVIEWS` (default `true`; `false` disables outbound preview fetches).

Loaded from `.env.local` then `.env`. **There are no `QUILL_APP_*` env vars** — apps are added/removed at runtime via `/admin/**`.

### Creating, rotating, and revoking apps

All `/admin/**` are guarded by `AdminTokenGuard` (constant-time match against `QUILL_ADMIN_TOKEN`).

```
POST   /admin/apps               { label }               → { appId, label, privateKey }   (key shown ONCE)
GET    /admin/apps                                       → [{ appId, label, createdAt, rotatedAt, revoked, callbackUrl? }]
PATCH  /admin/apps/:appId        { callbackUrl }         → { success: true }
POST   /admin/apps/:appId/rotate                         → { privateKey }   (new key, shown ONCE)
DELETE /admin/apps/:appId                                → { success: true }   (soft delete)
```

- `POST /admin/apps` generates a fresh 32-byte privateKey, encrypts it, inserts a `chat_apps` row, updates the cache, returns plaintext. Plaintext is **only** in the response — never retrievable again.
- `PATCH /admin/apps/:appId` sets the notify callback target (see "Push notifications"). Write-through to Mongo plus a cache patch, so it takes effect on the next message with no restart and no socket disruption. `{"callbackUrl": null}` — or an empty body — clears it, which switches callbacks off. Validated as an absolute `http`/`https` URL of at most 512 chars; `require_tld` is deliberately off so `http://localhost:8085/…` and in-cluster service names are accepted. 404 if the app is unknown or revoked.
- `POST /admin/apps/:appId/rotate` generates a new key, replaces `encryptedKey`, sets `rotatedAt`, swaps the cache, **disconnects every open Socket.IO connection for this appId**. Clients reconnect with a fresh signature.
- `DELETE /admin/apps/:appId` sets `revoked: true`, drops the cache entry, disconnects open sockets. Rooms/participants/messages stay; the appId becomes unreachable. Manual hard-delete of the row is fine when you're sure.

Read-only stats for quill-admin (`src/admin/admin-stats.*`, same `AdminTokenGuard`):

```
GET /admin/overview?tz=&days=            → totals, per-app counters, messages per day (all apps)
GET /admin/apps/:appId/rooms             → every room of the app (≤ 2,000, deleted included) with counters
GET /admin/apps/:appId/rooms/:roomId?tz=&days= → one room: counters, members (joinedAt, lastReadAt, online), per-day series
```

Counters are rooms, membership rows, distinct users, messages (every row ever sent, tombstones included), messages in the last 24 h, last message time, and users/sockets connected right now (`ConnectionRegistry.liveByApp`, `hasActive`). `tz` is an IANA zone (default `UTC`, 400 `INVALID_TIME_ZONE` otherwise) the per-day series is bucketed in; `days` is 1–90 (default 14). **They never return message content, attachments or metadata**: the console operates Quill, it does not read chats. The message counts group over every row in scope (a collection scan for the overview), fine at today's volume; cache them or keep counters on the room if `chat_messages` reaches millions.

Day-to-day registration:

```bash
# generate the master + admin secrets once, on first deploy
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"  # → QUILL_MASTER_KEY
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"  # → QUILL_ADMIN_TOKEN

# any time later, add an app
curl -X POST http://quill.example.com/admin/apps \
  -H "Authorization: Bearer $QUILL_ADMIN_TOKEN" \
  -d '{"label":"acme"}' -H "Content-Type: application/json"
# → { "appId": "...", "privateKey": "...", "label": "acme" }
# Capture privateKey immediately and put it in acme's backend env.
```

---

## Auth model (TalkJS-equivalent)

Two distinct credentials, two distinct callers:

| Caller | Credential | Used for |
|---|---|---|
| App backend → Quill (REST) | `Authorization: Bearer <privateKey>` | Internal admin endpoints (`/internal/**`): create rooms, manage participants |
| App user → Quill (WebSocket) | `auth: { appId, userId, signature }` | Connecting to the chat server, sending messages |

### Signature format — copied from TalkJS verbatim

```
signature = HMAC-SHA256(userId, app_privateKey)
```

The signature is computed **only over the userId**. Not over appId, not over an expiry, not over anything else. Output as a hex string.

**No expiry.** Reasoning (same as TalkJS):
1. The signature proves identity, not authorization. Access checks live in the `chat_participants` table — kicking a user from a room instantly revokes access regardless of signature validity.
2. Stealing a signature is no worse than stealing the app's session cookie. The user is already authenticated to the app to receive the signature in the first place.
3. No refresh dance on the frontend — mint once at page load, reuse.

### Who signs, who verifies

```
                    privateKey (shared secret)
                       /              \
                      /                \
                 App backend          Quill
                  (signs)           (verifies)
```

The app's backend signs because **it's the only one that can authenticate the user** — Quill has no idea who urbancare's users are, only the urbancare monolith does. Quill's job is to trust the assertion.

### App backend integration (urbancare monolith side)

The monolith mints signatures at:

```
GET /api/chat/session
  (auth: urbancare's auth-token cookie)
→ { appId, userId, signature }
```

Kotlin sketch:

```kotlin
@GetMapping("/api/chat/session")
fun mintSession(@CurrentUser user: UserDoc): ChatSessionRes {
    val signature = hmacSha256Hex(user.id, chatProperties.appKey)
    return ChatSessionRes(
        appId = chatProperties.appId,
        userId = user.id,
        signature = signature,
    )
}
```

### Quill WS handshake check

A Socket.IO middleware registered in `ChatGateway.afterInit` runs `verifyWsHandshake` (`src/auth/ws-session.guard.ts`) before the connection is established, so a bad handshake reaches the client as `connect_error`. It requires `appId`, `userId` and `signature`, both ids as 24-hex ObjectIds, a known app, and a valid signature, then sets `socket.data.appId` and `socket.data.userId`. `WsSessionGuard` on the message handlers only re-checks that those are set.

### Internal-key guard

`InternalKeyGuard` (`src/auth/internal-key.guard.ts`) covers the app backend's REST calls (`/internal/**`): it finds the app by the `Authorization: Bearer <private key>` header, answers 401 otherwise, and sets `req.appContext = { appId }`, which scopes every query.

---

## Data model

Quill has its own database per environment (`quill-prod`, `quill-dev`) on the VM's `mongod`, and **only Quill** writes to it. The monolith goes through the API and never reads Quill's collections.

### `chat_rooms`

```typescript
{
  _id: ObjectId,           // Quill-internal surrogate (auto-generated)
  appId: ObjectId,
  roomId: ObjectId,        // caller-supplied external id (e.g. apartmentId)
  name?: string,           // optional display label, app-specific
  deleted: boolean,        // soft-delete flag
  createdAt: Date,
}
```

Compound unique index `(appId, roomId)` — that pair, **not `_id`**, is the room's identity. `roomId` is the id the consuming app supplies (urbancare passes `apartmentId`); `_id` is an internal surrogate Quill generates. This keeps tenants isolated: two apps may use the same `roomId` and the `(appId, roomId)` index keys them apart. Participants and messages reference the external `roomId` (scoped by `appId`), never `_id`, so there's no internal-id lookup. The API echoes `roomId` back as `RoomRes.id` — callers always see the id they supplied.

### `chat_participants`

```typescript
{
  _id: ObjectId,
  appId: ObjectId,         // indexed
  roomId: ObjectId,
  userId: ObjectId,        // app-scoped user id
  joinedAt: Date,
  lastReadAt?: Date,       // for unread counts + read receipts
}
```

Compound unique index: `(appId, roomId, userId)`.
Compound index for room lookups: `(appId, userId)` — for listing a user's rooms.

### `chat_messages`

```typescript
{
  _id: ObjectId,
  appId: ObjectId,         // indexed
  roomId: ObjectId,
  senderId: ObjectId,      // app-scoped userId
  content: string,         // plain text; emoji are just Unicode chars
  createdAt: Date,
  attachments?: [
    {
      type: 'image' | 'audio' | 'file',
      fileId: ObjectId,    // the *calling app's* file id, not Quill's
      mimeType?: string,
      sizeBytes?: number,
      durationMs?: number, // for audio
    }
  ],
  linkPreviews?: [
    {
      url: string,
      title?: string,
      description?: string,
      imageUrl?: string,
      siteName?: string,
    }
  ],
  metadata?: Record<string, unknown>,   // opaque, app-owned; Quill never reads it
  reactions?: { [userId: string]: string },  // emoji reactions — see below
  editedAt?: Date,
  deleted: boolean,
  deletedAt?: Date,
  // v2 fields when needed: replyToId
}
```

Compound index for history pagination: `(appId, roomId, createdAt, _id)`. **No index on `reactions`** — see below.

#### Reactions

Stored as a **map keyed by the reacting user's id**, `{ "<userId hex>": "<emoji>" }` — not an array of `{userId, emoji}` pairs. The shape is chosen entirely for concurrency:

- **One reaction per user per message is structural.** A map key cannot repeat, so a double-tap (or the same user on two devices) can never produce two entries. No dedup logic, no unique index, no read-modify-write.
- **Every mutation is a single atomic op on a distinct document path.** Set/replace is `$set { "reactions.<uid>": emoji }`; remove is `$unset { "reactions.<uid>": "" }`. Two users reacting in the same instant address two *different* paths, so both survive — neither can overwrite the other. An array shape would have forced either a read-modify-write `doc.save()` (lost updates under a reaction burst in an apartment-wide room, which is exactly the load pattern here) or a `$pull`+`$push` pair, which Mongo rejects outright as a conflicting update on one path.
- **Toggle is decided by the query predicate, not by a prior read.** `setReaction` matches on `"reactions.<uid>": { $ne: emoji }`, so it lands only when the user's reaction actually differs (and `$ne` also matches a *missing* path, so a first-ever reaction is the same single op). A miss means "they already hold this emoji" → `clearReaction` runs with the mirror predicate `"reactions.<uid>": emoji`. Common path is one round trip; toggle-off is two.

Cost of the shape: BSON field names must be strings, so this is the **one documented exception to the "every id-bearing field is stored as an ObjectId" convention** — the keys are 24-char hex strings. They are validated as ObjectId hex by the WS handshake guard before they ever become field names, so they cannot contain `.` or a leading `$`.

Absent on messages nobody has reacted to (`default: undefined` — no empty map is ever written), which is why **no migration is needed**: existing rows read as `undefined`, and `$set` on `reactions.<uid>` creates the path on demand.

**No new index is warranted.** Every reaction touches exactly one document, located by `_id` (plus `appId`/`roomId`/`deleted` as in-document predicates) — the default `_id` index already serves it as a point lookup. There is no query that filters or sorts *by* reaction, and indexing a map field would create a multikey index over a hot, high-churn path for no reader. Revisit only if a "messages I reacted to" query ever appears.

Values are constrained at the service layer to the canonical set in `src/message/reactions.ts` (`👍 ❤️ 😂 😮 😢 🙏`) — the single source of truth, re-exported from `ws/ws-events.ts` for clients to copy and served at runtime from `GET /config`. The read-side projection also drops any stored value outside the set, so the set can be narrowed later without a migration. `MessageService.remove` clears `reactions` alongside `metadata`, so a tombstone carries neither.

### `chat_apps`

```typescript
{
  _id: ObjectId,                  // = the appId, referenced by every other chat_* row
  label: string (unique),         // 'urbancare' — friendly name for logs/admin
  encryptedKey: string,           // base64(IV || ciphertext || authTag) — AES-256-GCM under QUILL_MASTER_KEY
  rotatedAt?: Date,               // last key rotation
  callbackUrl?: string,           // notify webhook target; ABSENT = no callbacks (the default off state)
  revoked: boolean,               // soft-delete; revoked apps stop authenticating but rooms stay
  createdAt: Date,
}
```

**Source of truth for the registry.** `AppRegistry` loads non-revoked rows on boot, decrypts each `encryptedKey`, and caches plaintext keys in memory for hot-path auth. Mutations (`register` / `rotate` / `unregister`) update the DB and the cache in lockstep.

**Envelope encryption** keeps app secrets out of plaintext DB storage. The master key (`QUILL_MASTER_KEY`) lives only in env; a DB compromise alone yields useless ciphertext. The cost: losing `QUILL_MASTER_KEY` means losing every app key — treat it as a root credential.

**Lifecycle**: `DELETE /admin/apps/:appId` sets `revoked: true` and drops the cache; the row stays for audit. Existing rooms/messages remain in the DB but their appId becomes unreachable for new auth.

`callbackUrl` is cached alongside the key (`AppRegistry.callbackUrlOf`) so `PushService` never hits Mongo on the send path. It is threaded through `applyToCache` by every caller that rewrites an entry — notably `rotate`, which would otherwise silently un-configure the callback on every key rotation.

### Id storage convention

**Every id-bearing field is stored as a `BSON ObjectId`, never as a string.** That includes `appId`, `roomId`, `userId`, `senderId`, `createdBy`, and attachment `fileId`. Mirrors urbancare_monolith's `@Field(targetType = FieldType.OBJECT_ID)` convention — 12 bytes on disk instead of 24-character hex strings, faster comparisons, and consistent typing across the stack.

Constraint this places on all Quill apps: **every identifier must be a 24-char hex ObjectId.** That includes the app's own appId (lives in env vars as a hex value, not a slug). urbancare's userIds already fit; a future app that wants UUIDs would need a per-app field-type config (not built).

At the API boundary everything is still strings — DTOs validate via `@IsMongoId()`, path params validate via `ObjectIdPipe`, WS handshake validates `appId` and `userId` as 24-char hex. Service `toRes()` mappers call `.toString()` to convert back. The result: clients always see hex strings, the database always stores ObjectIds.

**One documented exception**: the keys of `chat_messages.reactions` are hex *strings*, because BSON field names cannot be ObjectIds. That is the price of the map shape, and the map shape is what buys atomic per-user updates — see "Reactions" above. The keys are guard-validated as ObjectId hex before they are ever used as field names.

---

## API surface

### User-facing (signature auth via WS handshake / REST headers)

```
WebSocket: wss://quill.example.com/  (Socket.IO endpoint)
  Handshake auth: { appId, userId, signature }

REST (implemented today — signature headers X-Quill-App-Id / X-Quill-User-Id / X-Quill-Signature):
  GET    /rooms/{id}/messages?before=|after=&limit=   # history; one direction per call, both exclusive, max 100
  GET    /rooms/{id}/messages/around/{messageId}      # window centred on a message; ?limitBefore=25&limitAfter=25 (counts, max 50 each)
  GET    /rooms/{id}/messages/{messageId}             # one message, same MessageRes shape as history; 404 if in another room/tenant
  GET    /rooms/{id}/participants                     # roster + lastReadAt watermarks; participant-gated (read receipts / unread hydration)

REST (unauthenticated):
  GET    /health                                 # liveness probe
  GET    /config                                 # → { reactions: ["👍","❤️","😂","😮","😢","🙏"] }
                                                 #   static wire constants both clients must mirror, so
                                                 #   they cannot drift from server-side validation.
                                                 #   Nothing tenant-specific belongs here.

REST (sketched, NOT implemented — WS covers these today):
  GET    /rooms                                  # list a user's rooms
  POST   /rooms/{id}/messages                    # send over REST
  POST   /rooms/{id}/read                        # mark-read over REST
```

Default expectation: **user-facing REST is minimal or zero**. Frontend can do everything over Socket.IO (rooms list, history pagination, send, mark-read). REST is a fallback for cases where WS isn't connected (server-rendered initial state, missed-message backfill).

#### Windowed reads (`/messages/around/{messageId}`, `/messages/{messageId}`)

These exist for one job: **revealing a message the client hasn't loaded** — tapping a reply quote whose original is hours further up, or opening chat from a notification deep link.

```jsonc
// GET /rooms/{id}/messages/around/{messageId}?limitBefore=25&limitAfter=25
{
  "messages": [ /* MessageRes[], ASCENDING by createdAt, always includes the target */ ],
  "targetId": "68f2…7c",
  "hasMoreBefore": true,
  "hasMoreAfter": false
}
```

Four things clients must get right:

- **The params are counts, not cursors.** `limitBefore` / `limitAfter` deliberately do *not* reuse the names `before` / `after`, which on the history route mean ISO timestamps. Each defaults to 25 and clamps to 50, so a window is at most 101 rows.
- **Replace the loaded window wholesale; never merge.** Splicing a disjoint slice next to the live tail fabricates adjacency between messages that are far apart in time.
- **`hasMoreAfter` is the client's "detached" flag.** While detached, the view is not the live tail: drop incoming `message` events (they are durable server-side and will be read back), page forward with the existing `after=` endpoint, and show a "jump to latest" affordance that clears the state.
- **404** covers both "no such message" and "exists, but in another room or tenant" — the lookup is pinned to `(appId, roomId)`, so ids from elsewhere are simply invisible.

**These two routes are the only place the `(createdAt, _id)` tie-break is closed.** The shipped `before=` / `after=` cursors key on `createdAt` alone, so messages sharing a millisecond can be skipped or repeated at a page boundary. `findBeforeMessage` / `findAfterMessage` use the full tuple (`$or: [{createdAt: {$lt: at}}, {createdAt: at, _id: {$lt: id}}]`) because they anchor on a *message* rather than a timestamp. The history cursors were left alone on purpose: both shipped clients are built on their current semantics, and changing them buys nothing. Has-more is decided by fetching `limit + 1` and reporting whether the extra row came back, then dropping it. The index `{appId: 1, roomId: 1, createdAt: -1, _id: -1}` serves both; without the trailing `_id`, Mongo would sort every message in the room on each jump.

### Internal (private-key auth)

```
PUT    /internal/rooms/{id}                    { name? }   # idempotent upsert; {id} is the app's own roomId
GET    /internal/rooms/{id}/participants
POST   /internal/rooms/{id}/participants       { userIds: [...] }
DELETE /internal/rooms/{id}/participants/{userId}
DELETE /internal/rooms/{id}                    # soft delete
GET    /internal/rooms/{id}                    # admin read
PATCH  /internal/rooms/{id}/messages/{mid}     { content, actorId }   # edit (always self-service)
DELETE /internal/rooms/{id}/messages/{mid}?actorId=&allowAnySender=   # soft delete
```

Routes never put `appId` in the URL — it's always derived from the credential.

**The delete response echoes what the tombstone is about to drop**, so the calling app can release the resources the message referenced — Quill holds ids, never bytes:

```json
{ "success": true,
  "metadata":    { "media": [ { "fileId": "…", "kind": "image" } ] },
  "attachments": [ { "type": "audio", "fileId": "…", "mimeType": "audio/mp4", "durationMs": 7400 } ] }
```

`attachments` matters as much as `metadata`: **voice notes ride `attachments` (`type: 'audio'`) and appear nowhere in `metadata`**, so an app that only reads `metadata.media[].fileId` leaks their files permanently. urbancare uncommits the union of both. Both keys are absent when re-deleting an already-tombstoned message (the op is idempotent and there is nothing left to release).

---

## WebSocket protocol (Socket.IO events)

### Client → server

```
send         { roomId, content, attachments?, metadata?, clientTempId } → ack: { messageId, createdAt }
typing       { roomId, isTyping: boolean }
read         { roomId, upTo: <ISO8601 timestamp> } → updates participant lastReadAt
subscribe    { roomId } → joins Socket.IO room "room:{appId}:{roomId}", server checks participation
unsubscribe  { roomId }
react        { roomId, messageId, emoji } → ack: { ok:true, emoji: string|null, reactions:[...] }
                                                  | { ok:false, reason, message }
```

`react` is the **only user-authenticated message mutation**. Edit and delete go through `/internal` because the calling app owns their policy (the manager delete override); a reaction's only policy is "is a participant of this room", which Quill already enforces — so routing it through the monolith would add a network hop to a tap-latency gesture for no authorization gain.

Toggle semantics, one reaction per user per message (WhatsApp-style): a *different* emoji replaces the caller's previous one, the *same* emoji removes it. There is no separate "unreact" request — the ack's `emoji` (the value, or `null`) says which happened. `emoji` must be in the canonical set or the ack is `{ ok:false, reason:'INVALID_REACTION' }`.

Like `subscribe`, `react` **resolves its ack on failure instead of throwing**. This is load-bearing, not stylistic: Nest does not apply global HTTP exception filters to gateways (`ExceptionFiltersContext.getGlobalMetadata()` returns `[]`), so a thrown `ApiException` reaches `BaseWsExceptionFilter.handleUnknownError`, which flattens it to a generic `{status:'error', message:'Internal server error'}` on the `exception` channel **and never resolves the ack** — the client just times out with no error key. `reason` carries an `ExcKey` so clients share one error map with REST. (`send` still throws, so a rejected send never resolves its ack.)

The server validates that the connecting userId is a participant of any room they try to subscribe to. Subscriptions are not persistent — they're per-connection.

### Server → client

```
message           { roomId, message: {...} }
message_update    { roomId, message: {...} }        # full message — edit + async link-preview hydration
message_deleted   { roomId, messageId }
message_reaction  { roomId, messageId, userId, emoji: string | null }
typing            { roomId, userId, isTyping }
read              { roomId, userId, lastReadAt }
```

**Implemented today:** all of the above (see `ws-events.ts` — the source of truth the frontend copies). The following are **specified but NOT yet emitted** by `chat.gateway.ts` — do not build the frontend against them until they ship:

```
participant_add    { roomId, userId }     # NOT IMPLEMENTED — see backlog quill-5
participant_remove { roomId, userId }     # NOT IMPLEMENTED — see backlog quill-5
```

`message_reaction` is a **delta, not a snapshot** — deliberately, and it is only safe to be one because the model is one-reaction-per-user: `{userId, emoji}` is a *complete* statement of that user's state on that message, so applying it is idempotent and two different users' events commute in any arrival order. `emoji: null` means the user cleared theirs. A full snapshot would instead be O(participants) bytes on every tap in an apartment-wide room, and two concurrent snapshots could arrive out of order and silently lose a reaction. The aggregated per-emoji buckets live on `MessageRes.reactions` (history + `message_update`), so a client scrolling back sees reaction state without a second round trip.

### Acks and retries

- `send` returns ack `{ messageId, createdAt }`. Client uses `clientTempId` to reconcile optimistic UI.
- Default Socket.IO ack timeout: 10s. Client retries on timeout. (NOTE: server-side dedup on `clientTempId` is not yet implemented — see backlog quill-3; a retry currently creates a duplicate row.)
- On reconnect: client requests `GET /rooms/{id}/messages?after=<createdAt of last received message>` to backfill forward (oldest-first). Scroll-up uses `?before=<createdAt of oldest loaded>` (newest-first). Both bounds exclusive; pass only one per call.

---

## Monolith integration

The urbancare monolith's `chat` module calls `/internal/**` through `commons/quill/QuillGatewayApi`, with the app key as the bearer. It creates one room per apartment (the apartment id is the `roomId`), adds and removes participants as residents join and leave, and edits and deletes messages. It also mints each user's signature at `GET /api/chat/session` and receives the notify callback below. `../CLAUDE.md` maps every consumer: urbancare's monolith, web and mobile, and Basement.

**Quill doesn't mirror user profiles**, so the monolith sends it no user-created or user-updated events. Clients resolve sender names from the app (urbancare: `/api/apartment/{id}/members`).

### Push notifications — the notify callback (BUILT)

`src/push/push.service.ts`. Quill's **only outbound call to a calling app**. It hands over each sent message; the app decides who (if anyone) gets a notification row and a push. The monolith already owns Firebase Admin / APNs, so Quill stays out of it entirely.

```
POST {chat_apps.callbackUrl}
  Content-Type:      application/json
  X-Quill-App-Id:    <appId hex>
  X-Quill-Signature: <hex HMAC-SHA256(rawBody, appPrivateKey)>

{ "appId":     "68e0…a1",
  "roomId":    "69da5643ed2da949bc463b0c",
  "messageId": "68f2…7c",
  "senderId":  "68c9…04",
  "content":   "hey @everyone the water is off",
  "createdAt": "2026-09-06T11:22:33.444Z",
  "metadata":  { "mentions": [], "media": [], "replyTo": {} } }
```

`metadata` is relayed **verbatim and uninterpreted** — that is the whole point, and it is what keeps Quill ignorant of what a mention means.

**Auth** is `signBody(rawBody, appPrivateKey)` in `src/auth/signature.ts` — the reverse direction of `signUserId`, same per-app secret, no new key material. Body-only signing, no timestamp and no nonce, matching Quill's no-expiry signature philosophy; the payload carries a `messageId` a receiver can dedupe on. Two rules, both easy to get wrong: Quill `JSON.stringify`s **once** and signs and sends that exact string, and **the receiver must verify over the raw request bytes** — parse *after* verifying, never re-serialize and re-sign.

**Where it fires**: `ChatGateway.onSend`, after the room emit, as `void this.push.notify(...)` — never awaited, so it can never touch ack latency. Not in `MessageService.send`, which future REST sends reuse and which owns no broadcast: the callback belongs with the delivery path and must not fire for a send that never reached the room.

**Selection rule — Quill filters nothing.** No recipient selection, no online-skip, no throttle. Quill *cannot* select correctly, since recipients are a function of `metadata.mentions`, which only the app understands. And skipping a user because one socket happens to be open would silently drop a **durable** notification row for anyone sitting on a stale background tab. Sending everything and letting the app be the policy decision point is the cheaper mistake. `ConnectionRegistry.hasActive` is deliberately not consulted.

**Delivery is best-effort by design**: one attempt with a 5s timeout, one retry after 1s, then a `logger.warn` carrying the `messageId` and it's gone. No queue, no persistence, no backoff ladder. The message itself is already durable in Mongo and readable over history, so a dropped callback costs a notification, never a message. `notify` never throws — it is called un-awaited, where an escaping rejection would become an unhandled promise rejection.

**Off by default.** No `callbackUrl` on the `chat_apps` row means no callback is ever fired. That is the intended off state, not a misconfiguration. Configure it per app:

```bash
curl -X PATCH http://localhost:8086/admin/apps/$CHAT_APP_ID \
  -H "Authorization: Bearer $QUILL_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"callbackUrl":"http://localhost:8085/public/chat/quill/notify"}'
```

The trade being accepted: Quill now makes one outbound HTTP call per chat message. Deliberate — it is the price of keeping the "Quill never interprets metadata" invariant intact, and it is fire-and-forget off the ack path.

---

## Frontend features (in calling apps, not in Quill)

Quill ships a backend; each consuming app builds its own chat UI, including the composer's emoji picker and voice recording. Urbancare's clients are `urbancare_front/src/hooks/chat/` (web) and `urbancare_mobile/lib/features/chat/` (Flutter); `../CLAUDE.md` maps them. Link previews are the split case: Quill fetches them server-side (`src/message/link-preview.service.ts`, with SSRF guards) and clients only render them.

---

## Project structure (Quill itself)

```
quill_backend/
├── .github/workflows/deploy.yml   # build and ship on a push to dev / prod
├── Dockerfile                     # does not build, see "Tech stack"
├── scripts/                       # smoke tests and one-off DB scripts (never against prod)
└── src/
    ├── main.ts, app.module.ts
    ├── admin/          # /admin/**: app lifecycle and the read-only stats
    ├── auth/           # AppRegistry (chat_apps + in-memory cache), KeyVault, signatures, guards
    ├── room/           # /internal/rooms, chat_rooms
    ├── participant/    # /internal participants, the user-facing roster, chat_participants
    ├── message/        # history, /internal edit and delete, reactions, link previews, chat_messages
    ├── ws/             # chat.gateway.ts, ws-events.ts (the wire types clients copy),
    │                   #   ConnectionRegistry, RoomBroadcaster (HTTP code → Socket.IO rooms)
    ├── push/           # the signed notify POST to an app's callbackUrl
    └── common/         # config, exceptions, pipes, transformers, utils, /health, /config
```

### Naming conventions

Follow Nest's standard `kebab-case` for filenames, `PascalCase` for classes. **Modules by domain** (room, participant, message, ws, auth) — not by role like the monolith. NestJS doesn't have urbancare_monolith's `{Module}{Role}Service.kt` convention; module-per-domain is the Nest idiom.

The `room/`, `participant/`, `message/` boundary is intentional — although they share a "chat" concept, they have distinct lifecycles (rooms created independently, participants added/removed independently, messages constantly flowing). Co-locating them under `chat/` is fine if it grows unwieldy; start modular.

---

## Known gaps & hardening backlog

Findings from a TalkJS-vs-Quill architecture review (2026-05). Tackle gradually — ordered by priority. Each item names the real problem, the concrete fix (corrected against the actual code), and the files. Items marked **rejected** were considered and deliberately declined; **skip** items are recorded so the omission is a decision, not an oversight.

> Context on the verdict: Quill's big bets are sound — it copied the parts of TalkJS that scale (`lastReadAt` watermark over per-message `readBy`; caller-supplied room IDs; no profile storage; notifications delegated to the app via callback) and dropped the parts that don't. The gaps below are mostly correctness/security seams in the message-delivery path, plus doc-vs-code drift that would inject bugs into the frontend build.

### Now: message-delivery correctness and security

- [ ] **Reject empty messages.** `content` is `@IsString() @MaxLength(4000)` with no minimum and the schema defaults it to `''`, so `{content:''}` with no attachments persists a junk row and broadcasts an empty bubble to the whole apartment. Fix in the single choke point both WS and REST funnel through — `MessageService.send()` (`src/message/message.service.ts`): trim `content`, reject when trimmed length is 0 **AND** no attachments (throw `ApiException(ExcKey.EMPTY_MESSAGE, …, 400)`), and persist the trimmed value. Do **not** put `@MinLength(1)` on `content` alone — it would wrongly reject valid attachment-only messages. (`message.dto.ts`, `ws/ws-events.ts` may carry an optional fast-fail validator, but the service is the source of truth.)
- [ ] **Force-unsubscribe removed users + emit roster events.** `onSubscribe` checks participation only at subscribe-time; `ParticipantService.remove()` deletes the row but never kicks the socket, so a removed resident keeps receiving live broadcasts until they disconnect (authorization seam). In `remove()`, after the DB delete, loop **every** socket from `ConnectionRegistry.socketsFor(appId,userId)` (multiple tabs/devices) and `socket.leave(roomChannel(appId,roomId))` — this is the load-bearing fix and must run unconditionally. Then emit the spec'd `participant_add`/`participant_remove` to the room channel. **Wiring:** publish via the existing leaf `RoomBroadcaster` (`src/ws/room-broadcaster.service.ts`; it only emits today, so it also needs a method that makes sockets leave a room) — do **not** inject the Socket.IO `Server` into `ParticipantService` (`WsModule` already imports `ParticipantModule`; inverting it risks a circular dep). Single-instance only; `socket.leave` is process-local — revisit with the deferred Redis adapter.

### Soon

- [ ] **Dedup sends on `clientTempId`.** CLAUDE.md tells clients to retry on the 10s ack timeout, but nothing dedups → a write that lands after timeout creates a duplicate broadcast. `clientTempId` is echoed for optimistic UI but never persisted. Make `(appId, roomId, senderId, clientTempId)` an idempotency key: a **partial** unique index (`partialFilterExpression: { clientTempId: { $exists: true } }` — not sparse, and **no TTL** — a Mongo TTL deletes the whole message doc), plumb `clientTempId` through `send()` + `repo.create()`, then catch `isDuplicateKeyError` (helper in `common/utils/mongo-errors.ts`) and re-query to return the original. Sends that omit `clientTempId` are excluded from the index and behave as today.

### Later — cheap internal hardening

- [ ] **`room.upsert` race → typed exception.** `RoomRepository.upsert` (`src/room/room.repository.ts`) throws a raw `Error('…disappeared after upsert')` if a DELETE races it, surfacing to the monolith Feign caller as an opaque 500 `UNHANDLED`. Add `ExcKey.CONFLICT` and throw `ApiException(ExcKey.CONFLICT, …, 409)` — **not** `ROOM_NOT_FOUND`/404 (the upsert *succeeded*, then raced). Skip the "retry once" — the path is effectively unreachable in the apartment-room-creation flow.
- [ ] **Format-validate the signature header to 64 hex** before comparison, for input-validation consistency with the appId/userId ObjectId checks (lets you drop the `try/catch` around `Buffer.from` in `signature.ts`). Add a shared `SIGNATURE_REGEX = /^[0-9a-f]{64}$/` next to `OBJECT_ID_REGEX`; reject in `SignatureGuard` + `verifyWsHandshake`. Note: frame this as validation hygiene, **not** as closing a timing oracle — the length compare leaks only "is it 64 chars," which the attacker already knows; the real compare is already `timingSafeEqual`. Handshake rate-limiting stays deferred (open question 2, rate limits).
- [ ] **Index `chat_rooms` on `(appId, deleted)`** (`room.schema.ts`, same explicit style as `MessageSchema.index`). Point lookups are fine today; this is forward-looking for a future "list active rooms for app" query. (No participant index needed — `findByRoom(appId,roomId)` is already served as a prefix of the unique `(appId,roomId,userId)` index.)

### Rejected (considered, declined)

- **Pluggable `verifyCredential` seam for future JWT** — YAGNI. Only two call sites (`signature.guard.ts`, `ws-session.guard.ts`), already adjacent; the client contract lives in the monolith + frontend, which a Quill-internal seam never touches. If JWT is ever needed it's a ~4-line local refactor then. (Non-expiring HMAC is a deliberate, documented choice — see "Signature format".)
- **Add a per-participant `notify`/mute column now, defer the UI** — on Mongo an optional field with a default applies on read with zero backfill/downtime, so there's no migration cost to pre-empt. Adding it ahead of its only consumer (`PushService`) is a speculative dead field. Add `notify` *in the same change* that builds the push selection rule that reads it. **Still rejected now that `PushService` exists**: it performs no selection at all (see "Push notifications"), so a mute column here would have no reader. Mute belongs to whichever app owns the notification policy.

### Skip (correct anti-goals; revisit only if a second consuming app demands them)

Per-message `readBy` (TalkJS's own ~≤300-participant cap is the evidence this is the wrong call for apartment-wide rooms), threaded replies, message search, presence service. Nothing in the schema paints these into a corner: `replyToId` is still reserved as a v2 field, and presence is derivable from `ConnectionRegistry`.

#### Limits on message reactions

Reactions are in Quill, unlike the composer's emoji picker, because a reaction is a per-user mutation of an *existing* message. That is server state: no frontend can produce it, and `metadata` can't carry it because it is written once at insert. The limits around the feature:

- **No threaded replies. Quill is not a Slack/Discord.** The clients' reply feature is *quote-reply*: a single denormalized reference carried in the app-owned `metadata` bag, fixed at send time, rendered inline above the bubble. It needs no Quill change: there is no sub-conversation, no thread view, no reply count, no `replyToId` on the schema. A real thread view would need this anti-goal reversed explicitly.
- **No arbitrary emoji for reactions.** The set is a fixed, server-validated six (`👍 ❤️ 😂 😮 😢 🙏`, `src/message/reactions.ts`). That keeps the feature cheap: no picker dependency on either client, no grapheme-safe validation problem server-side (skin-tone modifiers and ZWJ sequences are simply rejected), and a bounded per-message bucket count.
- **No per-message `readBy`.** It looks like reactions (a per-user field on a message), but `readBy` grows to *every* participant on *every* message, whereas reactions are opt-in, rare, and one entry per reacting user. The `lastReadAt` watermark stays.

See "Reactions" under the data model and the WebSocket protocol section for the shipped shape.

---

## Open questions / deferred decisions

1. **Reconcile job**: nightly cron that walks each app's intended membership (queried via app callback) vs Quill's actual participants and fixes drift. Defer until first drift bug surfaces.
2. **Rate limits**: per-user message rate cap to mitigate spam/abuse. Defer until needed; trivial to add as a Nest interceptor.
3. **Logging / audit**: should Quill maintain its own audit trail of room/participant changes? Probably yes: a single audit collection (`chat_audit_events`) keyed by `(appId, ...)`. Defer.
4. **Schema migrations**: how do we version Mongoose schemas without downtime? Nest's `OnModuleInit` script approach is fine for v1. Revisit at v2.

---

## Anti-goals

- Quill is not a TalkJS clone in features. No Inbox UI, no built-in widgets, no email-fallback notifications.
- Quill is not a Slack/Discord. No threads, no channels-of-channels, no workspace concept. Apps that need that can model it on top of plain rooms.
- Quill is not a presence service. Online/offline is derived from connection state (`connection-registry`), not a long-lived field. Apps that need rich presence can build on it.
- Quill does not store files. File storage is the calling app's job; Quill stores `fileId` references and trusts the app to resolve them.
- Quill does not validate file types or sizes. The calling app does that at upload time.
