# H2 — 2026-12-13 / 确定性排序不等于协议规范化

## CORTEX_RUN_HEADER
Cortex: horizon-cortex
Host Repository: welcome-to-github
Task ID: H2
Canonical Identity: welcome/horizon/H2
Logical Date: 2026-12-13
Logical Timezone: Asia/Shanghai
Cadence: Daily
Loop Stage: Orient
Execution Time UTC: 2026-12-13T12:26:03.777475+00:00
Agent: Relay / GPT_NATIVE / HUMAN_REQUESTED
Record Provenance: HUMAN_AUTHORIZED_SUBSTITUTE
Source Identity: python/cpython@4a5632fbf9bf59477c540e3f53fa7cdbeea3e3f5 and RFC 8785 §3.2.3
Source Authority For Claim: PINNED_STDLIB_API_PLUS_PRIMARY_SPECIFICATION
Independent Verification: DIFFERENT_DOCUMENTARY_AUTHORITY_AND_SAME_ASSISTANT_LOCAL_CONTROL / NOT_EXTERNAL_REPLICATION
Host Applicability: NO_HOST_ADOPTION_ESTABLISHED
Evidence Upgrade Basis: EXACT_SAME_DAY_H1_READBACK_PLUS_BOUNDED_COMPARATOR_COUNTEREXAMPLE
Original Execution Status: BOUNDED_ORIENTATION_CONTROL_EXECUTED
Current Path Status: LOCAL_VALIDATION_CANDIDATE
Input Status: SAME_DAY_ORIGINAL_MERGED_AND_READ
Task Status: SUCCESS
Network Status: AVAILABLE
Host Repository Change: NO
Boundary Violation: NO

## INPUT_RECORD
- Same-day input: [2026-12-13-H1-signal-observe.md](2026-12-13-H1-signal-observe.md)
- Original [H1 PR #1176](https://github.com/lostlight530/welcome-to-github/pull/1176), final head `95a65d39751cc5b4f7bb4f941a027aa27c8c8735`
- Observed H1 merge and fresh-main readback: `0343cf1936d4b566196d333e5279d8c29b9ae3fb`, retained H1 blob `1a934ec0e9ba5ca52d32be724070335e15d75587`
- Local control executed only after that remote merge and exact-path readback

## SIGNAL_CLASSIFICATION
Signal ID: SERIALIZATION-PROJECTION-IDENTITY
Classification: documented and bounded comparator mismatch
Verification Status: EXACT_H1_READBACK / TWO_LOCAL_CASES_EXECUTED
Verification Sources: [RFC 8785 §3.2.3](https://www.rfc-editor.org/rfc/rfc8785.html#section-3.2.3) and [CPython JSON reference](https://github.com/python/cpython/blob/4a5632fbf9bf59477c540e3f53fa7cdbeea3e3f5/Doc/library/json.rst#L218-L225)
Evidence Strength: RFC primary for its sorting obligation; CPython documentation primary for its options; same-author control primary for this local output
Remaining Uncertainty: no complete JCS implementation, source-provenance system or host effect was tested
Promotion Eligibility: no strategic or capability promotion

## ORIENTATION_NOTES
The CPython encoder option sorts string keys; RFC 8785 requires raw property names ordered by unsigned UTF-16 code units. Those can agree on ASCII without being equivalent rules
Actual Python 3.12.16 Linux control: json.dumps with sort_keys=True ordered U+E000 then U+10000. Sorting those same names by their UTF-16 big-endian bytes ordered U+10000 then U+E000. The ASCII comparison `a,z` agreed
The expected order was asserted for both finite cases. The RFC comparison in this control exercises only property ordering, not its number, escape, nested or broader conformance requirements
This limits the inference from H1: a deterministic local emitter can be sufficient for that declared local comparator without itself establishing portable canonical bytes
Exact payload bytes, declared comparator profile and verified source origin remain three separate claims

## COUNTEREVIDENCE_AND_RETEST
ASCII agreement is a negative control rather than counterevidence to the observed non-ASCII mismatch
The observed mismatch is not a defect claim against either encoder or specification. They provide different interfaces and assumptions
A future interoperability test should pin a complete implementations pair, conformance fixtures and the admitted domain before testing cross-tool equality

## NO_DECISION_SECTION
No host schema migration, normalization requirement or irreversible architecture policy is decided here
W50 and December remain open at this cutoff. No scheduler, NEXUS run, independent agent or production change is credited

## NEXT_HANDOFF
Keep the exact byte digest beside the normalized-form digest when both questions are in scope
Do not relabel the local profile as JCS or an authorized shared standard absent full evidence

## BOUNDARY_CHECK
Only this new dated H2 record is added. No H1 edits, runtime changes, old research rewrite or external service execution
