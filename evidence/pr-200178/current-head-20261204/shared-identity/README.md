# Shared device identity: metadata-pin source comparison (2026-12-04)

Candidate: \`3f1ba75ff5a1ef4977bee7b07963bf1f5caf15ca\` (package 2026.12.1).
Published stable package: 2026.12.2.

## Observed failure

A previous isolated package-replacement run used one synthetic signing identity for two distinct client categories. The node's canonical metadata was pinned as \`macos / Mac\`. The CLI operator then sent \`darwin\` without a device-family claim and was rejected with \`PAIRING_REQUIRED / metadata-upgrade\`; its node token continued working. The separate-identity run succeeded. These are previously recorded runtime receipts, not newly executed live tests.

## New source-level verification

The metadata predicate and existing-device authorization function were extracted from the actual installed stable and candidate package bundles. Both compiled function bodies were byte-identical between packages. The corresponding upstream TypeScript source files were identical at the selected PR base, the subsequently observed upstream base and the candidate head.

Eight synthetic metadata tuples were evaluated using the actual compiled predicate and its package dependencies in each package (16/16 expected outcomes). The originally failing CLI tuple has both a platform mismatch and a missing pinned family. Consistent canonical CLI metadata, matching native Mac operator/Node tuples, and a native macOS version refresh have no metadata mismatch. Conflicting platform/family pins remain rejected by the predicate.

[Machine-readable comparison and source hashes](metadata-matrix.json).

## Interpretation and limits

The observed mismatch is explained by the unchanged metadata-pinning security behavior, not by a modification to that predicate in this PR. No pairing or metadata security check was weakened. This narrowly supports the conclusion that the mixed-client fixture exercises an existing approval boundary. It does not by itself establish the complete end-to-end admission outcome on an unmodified main Gateway, nor prove real native shared-identity upgrade compatibility. A same-state three-version live handshake matrix remains outstanding.

This source-level comparison does not imply a new forward-version upgrade or a new live mixed-ingress run.
