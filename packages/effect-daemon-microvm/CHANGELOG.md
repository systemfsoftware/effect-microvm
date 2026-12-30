# @systemfsoftware/effect-daemon-microvm

## 3.0.0

### Major Changes

- Require Node.js 26 or later. The packages now declare `engines.node` as `>=26.0.0`, the line the workspace tests on.

### Patch Changes

- Updated dependencies:
  - @systemfsoftware/effect-microsandbox@7.0.0

## 2.0.2

### Patch Changes

- Depends on `@systemfsoftware` packages through caret ranges on versions published to npm, so the package installs from the npm registry.

## 2.0.1

Updated dependency @systemfsoftware/effect-microsandbox to 6.1.0

## 2.0.0

Random bytes come from `effect/crypto/SecureRandom`, so this package no longer imports `effect/Crypto`; effect 4.1.0 removed that module, and every earlier release fails with `ERR_MODULE_NOT_FOUND` on effect 4.1. The service the package requires changes from `Crypto` to `SecureRandom`: provide it with `NodeCrypto.layerSecureRandom` from `@effect/platform-node/NodeCrypto`. The `effect` peer range is `^4.1.2`.

This is the first release made from `systemfsoftware/effect-microvm`. The last tags, `@v5.1.1` and `@v1.0.2` in the core repository, predate the move.
