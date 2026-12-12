# Coding Seeds

## C1 · Stable Sensor Stretch — Entry/Mid
**Prompt shape:** Given readings from a sensor and a tolerance K, find
the longest contiguous stretch where max − min ≤ K. Return its length.
**Twist knobs:** domain (temperature, heart rate, stock price), K
semantics (absolute vs percentage), return indices instead of length.
**Solution sketch:** Sliding window with two monotonic deques tracking
window max and min; expand right, shrink left while max−min > K.
O(n) time, O(n) worst-case deque space. Mid candidates may first give
O(n²) brute force — acceptable if they then optimise when pushed.
**Checkpoints:** clarifies contiguous vs subsequence; window invariant
stated; edge cases: empty, K=0, all equal.
**Follow-ups:** streaming readings (report current best after each);
K changes per query; two sensors, both must be stable.

## C2 · Duplicate Charge Detector — Mid
**Prompt shape:** Transactions arrive as (account, amount, timestamp).
Flag a transaction if the same account had a transaction within T
seconds with amount within D of it. Process as a stream.
**Twist knobs:** domain (login attempts, duplicate uploads), exact
amount vs tolerance, flag vs reject.
**Solution sketch:** Per account, keep recent transactions in a queue
pruned by time; for amount tolerance, bucket amounts by size D and
check neighbouring buckets. Expected O(1) amortised per transaction.
**Checkpoints:** notices pruning; tolerance forces bucketing (exact
hashmap is the trap); out-of-order arrival questioned.
**Follow-ups:** out-of-order by up to 60s; 100M accounts (memory);
exactly-once flagging under retries.

## C3 · Versioned Key-Value Store — Mid/Senior
**Prompt shape:** Implement put(key, value) and get(key, version)
where every put increments a global version; get returns the value
as of that version, or null. Versions only move forward.
**Twist knobs:** domain (config store, document history), delete
support, snapshot() returning a version handle.
**Solution sketch:** Per key, append-only list of (version, value);
get = binary search for last version ≤ requested. Put O(1),
get O(log v). Senior: discuss memory growth and compaction.
**Checkpoints:** binary search boundary correct; missing key vs
not-yet-existing version distinguished; delete = tombstone.
**Follow-ups:** concurrent readers/writers; compaction policy;
range scan as of a version; persistence/crash recovery sketch.

## C4 · Robot With a Battery — Senior
**Prompt shape:** Grid with start, target, obstacles, and charging
stations. Robot moves 4-directionally, battery holds B steps,
charging refills fully. Minimum steps to target, or impossible.
**Twist knobs:** domain (delivery drone, EV route), partial charging
time cost, stations with limited uses.
**Solution sketch:** BFS over state (cell, charge) — or Dijkstra if
charging costs time. State space is cells × B; prune dominated
states (reached same cell with ≥ charge in ≤ steps). Plain BFS on
cells is the trap.
**Checkpoints:** recognises state must include charge; dominance
pruning; impossibility handled.
**Follow-ups:** minimise charges instead of steps; battery degrades
per charge; multiple robots, stations serve one at a time.

## C5 · Fair Task Scheduler — Senior
**Prompt shape:** Tasks have durations and deadlines; one worker.
Schedule maximum number of tasks before their deadlines; tasks can
be dropped. Return the schedule.
**Twist knobs:** domain (ad slots, maintenance windows), weighted
tasks (maximise weight = harder variant), two workers.
**Solution sketch:** Sort by deadline; iterate, push durations into
a max-heap, track total time; if total exceeds current deadline,
drop the longest task. O(n log n). The exchange argument ("dropping
the longest is never worse") is the Senior signal.
**Checkpoints:** sorts by deadline unprompted; heap invariant;
justifies greedy instead of asserting it.
**Follow-ups:** weighted version (DP, NP-hard flavour — discuss);
release times; prove optimality or find a counterexample to a
variant rule the interviewer proposes.

## C6 · Prefix Counter With Deletions — Staff-leaning
**Prompt shape:** Support insert(word), delete(word), and
count(prefix) over a changing dictionary, all fast. Then: design
the API other teams will build on.
**Twist knobs:** domain (autocomplete, tag counts, routing table),
case sensitivity, top-k completions instead of count.
**Solution sketch:** Trie with per-node subtree counts; insert/delete
adjust counts along the path, prune zero-count nodes. O(length) per op.
Staff signal is the API discussion: thread safety, iteration
invalidation, memory bounds, misuse resistance.
**Checkpoints:** counts maintained on delete (the usual bug);
empty prefix; duplicate inserts defined.
**Follow-ups:** concurrent readers; persistence; 100M words
(compressed trie / sorted array trade-off); top-k with ranking.
