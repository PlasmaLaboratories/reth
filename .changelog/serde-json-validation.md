---
reth: patch
---

Update serde_json to 1.0.157 to fix RUSTSEC-2026-0649, where deserializing RawValue from an untrusted map could bypass JSON validation.
