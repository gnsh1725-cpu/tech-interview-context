# System Design Seeds

## D1 · Offline-First Shared Shopping List — Mid/Senior
**Prompt shape:** Families share a list; phones go offline in stores,
edit concurrently, sync later. No edit should silently vanish.
**Twist knobs:** domain (shared notes, inventory checklist), scale
(family → 10M lists), real-time presence requirement.
**Solution sketch:** Client-generated IDs, operation log per list,
last-writer-wins per item with tombstones for deletes (or CRDT if
candidate goes there); sync = push ops, pull ops since cursor;
conflict policy stated explicitly, not hand-waved.
**Checkpoints:** offline is the core constraint, not an afterthought;
delete-vs-edit conflict addressed; sync cursor/idempotency.
**Follow-ups:** shared list goes viral (hot list); abuse/spam;
end-to-end encryption — what breaks?

## D2 · Bus Arrival Predictions — Senior
**Prompt shape:** City buses report GPS every 15s; riders query
"when is my bus" for a stop. 5,000 buses, 1M queries/day, peaks at
rush hour. Predictions must degrade gracefully when GPS is stale.
**Twist knobs:** domain (delivery ETAs, train arrivals), write rate,
accuracy SLA.
**Solution sketch:** Ingestion stream → per-bus state (route, position,
speed) → map-matching to route segments → ETA model (schedule +
live offset) → read API with cache per stop/route, short TTL.
Stale-data path: fall back to schedule, label confidence.
**Checkpoints:** estimates write vs read load separately; cache key
and TTL justified; stale GPS handled as a product state.
**Follow-ups:** GPS spoofing/bad data; city doubles fleet; push
alerts "your bus is 3 stops away" (fan-out design).

## D3 · Seat Booking Under Contention — Senior
**Prompt shape:** Concert on-sale: 50k users, 2k seats, everyone
clicks at 10:00. No double-selling, holds expire in 5 minutes,
fairness matters and will be publicly scrutinised.
**Twist knobs:** domain (restaurant tables, course enrolment),
hold duration, queue vs lottery admission.
**Solution sketch:** Admission queue/token to flatten thundering
herd; seat inventory as strongly consistent store with atomic
hold (compare-and-swap / row lock), hold expiry sweeper, payment
as separate step with idempotency keys; read path (seat map) can
be eventually consistent, write path cannot.
**Checkpoints:** separates read vs write consistency; hold expiry
race named; idempotent payment; fairness mechanism chosen + defended.
**Follow-ups:** bots/scalpers; payment succeeds but confirmation
fails; multi-venue tour on-sale simultaneously.

## D4 · Photo Backup Sync — Staff-leaning
**Prompt shape:** 100M users back up phone photos; same photo often
exists on multiple devices and accounts. Storage cost is the
business problem; uploads happen on flaky networks.
**Twist knobs:** domain (document backup, video), privacy model,
restore-time SLA.
**Solution sketch:** Client-side content hash → dedup check before
upload → chunked resumable upload of missing chunks only →
content-addressed storage, reference counting, erasure coding /
cold tiering for cost; metadata DB separate from blobs.
Staff signals: cost model, dedup vs encryption tension (per-user
encryption kills cross-user dedup — name the trade-off), deletion
semantics with shared blobs.
**Checkpoints:** hash-before-upload; resumability; metadata/blob split.
**Follow-ups:** legal deletion request for a deduped blob; hash
collision handling; migrating storage tiers without downtime.
