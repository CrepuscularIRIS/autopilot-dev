# Autopilot Dev 0.9.1-autopilot.4 — validation

- Full source regression: 152 suites / 1,586 passing assertions, exit 0 (`node po06/scripts/run-suites.mjs --json`, serial run). An earlier concurrent run with the separate local checkout failed only the browser-dependent verifier; serial rerun passed.
- The host registration fixture uses arbitrary, non-LiteLLM provider/model aliases for advice, independent investigation and independent final review. The tests verify read-only inspection, final-review deduplication, shared-model role classification, optional provider reasoning effort, and actual model-name display.
- Timeline tests verify actual tool-call identity anchoring, response-first preview, and separately collapsed Request. The earlier .3 release passed native DSH unpacked-host and browser fixtures; this update does not claim new paid model inference or a fresh live-browser acceptance run.
- Role configuration is explicit; there is no hardcoded vendor fallback in the public runtime. Unconfigured roles follow the current session model; the narrow output-cutoff recovery adapter is opt-in by provider/model pair.
- Release archive contains the plugin client, generic lens, and runtime source. No private domain library, research preset/integration, session recordings, request logs, credentials, or bundled shell binaries.
