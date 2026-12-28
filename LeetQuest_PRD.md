# LeetQuest
## Product Requirements Document

| Field | Value |
| --- | --- |
| Version | 0.1 |
| Status | Draft for review |
| Date | December 28, 2026 |
| Product | Responsive web application |
| Release | MVP / private beta |
| Working tagline | Every solution is a step forward. |

## 1. Executive summary

LeetQuest is a fantasy adventure game powered by coding practice on LeetCode. Players link their public coding profiles, choose an avatar and join private races with friends. Each eligible accepted problem earns movement points weighted by difficulty. Their characters travel along a shared illustrated route toward a finish line. The first player to reach the destination wins; if nobody finishes before the deadline, standings determine the result.

LeetQuest is not a replacement for LeetCode. Players solve problems on the existing platform while LeetQuest provides the social, visual and motivational layer. The initial release prioritizes a delightful race experience and reliable scoring over a wide selection of worlds or complex gameplay.

### Product goals

- Make independent coding practice more engaging and make progress tangible.
- Enable friendly, asynchronous competition without requiring participants to be online together.
- Reward problem-solving effort across difficulties while retaining accessible options for beginners.
- Track eligible activity automatically, transparently and without collecting LeetCode passwords or session cookies.
- Build a foundation that can support more maps, quests and cooperative modes later.

### Non-goals

- Rebuilding LeetCode's editor, question content, execution environment or judging system.
- Official OAuth integration with LeetCode unless a supported authorization mechanism becomes available.
- Combat, real-time avatar steering, complex physics or large public multiplayer worlds.
- Public matchmaking, paid features, prizes, or a browser extension in the MVP.
- Guaranteeing independent authorship of every accepted solution; public submission data cannot prove this.

## 2. Users and use cases

| User | Need | Core use case |
| --- | --- | --- |
| Coding student | Make practice more enjoyable and see improvement | Join a short race with classmates and see progress after solving problems |
| Interview candidate | Practice consistently around other responsibilities | Join a week-long asynchronous race with friends |
| Race organizer | Create a shared challenge with transparent rules | Select target distance and time limit, invite friends, start race |
| Returning player | Revisit accomplishments and start another adventure | View the results and create a rematch |

Launch audience: a small, invite-only beta with people who already use LeetCode. Public profile discovery, direct messaging and open matchmaking are out of scope. Players use display names and avatars; participation and activity are visible only to members of the relevant race.

## 3. Product principles

1. Game first: the map and characters are the centerpiece, not a dashboard of charts.
2. Practice on LeetCode: launch eligible problems there and return automatically or manually to see progress.
3. Fair and explainable scoring: identical rules for each participant, with a visible event history.
4. Asynchronous by design: no need to remain online; missed sessions are not penalized.
5. Respect user choice: private races, optional participation, no punitive streak mechanics or pressure to practice for excessive periods.
6. Graceful degradation: temporary integration failures must not erase progress or silently produce an unfair winner.

## 4. Core experience and flows

### 4.1 Onboarding

1. Create or sign in to a LeetQuest account.
2. Choose a display name and one of four cosmetic avatars.
3. Enter a LeetCode username, inspect the retrieved profile and confirm the intended association.
4. Complete ownership verification using a supported method. A temporary profile-field challenge is a candidate only if that field can legally and reliably be read; this is a discovery-stage dependency.
5. Review scoring and privacy information. Enter the dashboard.
6. Create a private race or join via a shareable invitation.

If the username is invalid, private, unavailable, or not verified, users receive an actionable status. They may explore the demo but may not enter a scored real-data race. No LeetCode credentials or cookies are requested. One verified LeetCode username may be associated with one active LeetQuest account at a time.

### 4.2 Host flow

Dashboard → Create race → Choose settings → Lobby → Share invite → Start when at least two eligible players are ready → Live race → Results → Rematch.

### 4.3 Participant flow

Invitation → Sign in → Link and verify profile (if needed) → View fixed rules → Select avatar → Join and mark ready → Solve on LeetCode → Sync → Observe animation and standings → View results.

Players can leave before or during a race without losing unrelated account data. A participant who leaves an active race is marked withdrawn, stops earning race points and is excluded from winner determination. Historical race records remain accessible to authorized participants subject to privacy controls.

### 4.4 Core gameplay loop

Choose a problem → solve on LeetCode → accepted submission becomes visible to the integration → backend verifies eligibility and awards movement → character animates along route → reach checkpoint or finish → view progress.

## 5. Game design

### 5.1 Initial world

**The Enchanted Forest:** an original 2D pixel-art woodland with a winding path, a bridge, crystal cavern, ancient grove and hidden castle. Four selectable character styles: Knight, Mage, Ranger and Explorer. Classes have no gameplay advantage.

| Checkpoint | Route completion |
| --- | ---: |
| Adventurer's Camp | 0% |
| Whispering Bridge | 25% |
| Crystal Cavern | 50% |
| Ancient Grove | 75% |
| Hidden Castle | 100% |

Checkpoint thresholds are percentages of the selected race distance; the map configuration is reusable. The frontend maps movement to distance along path segments and animates the avatar between positions. Overlapping avatars are visually offset with accessible name labels. The MVP has decorative checkpoint celebrations, not gated encounters or rewards that affect scoring.

All shipped art must be original, user-owned or appropriately licensed. No external game screenshots or recognizable third-party assets are required.

### 5.2 Scoring

| Problem difficulty | Movement points (MP) |
| --- | ---: |
| Easy | 10 |
| Medium | 25 |
| Hard | 50 |

MP is specific to a race and starts at zero for every participant. A Hard problem is worth five Easy or two Medium problems. These weights are the proposed initial balance; evaluate with beta users and version any changes for future races.

Example: 2 Easy + 3 Medium + 1 Hard = 145 MP, or 58% of a 250 MP race. Avatar location is capped at 100%; actual accepted awards are retained for audit and results.

### 5.3 Eligibility and duplicates

For an event to award points, all conditions must hold:

- The participant is an eligible, verified race member who has not withdrawn.
- The source reports an accepted submission with a trustworthy problem identifier and timestamp.
- The source timestamp is at or after the race start and strictly before its deadline.
- The problem meets the race's permitted difficulty settings.
- The participant has not already received credit for that problem in the same race.
- The race has not been finalized; the submission is within the applicable scoring window.

Previously solved problems may be re-solved once in each new race. This is an intentional review-friendly rule, not a claim that the integration can reliably distinguish lifetime first solves. Multiple accepted submissions for the same problem, changes in programming language, repeated polling and sync retries do not create extra points. Failed attempts do not count. Daily challenges use normal difficulty weights. Unknown difficulty or ambiguous identity remains pending until reliably resolved; never guess.

Use the earliest eligible accepted submission per participant/problem. If an earlier instance is discovered later, recompute the chronological event sequence and provisional finishing time without adding duplicate points.

### 5.4 Race configuration

| Setting | MVP choice |
| --- | --- |
| Visibility | Invite-only |
| Map | Enchanted Forest |
| Players | 2–8 (default cap: 4) |
| Distance | 100, 250, 500 MP (default: 250) |
| Duration | 3, 7, 14, 30 days (default: 7) |
| Difficulty filter | All, Easy + Medium, Medium + Hard |
| Start | Host initiates once minimum participants are verified and ready |
| Concurrency | One active ranked race per user; multiple completed races and waiting lobbies permitted |

The one-active-race restriction simplifies scoring and clarifies which race receives a submission. A host cannot change rules after the race starts. No late joins after start. Race names accept 1–60 characters and are validated. Invite tokens are random, unguessable, revocable and valid only until race start or expiration. Users may leave or decline without penalty.

### 5.5 Ending a race and resolving ties

A race has a fixed UTC start timestamp and deadline displayed in the viewer's local time.

- First-to-finish: determine each participant's earliest accepted timestamp at which cumulative eligible MP reaches the target. The earliest such completion is the provisional winner.
- Deadline: if nobody reaches the target, compare eligible MP as of the deadline. Highest score wins; equal scores share the placement. If all eligible participants score zero, declare no winner.
- Exact equal finish timestamps: shared victory rather than relying on network latency or arbitrary user IDs.
- When a provisional finisher appears, the race enters settling mode. Only events accepted by the provisional finish timestamp are considered for determining the winner; a late-discovered earlier finish can move that cutoff earlier.
- Allow a provisional reconciliation window (proposed: 15 minutes after detecting a finish or reaching the deadline), plus a final sync of every remaining participant. Finalize only when the integration reports a satisfactory sync for the relevant period. If the source is unavailable or completeness is doubtful, show "Awaiting verification" rather than asserting a winner.
- If adequate data cannot be recovered within 24 hours of entering settling, mark the race unresolved and offer a rematch. Never infer a missing competitive result from lifetime totals.
- If fewer than two players remain during an active race, end it as canceled (no competitive winner).

Results include final standings, points earned, distinct problems by difficulty, completion status and a rematch control. Finalized results are immutable during normal operation; exceptional corrections require an auditable support process.

### 5.6 Race state machine

| State | Allowed transitions |
| --- | --- |
| Lobby | Active, Canceled |
| Active | Settling, Canceled |
| Settling | Completed, Unresolved, Canceled |
| Completed / Unresolved / Canceled | Terminal; users may create a new race |

A sync status is separate from race state: current, pending, delayed, or unavailable. Refreshing a browser, reconnecting or restarting the backend must not reset score or start time.

## 6. MVP functional requirements

P0 = mandatory for private beta; P1 = desirable polish if capacity permits.

| ID | Priority | Requirement | Acceptance criteria |
| --- | --- | --- | --- |
| FR-01 | P0 | Account registration and authentication | Users can securely sign in and out, manage a display name and access only their own account settings. |
| FR-02 | P0 | Profile linking | Valid profile data can be retrieved; invalid or inaccessible usernames show clear errors; scored races require verified ownership and unique association. |
| FR-03 | P0 | Avatar selection | Four visual options are selectable and persisted; participants see one another's avatars; selection affects no score. |
| FR-04 | P0 | Dashboard | Shows link status, active race if any, create/join controls, recent ended races and last successful sync. |
| FR-05 | P0 | Race creation | A host can configure supported distance, duration, capacity and difficulty filter. Invalid values are rejected server-side. |
| FR-06 | P0 | Private invitations | A valid invite grants access to a waiting lobby; expired, revoked, full or started rooms reject new joins. |
| FR-07 | P0 | Lobby and readiness | Membership, capacity, rules and readiness are visible. Only host can start; at least two verified ready participants required. |
| FR-08 | P0 | Race timing and lifecycle | Start sets one authoritative timestamp, freezes rules and moves every eligible participant to zero points. State persists across reloads. |
| FR-09 | P0 | Submission synchronization | An approved data source imports recent accepted events for active players, records source timestamps and exposes last-sync state. |
| FR-10 | P0 | Scoring | Easy/Medium/Hard awards 10/25/50 MP once per eligible problem per race. Duplicate/concurrent requests cannot double-award. |
| FR-11 | P0 | Map and avatar movement | One illustrated forest route renders all participants, checkpoint labels, positions and a finish line; valid points visibly advance avatars; restored state renders accurately. |
| FR-12 | P0 | Standings and activity | Standings reflect authoritative state; recent awards show display name, difficulty and MP. Reconnect fetches a fresh snapshot. |
| FR-13 | P0 | Race completion | Timestamp-based finalization, deadline standings, ties, settling, cancellation and unresolved outcomes follow section 5.5. |
| FR-14 | P0 | Results and rematch | Participants see final outcome, difficulty breakdown and results summary; rematch creates a fresh lobby and zeroed scores. |
| FR-15 | P0 | Error recovery | Integration failure does not silently award zero or erase events; retry/backoff and manual refresh are rate-limited; uncertainty is displayed. |
| FR-16 | P0 | Privacy and participation controls | Users can revoke link, leave a race, report an issue and request deletion. Non-members cannot read private race data or join without authorization. |
| FR-17 | P1 | Animation polish | Checkpoints celebrate once, movement transitions are smooth and reduced-motion users get equivalent static feedback. |
| FR-18 | P1 | Shareable results | Users may voluntarily export a results card containing only appropriate display names/avatars and scores; no LeetCode identifiers unless authorized. |

Basic reduced-motion support is mandatory even if elaborate animations are deferred.

## 7. Interface specification

| Screen | Required information and actions |
| --- | --- |
| Landing / sign-in | Product explanation, how it works, sign-up/sign-in, disclosure that this is an independent tool |
| Onboarding / profile | Display name, avatar, link and verification status, error/retry, privacy and disconnect control |
| Dashboard | Current race or empty state, create/join actions, prior results, sync status |
| Create race | Settings, constraints, scoring summary, confirmation |
| Lobby | Participants, readiness, locked-at-start rules, invite controls, start/leave |
| Live adventure | Large map, labeled avatars, checkpoint route, progress/standings, time remaining, last sync, event feed, link to LeetCode, leave |
| Results | Provisional or final status, winner/tie/no-winner explanation, standings, problem breakdown, rematch |

Desktop: map is the dominant panel; standings and feed sit alongside or beneath it. Mobile: map first, then standings and feed. Status and progress must never depend solely on color. Keyboard operation, readable contrast, responsive layout, screen-reader labels, and reduced-motion preference must be supported.

Required UI states: loading, empty, ready, active, pending verification, delayed sync, participant withdrawn, race settling, completed, canceled, unresolved and recoverable error. Avoid animations that imply official credit before a server-confirmed award exists.

## 8. Data and integration strategy

### 8.1 Candidate integration

Source: [alfa-leetcode-api GitHub repository](https://github.com/alfaarghya/alfa-leetcode-api) and its [README](https://github.com/alfaarghya/alfa-leetcode-api/blob/main/README.md).

| Documented route | Intended role |
| --- | --- |
| /:username/profile | Retrieve public profile information |
| /:username/acSubmission | Observe recent accepted submissions |
| /:username/solved | Display aggregate statistics / flag discrepancies; not proof of an individual race event |
| /select?titleSlug=... | Validate problem difficulty and metadata if absent from submission |
| /problems | Potential later use for curated quests |

The repository describes an unofficial community wrapper with rate limits and a limited recent-accepted window (20 by default, configurable in the documented request). Its documentation was reviewed previously, but no live integration test was conducted for this PRD. Actual maximum history, timestamps, stable IDs, difficulty data, privacy behavior and availability must be tested. A larger requested limit may not mean complete historical access. No full-history claims are made.

Before real-data deployment, confirm the permitted uses, request rates and privacy implications under [LeetCode's terms](https://leetcode.com/terms/) and the wrapper's license. Self-hosting the wrapper does not remove upstream restrictions. Use only authorized, permitted data; do not collect credentials or bypass access controls.

### 8.2 Integration feasibility gate (before real-data multiplayer)

- Demonstrate retrieval for available public profiles and handle inaccessible profiles without exposing unnecessary data.
- Determine whether ownership can be verified with a supported, privacy-respecting mechanism.
- Observe accepted, rejected and repeated submissions using permitted test accounts.
- Confirm stable problem identifiers, trustworthy timestamps, timestamp granularity, ordering and reliable difficulty metadata.
- Measure normal visibility delays and test the bounded history window; detect potentially missed activity.
- Verify request budget, rate-limit handling, backoff, stale responses and realistic outage scenarios.
- Demonstrate server-side replay-safe award processing and reconciliation, including out-of-order events.
- Decide whether real-data competition meets the reliability threshold before offering it publicly.

If a necessary gate fails, release only a clearly labeled simulation or defer the affected real-data feature. An extension is a possible future integration path only if permitted and independently verifiable; it is not assumed to fix missing history or ownership.

### 8.3 Synchronization behavior

Use a backend source adapter so the game engine is independent of the provider. Poll active linked players at a configurable interval (initial target: five minutes, subject to the measured API budget). Cache problem metadata and avoid duplicate upstream calls per username. Manual sync uses the same server-side limits and cannot award points directly.

Normalize each source event into a verified linked account, stable problem identifier, acceptance timestamp, difficulty and source reference when available. Record ingestion time separately. Insert scoring events transactionally, enforce uniqueness at the database layer, and publish a state change after a successful commit. Recalculate from the eligible event ledger when delayed data changes ordering. Do not use the time at which the browser saw an event to decide who won.

When the source window is exhausted, records are missing, or synchronization is stale, flag possible incomplete coverage for reconciliation. The recent feed alone cannot mathematically prove that every eligible event was observed. The product should explicitly disclose that its results depend on observable source data.

## 9. Technical direction (proposal, not a locked design)

| Layer | Proposed approach |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Visual gameplay | React-rendered illustrated map with path interpolation; Phaser only if needed later |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL + Prisma |
| Authentication | Managed authentication such as Supabase Auth or equivalent, selected during technical design |
| Synchronization | Scheduled background worker, persistent job state and retries |
| Live updates | Socket.IO or equivalent; HTTP snapshot on reconnect |
| Testing | Unit, integration and end-to-end coverage |
| Deployment | HTTPS hosted frontend, API, worker and managed database |

Server is authoritative for membership, timestamps, eligibility, scores and winners. Clients render state and request allowed actions, not trusted scoring inputs. Avoid unnecessary microservices in the MVP; a modular application and worker are sufficient.

### Logical data entities

| Entity | Key information |
| --- | --- |
| User | ID, display name, auth subject, avatar selection |
| LeetCodeProfile | User ID, canonical username, verification state, last sync |
| World | ID, art asset, route and checkpoint configuration |
| Race | Host ID, world ID, rules version, distance, duration, timestamps, status, result |
| RaceParticipant | Race ID, user ID, linked identity snapshot, readiness, joined/withdrawn time, cached MP |
| Submission | Linked identity, problem identifier, acceptance timestamp, normalized source metadata |
| RaceEvent | Race and participant IDs, source submission, problem identifier, awarded MP, event timestamp |
| RaceInvite | Race ID, token hash, validity/revocation state |

Constraints: unique participant per race; unique verified canonical username; unique award per (race, participant, problem). Guard one-active-race membership transactionally. Keep an auditable event ledger; cached totals are derived data. Avoid retaining source code or unrelated profile data.

## 10. Non-functional requirements

| ID | Category | MVP target |
| --- | --- | --- |
| NFR-01 | Integrity | Zero duplicate awards in replay and concurrent scoring tests; server state reproducible from eligible events. |
| NFR-02 | Freshness | Under normal measured provider conditions, target 95% of observable accepted submissions reflected within 10 minutes. Show stale status for delayed sync. |
| NFR-03 | Responsiveness | Map and room controls usable on common desktop and mobile widths; target committed event broadcast within 2 seconds under beta load. |
| NFR-04 | Capacity | Initial validation target: 100 registered users, 20 concurrent rooms, up to 8 participants each; adjust provider request budget before increasing load. |
| NFR-05 | Security | HTTPS, managed password/session handling, authorization on every room action and event subscription, input validation, rate limiting and secure invitation tokens. |
| NFR-06 | Privacy | Explicit opt-in for linked public data, minimal collection, private rooms, revocation/deletion controls and no password/cookie collection. |
| NFR-07 | Accessibility | Keyboard-accessible controls, text alternatives and labels, readable contrast, non-color status cues and reduced motion. |
| NFR-08 | Availability / recovery | Recover persisted membership, score and race state after process restart; backoff for source outages; operational alerts for sync errors. |
| NFR-09 | Maintainability | Typed integration adapter, versioned scoring rules and map config, automated migrations and test fixtures. |
| NFR-10 | Observability | Record sync failures/latency, stale rooms, event processing errors and finalization status without logging secrets or unnecessary personal data. |

Numbers are beta validation targets, not existing measurements or SLAs.

## 11. Acceptance and edge-case test matrix

| Case | Expected result |
| --- | --- |
| New Easy, Medium, Hard accepted during active race | +10, +25, +50 respectively; exactly 85 total |
| Same accepted event replayed ten times | One award only |
| Two accepted submissions for same problem with different languages | One award per participant/race |
| Previously solved problem re-solved within race | Counts once in this race |
| Failed attempt followed by acceptance | Only accepted event counts |
| Acceptance exactly at start | Eligible if all other conditions hold |
| Acceptance before start or exactly at deadline | Ineligible |
| Problem fails selected difficulty filter | No award |
| Unknown difficulty or missing event timestamp | Pending validation; no guessed score |
| Earlier submission arrives after later submission | Chronological event ledger recomputed; no double award |
| Two players reach target; later discovery has earlier accepted timestamp | Earlier accepted completion timestamp wins after reconciliation |
| Two identical finish timestamps | Shared win |
| Deadline passes without finisher | Highest score wins; equal scores share placement; zero-only race has no winner |
| Provider unavailable at finish | Settling status shown; no final winner until adequate verification |
| Provider history potentially truncated | Flag incomplete coverage; reconcile or mark unresolved under result rules |
| Two workers attempt same award simultaneously | Database uniqueness prevents double credit |
| Browser reloads or disconnects | Restored authoritative state, not reset |
| Outsider requests room state or socket subscription | Denied |
| Concurrent joins exceed capacity | Atomic capacity check prevents overbooking |
| Non-host attempts start | Denied |
| Host tries to change settings during race | Denied |
| Player withdraws / unlinks during active race | Withdrawn; excluded from winner calculation; no further scoring |
| Race finishes then rematch begins | New race identity and fresh zeroed MP |
| Reduced motion enabled | Equivalent position/status without movement animation |

## 12. Metrics and evaluation

Instrument aggregate usage without collecting unrelated coding data. Proposed private-beta hypotheses, not forecasts:

| Metric | Definition | Initial target |
| --- | --- | --- |
| Activation | Verified users who join or start a race within 7 days / newly verified users | 60% |
| Race start rate | Started lobbies / created lobbies | 50% |
| Race completion rate | Races reaching a valid result / started races | 70% |
| Rematch interest | Participants who join a new race within 14 days / participants of completed races | 30% |
| Perceived motivation | Beta participants reporting practice felt more enjoyable in a short optional survey | 70% |
| Scoring integrity | Duplicate or incorrectly awarded events observed in audited fixtures and beta investigations | 0 known unresolved defects |
| Sync freshness | Share of observable accepted events reflected within target time under normal conditions | 95% within 10 minutes |

Review after a small beta; interpret percentages alongside sample sizes and qualitative feedback. Track opt-outs, stale syncs and unresolved races as guardrails. Do not optimize for time spent or pressure to practice longer.

## 13. Scope and delivery plan

| Milestone | Deliverable | Exit criteria |
| --- | --- | --- |
| M0 — Feasibility (week 1) | Source adapter spike, synthetic fixtures, coverage and ownership assessment | Section 8.2 gates recorded; go/no-go for real-data mode |
| M1 — Foundation (weeks 2–3) | Auth, profile, database, dashboard, single-player map simulation | Persisted account and avatar; deterministic movement verified |
| M2 — Race engine (weeks 3–5) | Rooms, invites, lifecycle, scoring ledger, sync adapter | Automated rule and concurrency tests pass |
| M3 — Multiplayer experience (weeks 5–6) | Lobby, shared map, standings, sync status, results | Two or more test users complete a private race across separate browser sessions |
| M4 — Quality and beta (weeks 7–8) | Error recovery, accessibility, deployment, monitoring, feedback | Release gate met; rollback and support process documented |

Eight weeks is an illustrative part-time estimate, not a promise. The feasibility gate may change the schedule.

### Definition of done / private beta release gate

- P0 requirements implemented and acceptance cases pass.
- Real-data mode only enabled if permitted provider behavior, ownership verification and scoring feasibility have been validated.
- A multi-device test demonstrates an end-to-end race, recovery from disconnect, duplicate suppression and delayed-event reconciliation.
- No known critical authorization, privacy, or scoring integrity defects.
- Core flows work on desktop and mobile with keyboard and reduced-motion support.
- Original/licensed art and attribution are documented.
- Clear UI disclosures explain unofficial integration and observable data limitations.
- Deployable environment, monitoring, basic operational guide, and small invited test cohort ready.

## 14. Future roadmap (out of scope until MVP is validated)

- Additional illustrated worlds: Forgotten Desert, Frostpeak Mountains, Celestial Isles.
- Persistent experience points (XP), cosmetic levels, pets, titles and collectible rewards.
- Solo learning quests, cooperative adventures and team expeditions.
- Topic-specific checkpoints and branching routes with difficulty requirements.
- Private friend lists and optional notifications.
- Chrome extension for permitted, user-authorized activity feedback.
- Personalized practice recommendations based on topics a user opts to share.

No game rewards are purchased, wagered or redeemable for money.

## 15. Risks and open decisions

| Risk / decision | Proposed handling |
| --- | --- |
| Unofficial API breaks, becomes unavailable or use is not permitted | Adapter boundary, feasibility gate, conservative access; pause real-data mode rather than workaround restrictions. |
| Limited recent-history scope misses solves | Test source windows; flag gaps, reconcile, show provisional results and mark unresolved when necessary. |
| Profile ownership can't be verified | Keep real competitive scoring gated; choose supported method during discovery. |
| Score farming or copied solutions | One award per problem per race, verified account association, transparent rules; avoid claiming authorship can be proven from acceptance. |
| Difficulty weights encourage shallow optimization | Test ratios and race settings with users; version changes between races only. |
| Differences in schedules and experience | Configurable distances, deadlines and difficulty ranges; asynchronous participation. |
| Artwork complexity delays software | One original map and four simple sprites; validate with placeholders before final art. |
| Data retention and deletion | Specify retention period, deletion workflow and shared-result treatment before public deployment. |
| Provider request budget cannot support target load | Limit beta size, cache, tune sync scheduling; do not increase traffic without validated allowance. |
| Product name | LeetQuest is a working name; check availability and branding before public launch. |

### Decisions for product owner review

1. Approve or adjust proposed 10/25/50 MP weights.
2. Approve the rule allowing previously solved questions once per race.
3. Approve private race capacity, distances, durations and the one-active-race limit.
4. Approve the proposed deadline, shared tie, withdrawal and reconciliation rules.
5. Confirm the visual direction (fantasy pixel art; original forest map).
6. Confirm that verified integration and reliable scoring are release blockers, with simulation-only fallback.
7. Select hosting, authentication and source implementation after feasibility work.

## 16. Document control

This PRD is a new draft. The adventure style, friendly race-based multiplayer and difficulty-weighted scoring reflect the selected product direction. Specific weights, timing, capacity, reconciliation, map details, implementation stack, beta targets and launch schedule remain proposals for review.

Following approval, create a technical design document, data schema, API contracts, detailed wireframes, prioritized engineering backlog and test plan. Begin implementation with the integration feasibility spike, not with production map polish.
