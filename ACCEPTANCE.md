# METIS-CORE partition workbench acceptance

The [partition explorer](https://giodl73-repo.github.io/METIS-CORE/) uses
the Rust graph partitioning API. The
[build and scope guide](browser/explorer/README.md) documents the
target-specific seed behavior and the supported graph input.

| Requirement | Fixture and steps | Expected outcome | Observed outcome and evidence |
| --- | --- | --- | --- |
| One useful task | At 390 CSS pixels, load the bundled grid and partition it by keyboard with the default four parts. Download the report. | Every vertex has a valid assignment, all four groups are occupied, and the reported cut agrees with an independent edge count. | 36 vertices, four groups of nine, cut 12. The download matched the visible report exactly. |
| One failure and recovery | Replace the graph with `{"xadj":[0,1,1],"adjncy":[1]}`, run, then restore the original grid. | Editing disables the old download. The one-way edge produces a native error and no partition graph. Restoring the grid recovers the original report. | The invalid request returned `native_error` with a null record. The recovered report matched the original bytes. |

Tested revision: Native checks on `75bc8b72e59eef1d65d0d6bc161e4e69dcd7f3dc`.
The [public build receipt](https://giodl73-repo.github.io/METIS-CORE/provenance.json)
identified browser revision `b266661366a0224bacdaa77a31d334ddb93919e0`.
Reviewer and review date: Automated portfolio verification, December 2026.
Environment: Windows, Chromium via Playwright, Rust 1.95.0.
Decision and open evidence: Live grid partition and recovery passed.
The result covers within-target replay and cut arithmetic. Cross-target
assignment parity and broader cut-quality claims remain open.

    cargo +1.95.0 test --locked --manifest-path browser/explorer/Cargo.toml
    cargo +1.95.0 test --locked --lib
