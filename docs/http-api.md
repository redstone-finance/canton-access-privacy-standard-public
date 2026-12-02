# HTTP API

A proposal: the handoffs of [off-ledger.md](off-ledger.md) that a read
node can answer, as HTTP endpoints, specified in OpenAPI in
[caps-v1.yaml](../interfaces/caps-api-core-v1/openapi/caps-v1.yaml), next
to the interfaces of `caps-api-core-v1`. No endpoint creates, archives or
exercises anything on the ledger: each returns views, contract ids or
disclosed contracts, and the caller submits its own transactions through
its own participant.

The API is one optional transport for those handoffs: a deployment
conforms without it ([specification.md](specification.md), section 1).

## Endpoints

`{definitionId}` is the contract id of the `DataDefinition`, the identity
of a data set.

| Endpoint | Returns | Answered by |
|---|---|---|
| `GET /caps/v1/definitions` | the definitions the read node holds | a read node |
| `GET /caps/v1/definitions/{definitionId}` | the definition | a read node |
| `GET /caps/v1/definitions/{definitionId}/verifier` | the canonical verifier: its template and its fields | a read node |
| `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}` | the round of that number, as data | a read node |
| `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | the contract of the round of that number, with its round | a read node |
| `GET /caps/v1/definitions/{definitionId}/rounds?at={timestamp}` | the round in force at the time, as data | a read node |
| `GET /caps/v1/definitions/{definitionId}/rounds/contract?at={timestamp}` | the contract of the round in force at the time, with its round | a read node |
| `GET /caps/v1/definitions/{definitionId}/round-pointer` | the round pointer, as data | a read node |
| `GET /caps/v1/definitions/{definitionId}/round-pointer/contract` | the contract of the round pointer, with its data and the contract of the round it names | a read node |

Every endpoint is answered by a read node and is open: what it returns is
what the readers observe, and it carries no price. A read node returns a
round or a round pointer only where its signatories are the definition's,
since anyone can create a contract of either interface and name the
readers party its observer. The list of definitions has no such filter:
it holds every definition that names the readers party an observer,
whoever signs it, so a consumer takes the definition's contract id from
the operator or keeps only those whose `signatories` it trusts.

## Shared objects

Times in queries and answers are RFC 3339 strings in UTC, contract ids
and parties are strings, and a round number is a JSON number, as the JSON
Ledger API's own `offset` is. A Daml value passed through, such as a
verifier's create arguments, is as the JSON Ledger API encodes it.

**DisclosedContract.** Not an object of this API: the `DisclosedContract`
of the JSON Ledger API, with the values the answering participant returns
in the created event, to be passed on unchanged in `disclosedContracts`.

```json
{
  "templateId": "<package id>:Caps.Core.Round:Round",
  "contractId": "00a1...",
  "createdEventBlob": "CgMyLjE...",
  "synchronizerId": "global-domain::1220..."
}
```

**Round.** The data of a round. `attestation` is absent on the genesis
round and where the verifier names no attestation keys.

```json
{
  "roundNumber": 42,
  "timestamp": "2026-11-25T12:00:00Z",
  "dataHash": "6938dd6d...a9fd",
  "attestation": "3045022100bd...e802"
}
```

**RoundContract.** The contract of a live round, with the round's data.

```json
{
  "roundNumber": 42,
  "timestamp": "2026-11-25T12:00:00Z",
  "dataHash": "6938dd6d...a9fd",
  "attestation": "3045022100bd...e802",
  "contractId": "00a1...",
  "signatories": ["operator::1220...", "auditor::1220..."],
  "disclosedContract": { }
}
```

## Definitions

`GET /caps/v1/definitions` returns `{"definitions": [...]}`, each
element as below.

`GET /caps/v1/definitions/{definitionId}`:

```json
{
  "contractId": "00d0...",
  "dataId": "BTC/USD",
  "signatories": ["operator::1220...", "auditor::1220..."],
  "verifier": "00e5..."
}
```

`verifier` is the contract id of the canonical verifier.

`GET /caps/v1/definitions/{definitionId}/verifier`:

```json
{
  "contractId": "00e5...",
  "templateId": "<package id>:Caps.Verifier.RedStone:RedStoneVerifier",
  "fields": { }
}
```

`templateId` names the verifier package a consumer decides to trust, and
`fields` are the create arguments of the canonical instance, which the
consumer copies into its own.

## Rounds

`GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}` returns
one Round. The answer is 404 where the round was retired or never
published, and 409 where the read node holds two rounds of that number
for the definition, so that they are not hidden behind one of them.

`GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract`
returns one RoundContract: the contract of that round, with its round,
for a transaction that exercises `Round_Fetch` and for the chain check.
The answer is 404 where the round is retired, and 409 as above.

`GET /caps/v1/definitions/{definitionId}/rounds?at={timestamp}` returns
one Round: the round in force at the timestamp, which is the last round
fixed at or before it and stays in force until the next round is created.
`at` is an RFC 3339 string in UTC, to the microsecond as a Daml time is.
A round number names one round and is part of the path; a timestamp
selects among the rounds and is a query parameter. A round fixed at
exactly the timestamp has that instant as its `timestamp`; otherwise the
first round fixed at or after it is the round of the next number. The
answer is 404 where the timestamp is before the genesis round's, since
there is no such round, and where the round in force was retired.

`GET /caps/v1/definitions/{definitionId}/rounds/contract?at={timestamp}`
returns one RoundContract: the contract of that same round, with its
round. The answer is 404 where the timestamp is before the genesis
round's and where the round is retired.

## Round pointer

`GET /caps/v1/definitions/{definitionId}/round-pointer`:

```json
{
  "roundNumber": 42,
  "isPaused": false
}
```

`GET /caps/v1/definitions/{definitionId}/round-pointer/contract`:

```json
{
  "roundNumber": 42,
  "isPaused": false,
  "contractId": "00b7...",
  "signatories": ["operator::1220...", "auditor::1220..."],
  "disclosedContract": { },
  "round": { }
}
```

`round` is the RoundContract of the round the pointer names, absent once
it is retired. A transaction that exercises `RoundPointer_Fetch` and then
`Round_Fetch` attaches both disclosed contracts; it commits only while
this pointer is the live one.

## Publication

`RoundHead_CreateRound` needs the head, the round pointer, the canonical
verifier and the root license. A publisher that is a licensee of the root
license, and that the operator names among the observers of the head and
of the canonical verifier, holds three of them on its own participant.
The round pointer, which the readers observe, it takes from
`GET /caps/v1/definitions/{definitionId}/round-pointer/contract` and
attaches as a disclosed contract, unless it is a reader itself.

The content of the round and, where the canonical verifier names
attestation keys, the key holder's signature over the next round number
and the commitment come from the data producer, which signs the candidate
it produced. That handoff is the producer's own and no endpoint of this
API.

## Use cases

**A consumer.** The steps are those of
[consumer-guide.md](consumer-guide.md); the last column is what the
consumer then does on the ledger, through its own participant.

| The consumer wants to | Calls | Takes from the answer | Then, on the ledger |
|---|---|---|---|
| learn of a new definition | `GET /caps/v1/definitions` | `definitions`, with the `signatories` of each | nothing |
| pin the definition | `GET /caps/v1/definitions/{definitionId}` | `contractId`, `dataId`, `signatories` | nothing |
| create its own verifier | `GET /caps/v1/definitions/{definitionId}/verifier` | `templateId`, `fields` | creates its own instance |
| check a capsule's canonicality | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}` | `roundNumber`, `timestamp`, `dataHash`, `attestation` | `Verifier_VerifyRound` |
| settle on views it supplies | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}` | `roundNumber`, `timestamp`, `dataHash`, `attestation` | the three choices of its verifier |
| check the chain of a capsule's round | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | `signatories`, to compare with the definition's | nothing |
| settle on the ledger's round | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | `contractId`, `disclosedContract` | `Round_Fetch` |
| find the round in force at a time | `GET /caps/v1/definitions/{definitionId}/rounds?at={timestamp}` | `roundNumber`, `timestamp`, `dataHash`, `attestation` | nothing |
| settle on the round fixed at an agreed time | `GET /caps/v1/definitions/{definitionId}/rounds/contract?at={timestamp}` | `timestamp`, which is the agreed time, `contractId`, `disclosedContract` | `Round_Fetch` |
| settle on the first round at or after a time, which takes the round and the previous one | `GET /caps/v1/definitions/{definitionId}/rounds/contract?at={timestamp}` for the round in force at the time<br>`GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` for the next number or, where a round is fixed at exactly the time, the previous one | `contractId`, `disclosedContract` of each | `Round_Fetch` on both rounds |
| follow the latest round and a pause | `GET /caps/v1/definitions/{definitionId}/round-pointer` | `roundNumber`, `isPaused` | nothing |
| settle on the latest round | `GET /caps/v1/definitions/{definitionId}/round-pointer/contract` | `contractId`, `disclosedContract`, and those of `round` | `RoundPointer_Fetch`, then `Round_Fetch` |
| receive a capsule | nothing | nothing | reads the capsule on its own participant, where it is named in `clients` |
| check a capsule's authenticity | nothing | nothing | `Verifier_Verify` |
| check a capsule's freshness | nothing | nothing | `Verifier_VerifyFreshness` |
| compare two read nodes | the same endpoints on a second read node | the same fields | nothing |

**A publisher.**

| The publisher wants to | Calls | Takes from the answer | Then, on the ledger |
|---|---|---|---|
| publish the round | `GET /caps/v1/definitions/{definitionId}/round-pointer/contract` | `disclosedContract` | `RoundHead_CreateRound` |

**A reader named directly, and an auditor.** Both hold the definition,
the round pointer and the rounds on their own participant, and need no
endpoint: they read them through their own Ledger API, and a transaction
of theirs exercises `Round_Fetch` or `RoundPointer_Fetch` with nothing
disclosed.

## Extension: round merger

The round merger of [round-compaction.md](round-compaction.md) is an
extension outside the standard. Where a deployment runs one, a read node
answers the round endpoints for a round the merger took as well, for as
long as the merger keeps its entry. It takes an entry from, and returns,
the merger and a meta-round only where their signatories are the
definition's, as it does a round, since anyone can create a contract of
the merger's templates.

The two endpoints that return a round as data, by number and by time,
return a round the merger took from its entry, with the same fields: a
level 1 meta-round holds it or, until its block merges, the merger
itself.

The two endpoints that return a RoundContract, by number and by time,
return for such a round one with `merger` in place of `contractId`,
`signatories` and `disclosedContract` while the round's entry waits in
the merger for its block, and with `metaRound` in their place once the
block has merged. The round has no contract of its own: a transaction
takes its view through `RoundMerger_Fetch` on the merger, which reads the
round's entry, or through `MetaRound_Fetch` on the level 1 meta-round
that holds it.

```json
{
  "roundNumber": 42,
  "timestamp": "2026-11-25T12:00:00Z",
  "dataHash": "6938dd6d...a9fd",
  "attestation": "3045022100bd...e802",
  "metaRound": {
    "contractId": "00c7...",
    "signatories": ["operator::1220...", "auditor::1220..."],
    "disclosedContract": { }
  }
}
```

`metaRound` holds the contract id, the signatories and the disclosed
contract of the level 1 meta-round that holds the round, and `merger` the
same fields of the merger. A transaction attaches that one contract. A
merge leaves the meta-round in place, so a transaction through
`metaRound` commits until the meta-round is gone past the retention, and
the answer is 404 from then on. A merge that changes the merger replaces
it, so a transaction through `merger` commits only while the merger it
took is the live one.

| The consumer wants to | Calls | Takes from the answer | Then, on the ledger |
|---|---|---|---|
| check the chain of a round whose entry waits in the merger | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | `merger.signatories`, to compare with the definition's | nothing |
| check the chain of a round whose block has merged | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | `metaRound.signatories`, to compare with the definition's | nothing |
| settle on a round whose entry waits in the merger | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | `merger.contractId`, `merger.disclosedContract` | `RoundMerger_Fetch` |
| settle on a round whose block has merged | `GET /caps/v1/definitions/{definitionId}/rounds/{roundNumber}/contract` | `metaRound.contractId`, `metaRound.disclosedContract` | `MetaRound_Fetch` |

A reader named directly and an auditor hold the merger with its entries,
its registry and its meta-rounds on their own participant, and exercise
`MetaRound_Fetch` or `RoundMerger_Fetch` with nothing disclosed.
