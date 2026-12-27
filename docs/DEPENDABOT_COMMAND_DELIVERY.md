# Native Dependabot command delivery

The accepted core emits a refresh command together with audit markers/prose.
Java PR #127 demonstrated that such native-owner comments could remain
unacknowledged while an otherwise equivalent literal-only command was
acknowledged immediately and caused native regeneration. This repair separates
actual delivery from that existing intent log; it does not claim that every
undocumented parser behavior is known.

A separate accepted-main adapter independently requires the configured native
owner identity, unchanged same-repository canonical bot head, signed dependency
metadata and stale-base-only provenance. It consumes the existing core's intent,
confirms a write-ahead receipt before sending a literal-only command, rechecks
the PR, verifies the posted comment, and records its ID. Uniquely witnessed
lost-response delivery can be recovered; ambiguous POSTs are never replayed.
An advanced main cannot reset a source-head/command delivery budget. Once a
recreate phase exists, a newer rebase receipt cannot regress that phase.

The existing protected workflow's exact-main/native-run authentication,
credential isolation, concurrency, review and merge gates remain unchanged.
The core NuGet/action semantics and all accepted scanner-discovery capability
are untouched. No status, merge, review or branch authority is added. A missing
command after an ambiguous POST is an explicit operational failure, not a green
success. Comment PATCH lacks compare-and-swap; the immediate read detects
observed edits but cannot atomically exclude a later concurrent owner edit.

## Pre-branch lineage

Receipt: #93 comment 8133285338, before branch creation. Accepted main
`df1c8b45a8440beed1ea7196c9c2dc2f16f0a5a6`, tree
`5e96a8d488692e35cbda0f8887ab727e6c19e180`. Direct open-PR inventory empty;
complete branch inventory contains only main. No competing or divergent live
historical branch remains. Core governance blob
`a8bf68eb4e37ce79e7dfb25798512f070c4f2947` is preserved byte-for-byte.
Workflow baseline `0c4391434ffc1ca211340a8000ae325ff886e796` receives only
explicit adapter/test integration; config baseline
`a29b8a85a3213ff3cb071256b3dee9e5122dfe2c` adds two protected paths.

33 protocol tests passed in a local matching Java-API harness. This is not local
.NET browser execution. Native repository CI, extended, security, docs and
governance must independently qualify the exact change before normal merge;
resulting-main checks are a separate acceptance requirement.
