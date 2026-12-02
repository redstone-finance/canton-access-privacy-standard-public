# Round compaction

A possible extension, outside the standard, and an alternative to the
round archiver of [lifecycle.md](lifecycle.md), which drops the rounds it
retires: a merger retires them as well, but keeps the hash, fixing time
and attestation of each one on the ledger, folded into a tree, so a round
stays checkable for longer than its contract lives. A deployment runs one
of the two for a definition: a round either retires is gone for the other.
An example implementation is [caps-round-merger](../caps-round-merger). This
document describes it, then a variant that keeps only Merkle roots on the
ledger, the contracts and costs of the three, and which one a deployment
runs.

## The merger

`RoundMerger` is the merger for one definition, signed by the operator and
the auditors as the rounds are, with a fanout N, `keptRounds` K, a
`keepPeriod` and a retention X. It carries its signatories' authority.
With that authority a merge creates and archives meta-rounds and their
registry and replaces the merger; it retires the rounds it takes through
`Round_Archive`, with the authority each round carries; and it does
nothing else: it creates no round, no round pointer and no head. Only the
operator calls `RoundMerger_Merge`, with the latest round it knows and any
of the definition's rounds, in any order:

- A round at least K behind the latest round and fixed more than
  `keepPeriod` ago is taken: its entry, the round's `dataHash`, fixing time
  and attestation, goes into the merger, and the round is retired through
  `Round_Archive` with the operator as the actor, the one actor the
  reference round admits. The genesis round is never taken: it stays a
  round, as with the round archiver.
- Once the entries of the N rounds bN + 1 to bN + N are all in, they become
  a level 1 `MetaRound`, the rounds being level 0. Once the N meta-rounds
  under a range one level up all exist, they become one `MetaRound` of that
  level, which refers to them, so a level L meta-round covers N^L rounds.
- An entry whose fixing time is more than X before the latest round's is
  dropped, so its block never merges. A held meta-round, one not yet under
  a meta-round a level up, whose last round is that old is archived with
  everything below it, each through `MetaRound_Archive`, before the merge
  adds anything, so it never becomes a child.
- The held meta-rounds are in a `MetaRoundRegistry`. The merger keeps only
  the registry and the fixing time of the last round of the held
  meta-round that goes first, so a merge releases the registry through
  `MetaRoundRegistry_Release` and creates a new one only when a block
  merges or a held meta-round goes.
- A merge that changes neither the merger's entries nor its registry leaves
  the merger as it is, even where it retires a round whose entry is past X
  at once; any other replaces it through `RoundMerger_Replace`.

The operator need not merge after every publication: a merge on a schedule,
or once many rounds have gathered, takes at once every round it is given
that is old enough, and until then the rounds stay as contracts. A round
that waits until it is more than X older than the latest round is retired
with no entry. Merging a block at a time is also the cheap way: a merge that
takes the N rounds of a block at once leaves no entry pending, where a merge
after every publication writes the merger again with up to N − 1 of them.

The merger requires N above 1, K above 0 and a positive X. A merge fails
when the latest round or a round given is not signed by the merger's
signatories, so a meta-round holds rounds of the chain alone; when the
latest round or a round given belongs to another definition; when a round
it takes refuses the operator; or when a round given was taken before.
Naming an older round as the latest only keeps more. The merger, its
meta-rounds and its registry are signed by the operator and the auditors
and observed by the readers the merger names: the operator writes no entry
and no meta-round alone and archives no meta-round and no registry outside
a merge, and creating the merger takes the authority of all its
signatories in one transaction. A merge informs the operator and the
auditors; the readers learn of the rounds it retires and of the contracts
it creates and archives, never of what it fetches.

Entry i of a level 1 meta-round is round `fromRound` + i, and with the
meta-round's definition it is the round's whole view, under the signatures
the round had. `MetaRound_Fetch` returns that view for a round number to a
caller that names the meta-round's signatories, as `Round_Fetch` returns a
round's, and informs those signatories and no reader. A consumer checks a
capsule of a merged round by giving the view to its own verifier's
`Verifier_VerifyRound`, as it does with a round's view. The merger's
`RoundMerger_Fetch` returns the view of any round it took and still keeps:
from its entry while its block is incomplete, otherwise from the level 1
meta-round below the held meta-round that covers it, and informs the
merger's signatories and no reader; its caller witnesses the fetch of the
registry and of every meta-round on the way. It answers only while that
merger is live, since a merge that changes its entries or registry replaces
it, and a caller that sees it by disclosure needs the registry and the
meta-rounds on the way disclosed too.

The picture shows the merger for N = 3, K = 4, X = 24 hours and a
`keepPeriod` under four hours with a round every hour, after merges at
rounds 14, 16 and 116.

![A round merger for N = 3, K = 4 and X = 24 after rounds 14, 16 and
116](images/round-compaction.svg)

## A Merkle variant

A direction, not implemented: keep on the ledger a commitment to the entries
in place of the entries, and the entries themselves outside it.

A level 1 meta-round then holds one hash, the root of a binary Merkle tree
over the entries of its N rounds. Once the N meta-rounds under a range one
level up all exist, they become one meta-round that holds the root of such a
tree over their roots, and they are archived, where the merger keeps them.
The ledger holds the held meta-rounds alone, at most N − 1 of a level, so
their number grows with the logarithm of the rounds in the retention, where
the round archiver's contracts and the merger's both grow in proportion to
them. Retention is the merger's: a held meta-round whose last round is past
X is archived, and it is one contract whatever it covers.

The entries are kept by whoever serves them, in the first place a read node.
As a reader it sees every round before the merger takes it, keeps the
round's entry under its number and builds the same tree by the same rule.
For a round number it hands over the entry and a proof: the hashes that lead
from the round's leaf to the root of a held meta-round, about twenty of them
and under a kilobyte for a tree of a million rounds.

A consumer checks a capsule of a merged round as with the merger, with one
step before it. It hashes the entry, folds the result with the hashes of the
proof and compares what it gets with the root in the meta-round, which it
reads from the ledger as it reads a round and holds to the same signatories.
From there the entry is the round's view. A transaction that must rest on
the ledger passes the entry and the proof to a choice on the meta-round,
which recomputes the root and returns the view, as `MetaRound_Fetch` does,
and informs the same parties.

The picture shows the variant for N = 3 and K = 4 after round 16, with the
proof of round 5. It draws a node over its three children, and for round 5
the proof is the same in a binary tree.

![The Merkle variant for N = 3 and K = 4 after round 16, with the proof of
round 5](images/round-compaction-merkle.svg)

The root is computed inside a merge, from rounds the merger's signatories
signed, and the auditors' participants compute it again when they confirm,
so the operator writes no root alone. Whoever serves the entries is
therefore trusted to answer and for nothing else: an entry or a proof of its
own making does not lead to the root.

What the variant gives up is a ledger that answers by itself. An entry
nobody kept cannot be checked, though its root stands, so the entries want
more than one keeper: several read nodes, the operator, or the consumer with
its capsule. A proof ends at a held meta-round and is extended once that
meta-round comes under one a level up. And how a leaf and an inner node are
hashed becomes part of what is specified and audited.

## Contracts and costs

With N = K = 100, a `keepPeriod` within the span of K rounds and the
merger called after every publication with the round that has just become
K behind, the feed holds the genesis round, the rounds not yet taken, the
meta-rounds, the merger and its registry. With a retention of 1 year:

| Publication every | After a day | After 30 days | After a year |
|---|---:|---:|---:|
| Minute | 116 | 538 | 5,410 |
| Hour | 26 | 109 | 189 |
| Day | 3 | 32 | 105 |

| Publication every | 200 contracts after | Most at any time, with a retention of 1 year |
|---|---|---:|
| Minute | 6 days 19 hours | 5,511 |
| Hour | never (408 days > 1 year) | 190 |
| Day | never (27 years) | 106 |

The round archiver with `keptRounds` = 100 and a `keepPeriod` equal to the
merger's retention holds the rounds of that period, the genesis round and
itself. The Merkle variant with the merger's N, K and retention holds what
the merger holds, with the held meta-rounds in place of all of them. The
most each holds at any time, as a number of contracts and as their size:

| Publication every | Retention | Contracts with the archiver | Contracts with the merger | Contracts with the Merkle variant | Size with the archiver | Size with the merger | Size with the Merkle variant |
|---|:---:|---:|---:|---:|---:|---:|---:|
| Minute | 1 day | 1,442 | 117 | 117 | 1.8 MB | 0.5 MB | 0.2 MB |
| " | 30 days | 43,202 | 639 | 206 | 53.6 MB | 13.2 MB | 0.3 MB |
| " | 1 year | 525,602 | 5,511 | 254 | 652.1 MB | 132.0 MB | 0.3 MB |
| Hour | 30 days | 722 | 110 | 110 | 0.9 MB | 0.3 MB | 0.2 MB |
| " | 1 year | 8,762 | 190 | 190 | 10.9 MB | 2.3 MB | 0.3 MB |
| Day | 1 year | 367 | 106 | 106 | 0.5 MB | 0.2 MB | 0.2 MB |

Where no level 2 meta-round forms within the retention, the Merkle variant
holds as many contracts as the merger and differs in their size alone. Where
one forms, the merger's contracts go on growing with the retention and the
Merkle variant's stay within a few hundred.

The size is that of each contract as a participant serializes it, its
created event blob, measured on a Canton sandbox for a feed with two
auditors, one readers party and a DER attestation on every round:

| Contract | Size |
|---|---:|
| A round | 1.3 kB |
| A level 1 meta-round of 100 entries | 25.1 kB |
| A level 2 meta-round of 100 meta-rounds | 8.2 kB |
| The merger with 99 pending entries | 25.8 kB |
| The registry of 100 held meta-rounds | 12.1 kB |
| The round archiver | 0.5 kB |
| A meta-round of the Merkle variant, estimated | 1.2 kB |

The Merkle variant is not implemented, so its meta-round is an estimate: the
1.1 kB a meta-round carries around its entries, and one hash. Its merger and
its registry are taken at the merger's sizes.

A merged round takes 0.24 kB of its meta-round where its contract took 1.3
kB, so the size falls about five times where the number of contracts falls a
hundred times: an entry keeps the round's hash, fixing time and attestation,
and sheds what every contract carries around them, its identifier, its
template and its parties. Without attestations a round is 1.1 kB and a level
1 meta-round 9.6 kB, nearly twelve times less than its rounds. With the
Merkle variant those 0.24 kB a round are kept outside the ledger by whoever
serves the entries, about 120 MB for a year of a round a minute. The sizes
leave out the rows and index entries a participant keeps for every contract,
which follow the number of contracts.

A round a minute without any retention is 525,600 rounds a year
([costs.md](costs.md)). The merger's expensive steps are archiving a held
meta-round with everything below it, in one transaction, and rewriting the
registry, which happens whenever a block merges; the merger itself is
rewritten by every merge that takes a round within X, with up to N − 1
pending entries:

| Publication every | Retention | Contracts one archival retires | An archival every, once X has passed | Most held meta-rounds |
|---|:---:|---:|---|---:|
| Minute | 1 day | 1 | 100 minutes | 14 |
| " | 30 days | 101 | 6.9 days | 103 |
| " | 1 year | 101 | 6.9 days | 151 |
| Hour | 1 day | 0 | never (100 hours > 1 day) | 0 |
| " | 30 days | 1 | 4.2 days | 7 |
| " | 1 year | 1 | 4.2 days | 87 |
| Day | 1 day | 0 | never (100 days) | 0 |
| " | 30 days | 0 | never (100 days) | 0 |
| " | 1 year | 1 | 100 days | 3 |

101 is a level 2 meta-round and the 100 level 1 meta-rounds of 100 entries
below it. A level 3 meta-round covers a million rounds, 694 days at a round
a minute, so none forms within a retention of 1 year. Where K rounds span
more than X, as hourly with a retention of 1 day and daily with one of up to
30 days, every entry is past X when it is taken, so nothing merges and only
the genesis round and the K newest stay, as with the round archiver.

The merger is for a retention whose trees fit one request. A held meta-round
past the retention is archived with everything below it in one transaction,
and a merge that cannot archive it fails, as does every merge after it. A
synchronizer takes 10 MB in one request by default: a level 2 meta-round
with the 100 below it is about 2.5 MB of contracts, a level 3 one with the
10,100 below it about 246 MB. A merge is under the same limit, since the
rounds it is given and every held meta-round past the retention go into one
transaction: the operator gives the rounds in batches and, after a long
break, names an older round as the latest, which puts fewer meta-rounds past
the retention at once.

With the Merkle variant an archival retires one meta-round whatever it
covers. The N meta-rounds under one a level up are archived by the merge
that creates it, a hundred small contracts for every 10,000 rounds.

## Which one to run

All three keep the ledger from growing with the age of the feed: what stays
is set by the retention. They differ in how much stays for a given
retention, in how an old round is read, and in what a deployment depends on.
The measure is the number of rounds the retention spans, the time a round
must stay checkable divided by the interval between publications.

| | Round archiver | Round merger | Merkle variant |
|---|---|---|---|
| Suits a retention of | tens of thousands of rounds or fewer: a settlement within hours or days, or a round an hour or slower | hundreds of thousands: months to a year of a round a minute | millions: a feed faster than a minute with a long retention, or a retention of years |
| Stays on the ledger | a contract a round | a contract per N rounds, with every entry | the held meta-rounds, a hash each |
| Grows with the retention | in proportion | in proportion: N times fewer contracts, about a fifth of the size | with its logarithm |
| An old round is read | as any round, through `Round_Fetch` | from a meta-round or the merger, through `MetaRound_Fetch` or `RoundMerger_Fetch` | from an entry and a proof handed over outside the ledger, held to a meta-round |
| Depends on | the standard alone | the merger's package, in a consumer's contract as well | that, and a party that keeps the entries and serves proofs |
| Gives up | a long retention at a fast cadence | a retention whose trees outgrow one request | a ledger that answers by itself |
| Implemented | `caps-round-archiver` | `caps-round-merger` | no |

The round archiver is the first choice. It is the simplest and needs nothing
beyond the standard, an old round stays a `Round`, and with a retention of a
day it holds fewer contracts than the merger does with one of a year. The
merger earns its place where a round must stay checkable for months at a
round a minute and the ledger must answer by itself. The Merkle variant is
for the retention neither carries, at the cost of a service outside the
ledger.
