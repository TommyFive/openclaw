# Current-head verification — 2026-12-04

Candidate `3f1ba75ff5a1ef4977bee7b07963bf1f5caf15ca`, integrated on selected upstream main `eea500cd196e37257b899969829fabcf02492a83`. Historical November live E2E proof remains linked separately.

## Automated and native build

- 205/205 targeted Gateway tests across nine files passed, including Cloudflare JWT verification, invalid signature denial, mixed-ingress admission and auth policy reconciliation.
- Core TypeScript typecheck, affected TypeScript lint and formatting, and native localization verification passed.
- Exact-head ARM64 macOS debug app built, signed and embedded Git revision verified. MLX-TTS helper omitted; not a release artifact.
- Candidate runtime package creation and tarball integrity check passed.
- Commit-range secret scan passed. Whole-macOS SwiftLint reported one pre-existing line-length violation in unchanged upstream ControlChannel.swift. Full SwiftLint and full upstream CI are not green.

## Published stable to candidate — state retention and rollback

Latest published stable: **2026.12.2**. Selected main-derived candidate package reports **2026.12.1**; release and selected main histories diverge. This is a package replacement compatibility test, not a numerically forward release upgrade.

Installed published stable and the exact candidate package separately. Generated a synthetic test-only mixed-ingress configuration (trusted-proxy, explicit allowTailscale, stored managed Serve configuration, required Cloudflare header, user allowlist and local password). Disabled live Serve via runtime override; only an isolated loopback port was bound. No production config, state, credentials or service were copied into the test.

1. Stable: bootstrapped two separately generated signed device identities through the legitimate local-direct password path, one operator and one Node. Both authenticated with their issued role-specific device tokens.
2. Stopped the stable process; consistent state snapshot using SQLite backup; all five SQLite quick checks succeeded.
3. Started the exact installed candidate against the same state and config. Both original tokens authenticated without rotation; stored config was semantically identical.
4. Restored the stable snapshot and restarted original stable. Both original tokens authenticated again; config remained equal.

| Stage | Gateway HTTP | Original operator token | Original node token | Stored mixed-ingress config |
| --- | --- | --- | --- | --- |
| Published stable | 200 | PASS | PASS | Retained |
| Exact PR candidate | 200 | PASS, same token | PASS, same token | Retained |
| Rollback to stable snapshot | 200 | PASS, same token | PASS, same token | Retained |

[Sanitized structured receipts](state-retention.json).

### Failed variant retained

One earlier run used a single synthetic identity with different client categories (`cli` and `node-host`). On the candidate, operator received `PAIRING_REQUIRED` / `metadata-upgrade`; existing Node token and config remained valid. A separate-identity rerun passed. This does not establish seamless migration for legacy shared-device-metadata combinations.

### Remaining limitations

This proves local device-token persistence and stored config retention under the isolated package replacement, not a live real mixed-ingress upgrade on current head. Current-head live browser/Serve and Cloudflare regression E2E, exact-build macOS recovery screenshot sequence and supported recovery execution, shared-identity compatibility investigation, and complete upstream CI remain outstanding. Historical live November browser/native proofs are not current-head executions. The security/product decision about independent managed-Serve operator admission remains with maintainers.
