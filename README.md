# T3N ADK Sandbox — Bounty Submission

Submission for the Superteam Earn bounty "Create Agent ID, claim free tokens, & deploy first RUST contract".

## Summary

- Quickstart authentication against the T3N ADK sandbox: successful.
- Rust to WASM component build of the reference z-tenant-flight contract: successful.
- Contract registration via TenantClient: blocked by a bug in the published @terminal3/t3n-sdk package. The methods documented in the walkthrough, tenant.me and tenant.contracts.register, do not exist on the shipped build.

This repo contains the exact scripts used, the build output, and the evidence for the bug report below.

## 1. Quickstart authentication: success

Command: T3N_API_KEY=*** npx tsx quickstart.ts

Output: Connected as: did:t3n:6168ef0b327d56ecee9203fdaa98f1a3a0794f32

Note: the SDK T3nClient constructor requires trustAnchor set to unsafe_trust_server true, passed explicitly for sandbox/testnet use, otherwise it throws T3nConfigError. The docs present this as optional; in practice it is required for the sandbox to work at all. Also, setEnvironment(testnet) must be called before any client construction.

## 2. Rust contract: compile to a WASM component: success

Commands: curl the z-tenant-flight tarball from github.com/Terminal-3/z-tenant-flight, extract it, run rustup target add wasm32-wasip2, then cargo build --target wasm32-wasip2 --release.

Result: build finished in 13.94s (release profile, optimized). Output artifact: target/wasm32-wasip2/release/z_tenant_flight.wasm, 197275 bytes.

The reference flight-booking contract compiles cleanly to a wasm32-wasip2 component with no modifications.

## 3. Register the contract: docs vs published SDK: bug reproduced

The "Set up dev env" walkthrough instructs constructing a TenantClient and calling await tenant.me() to confirm the client works.

Running this against the real published package throws: TypeError: tenant.me is not a function, at quickstart.ts line 40.

Introspecting the actual shipped class (via Object.getOwnPropertyNames on TenantClient.prototype) confirms .me() does not exist. The real prototype methods are: constructor, requireConfig, admitForOrg, getEnvironment, canonicalName, canonicalNameForTarget, controlPayload, executeControl, executeBusinessContract.

.me() and .contracts.register(), both used in the walkthrough, are not present on the shipped @terminal3/t3n-sdk build. The nearest real methods on TenantClient are executeControl and executeBusinessContract, which are undocumented and not covered by the walkthrough. There is no confirmed way to reach contract registration purely from public docs as of this submission.

### Corroboration: not an isolated repro

Other participants hit the same wall independently, via public comments on the bounty listing:

> Bozhestvenny Silas: "Trying to run this, but stuck at the dev env setup step. The line await tenant.me() keeps throwing an error, and the troubleshooting table has no fix."

> Mateus Schneider: "Quickstart fails in client.handshake() with unsafe_trust_server undefined, and the published @terminal3/t3n-sdk package is obfuscated (minified names, runtime-generated strings)."

### Additional note: SDK is obfuscated

The shipped @terminal3/t3n-sdk (dist/index.esm.js) is minified/obfuscated (hex-named variables, self-decoding string arrays), which makes it impractical to patch around the missing methods or verify the SDK behavior beyond what is observable from the outside. Worth flagging separately from the .me()/.contracts.register() bug itself.

## Files in this repo

- quickstart.ts: the full auth + registration attempt script (API key read from T3N_API_KEY env var, not hardcoded).
- inspect.ts: the introspection script used to confirm TenantClient's real prototype methods.

## Environment

- Node.js + tsx, TypeScript
- Rust (rustup, target wasm32-wasip2), cargo
- @terminal3/t3n-sdk (latest published version as of 2026-08-18)
