# Native macOS recovery: current-head live application test (2026-12-04)

Candidate: `3f1ba75ff5a1ef4977bee7b07963bf1f5caf15ca`, native ARM64 debug build 2026.12.1 (2612000190). Bundle signature and embedded source revision were verified. An actual graphical app, separate profile and isolated Gateway were used with synthetic test credentials.

## Reproduction and results

1. Direct access without credentials was denied by the required trusted-proxy identity header policy. The native app displayed “Could Not Open OpenClaw” with the missing-header diagnostic and the Cloudflare Access / verified Tailscale Serve guidance.
2. The onboarding Check connection probe displayed a generic 10000 ms timeout instead of the intended detailed typed-authentication prompt. This remains an open UX finding.
3. Established a dedicated same-host loopback SSH listener with restricted test credentials and strict host-key checking. Used the supported native control interface to configure the SSH route and local-direct Gateway password. The initial control command returned exit 3, but the settings persisted and the native app subsequently connected.
4. The actual native operator and Node WebSockets connected with password authentication; the onboarding Check connection displayed green “Connected with password”. Next advanced to the AI setup page.
5. Returning to Direct without credentials was denied again for both roles. No Gateway authorization policy was relaxed.

| Local time (UTC+08:00) | Native role | Auth method | Result |
| --- | --- | --- | --- |
| 12:09:29.022 | operator | password | Connected over SSH |
| 12:09:30.390 | node | password | Connected over SSH |
| 12:15:33.086 | node | none | Denied, missing trusted-proxy identity |
| 12:16:03.103 | operator | none | Denied, missing trusted-proxy identity |

The reported outcomes are drawn from actual Gateway connection receipts and the live native GUI. The isolated test used no live Cloudflare or managed Serve ingress. It is not proof of automatic first-run Direct Node provisioning or the full manual GUI recovery sequence. The negative connection-check timeout must still be investigated.

Real before/after screenshots were captured and cropped locally; their publication is pending. No desktop captures, personal information, raw logs or credentials are included here.

## Cleanup

The debug app, isolated Gateway and temporary SSH listener were stopped. The temporary test-only host pin was removed and the original known-hosts file verified byte-identical. Production configuration remained byte-identical and Gateway HTTP health returned 200.

**Assessment:** Current-head native SSH/password recovery and positive onboarding check passed. The detailed negative recovery prompt, live mixed-ingress regression, shared-device metadata compatibility, and full upstream CI are not yet established.
