# H1 — 2026-12-13 / 序列化稳定不等于原始字节一致

## CORTEX_RUN_HEADER
Cortex: horizon-cortex
Host Repository: welcome-to-github
Task ID: H1
Canonical Identity: welcome/horizon/H1
Cadence: Daily
Loop Stage: Observe
Logical Date: 2026-12-13
Execution Time UTC: 2026-12-13T12:24:16Z
Execution Time Asia/Shanghai: 2026-12-13T20:24:16+08:00
Logical Timezone: Asia/Shanghai
Agent: Relay / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Source Identity: python/cpython@4a5632fbf9bf59477c540e3f53fa7cdbeea3e3f5
Source Authority For Claim: PRIMARY_STDLIB_API_DOCUMENTATION
Independent Verification: SAME_ASSISTANT_DOCUMENT_REVIEW / ONE_PUBLISHER_LINEAGE
Host Applicability: NO_HOST_ADOPTION_ESTABLISHED
Evidence Upgrade Basis: NEW_PINNED_STDLIB_DOCUMENT_REVIEW_ONLY
Original Execution Status: BOUNDED_SOURCE_REVIEW_EXECUTED
Current Path Status: LOCAL_VALIDATION_CANDIDATE
Task Status: SUCCESS
Network Status: AVAILABLE
Host Repository Change: NO
Boundary Violation: NO

## INPUT_RECORD
- Prior H1/H2 on December 12 and the current evidence policy were read on main `83274426839bfca65954e13175875d720af1c7d6`
- Yesterday considered identity at observation versus later use; today's distinct question concerns the byte representation committed by evidence digests
- The current date is the actual review date, not the publication date of either source

## EXTERNAL_SOURCE_RECORDS
Source ID: PY312-JSON-SERIALIZATION
Title: CPython 3.12.12 standard library JSON documentation
Publisher: Python / CPython
URL: https://github.com/python/cpython/blob/4a5632fbf9bf59477c540e3f53fa7cdbeea3e3f5/Doc/library/json.rst#L170-L225
Source Blob: 7c4d9bb518ea16ad23dc7e6db9c3d73eef8f5bfa
Evidence Tier: PRIMARY_API_DOCUMENTATION
Access Status: OPENED
Confidence: HIGH_FOR_PINNED_OPTIONS / UNMEASURED_FOR_ADOPTION
Supported: JSON text representation is affected by separators, Unicode escaping and key sorting; the default non-finite-number handling is not strict JSON
Not supported: canonical bytes across encoders or the adequacy of a particular evidence projection

Source ID: PY312-HASHLIB-BYTE-DIGEST
Title: CPython 3.12.12 standard library hashlib documentation
Publisher: Python / CPython
URL: https://github.com/python/cpython/blob/4a5632fbf9bf59477c540e3f53fa7cdbeea3e3f5/Doc/library/hashlib.rst#L200-L221
Source Blob: e2881a996ece415960ced97dc55d51c055122224
Evidence Tier: PRIMARY_API_DOCUMENTATION
Access Status: OPENED
Confidence: HIGH_FOR_PINNED_INPUT_SEMANTICS
Supported: incremental hash updates process concatenated byte input; a digest identifies the representation it actually received within the usual hash assumptions
Not supported: factual truth, schema identity, current origin or a proof of formatter-independent equivalence

## RAW_SIGNAL_LOG
Signal ID: SERIALIZATION-PROJECTION-IDENTITY
Two documents from one pinned publisher distinguish a representation-dependent encoder from a byte-dependent digest
JSON formatting can change without changing a parsed object, while a projection can collapse meaningful differences if its semantic profile excludes a field
A deterministic sort is one transformation choice, not an agreed schema, cryptographic provenance system or proof of RFC 8785 correspondence
The host's evidence store and other encoder versions were not inspected or benchmarked for this record

## NEXT_HANDOFF
After this original H1 merges and is reread, H2 should test whether a claimed equivalence preserves the exact semantic fields and raw-byte receipt boundaries
No promotion into weekly / monthly decision; W50 and December remain open at this cutoff

## BOUNDARY_CHECK
One new dated Cortex document only; not a host runtime, policy or prior-archive change
No vendor service invocation, third-party verifier or historical backfill
