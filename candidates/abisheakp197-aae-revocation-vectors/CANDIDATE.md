# Candidate: abisheakp197-aae-revocation-vectors

Cases for one question a relying party answers about a delegation link before an action goes
through: what did the revocation check actually establish. Three facts are recorded separately —
whether a lookup was attempted, what it established, and where the status came from — because two
paths end in the same deny and only one of them is a lookup that came back empty.

This is a candidate under `docs/CANDIDATES.md`. It is not a reviewed fixture and adds nothing to
the lab's schema, failure classes or verifier behavior.

## The distinction

Section 5.2 defers the lookup and requires the relying party to reject fail-closed rather than
report a check it did not perform. That yields two reports that both deny:

- **looked, nothing established**: a lookup ran and returned no result. `unknown`.
- **never looked**: no lookup was attempted. `not checked`.

A record that stores only the decision cannot tell them apart, and they are not equally serious:
the first is a limitation of the moment, the second is a gap in diligence. Section 7.5 adds a
third provenance: a descendant of a parent already known to be revoked carries a status that no
party established at that link, which is also spelled `unknown` and is not the same as the first.

## Axes

- `lookup`: `attempted`, `not_attempted`.
- `observed_status`: `valid`, `revoked`, `unknown`, `null`.
- `status_source`: `revocation_service`, `policy_constant`, `assumption`, `none`, `not_attempted`.
- `provenance`: `established`, `carried`.
- `decision`: `allow`, `deny`.
- `reported`: `status_and_decision`, `decision_only`.

Section 6.1 emits one verdict, PERMIT, PENDING or DENY, so an AAE row is `decision_only`; RV-7 is
that shape. An implementation that emits a separate status field is `status_and_decision`.

## Cases

`vectors.json` holds eight cases. The central ones:

- **RV-7** is the AAE 6.1 shape: no lookup, one reported value, deny. The cell for AR-2a under
  -03 is this case, not RV-2.
- **RV-8** is a negative: lookup reported attempted while `status_source` is `none`. That is the
  report 5.2 prohibits — the decision is right, the record is not. A conforming implementation
  cannot emit it, so it is kept to make the shape recognisable.
- **RV-5** is the 7.5 descendant. Its `unknown` is `carried`, which is why the first invariant
  (null exactly when no lookup ran) is scoped to `established`.

## Evidence

`nti-0.4.2-ar.json` is NTI 0.4.2's run of the five AR cases, regenerated with `status_source` on
every link so the distinction is recoverable from the artefact. Its AR-2a row is RV-8:

| field | value |
|---|---|
| `status_check_attempted` | `true` |
| `status` | `unknown` |
| `status_source` | `none` |
| `verdict` | `DENY` |
| `reason` | `REVOCATION_UNVERIFIED@0` |

The submitter's own implementation is the negative case here. NTI's engine evaluates the status
it is handed and has no revocation service to query, so `revocation_service` is reserved and no
case in this run exercises RV-1, RV-2 or RV-4 against a real service.

## Submitter

Abisheak P (Neutral Trust Infrastructure). The expected results and the mapping to the draft are
the submitter's own reading, and the one implementation tested is the submitter's.

## Normative target

draft-kroehl-agentic-trust-aae-03, sections 5.2 (deferred lookup, fail closed without reporting a
check not performed), 6.1 (one verdict) and 7.5 (descendant of a revoked parent).

## Limitations

- No independent reproduction. The run is author-produced, on the submitter's implementation.
- The status source axis exists because the engine cannot know whether a status was asked for; the
  annotation is written by the caller, so a dishonest caller could still claim `revocation_service`.
- The mapping to the draft is this candidate's reading and may be disputed.
