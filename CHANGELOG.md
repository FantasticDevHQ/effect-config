# Changelog

## [0.1.10](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.9...v0.1.10) (2026-12-28)


### Bug Fixes

* **doppler:** report credential setup failures with the updated SDK ([#29](https://github.com/FantasticDevHQ/effect-config/issues/29)) ([d4f172e](https://github.com/FantasticDevHQ/effect-config/commit/d4f172eec7e52728f3b078450cb907b4f996cccf))

## [0.1.9](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.8...v0.1.9) (2026-12-28)


### Continuous Integration

* **deps:** bump the github-actions group across 1 directory with 4 updates ([#27](https://github.com/FantasticDevHQ/effect-config/issues/27)) ([b008c53](https://github.com/FantasticDevHQ/effect-config/commit/b008c537fc11068667301b2d971e4d7ca1a85e4a))

## [0.1.8](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.7...v0.1.8) (2026-12-25)


### Continuous Integration

* **runners:** switch public OSS workflows to ubuntu-24.04 and add CI guardrails ([#25](https://github.com/FantasticDevHQ/effect-config/issues/25)) ([5064e63](https://github.com/FantasticDevHQ/effect-config/commit/5064e638ec40fa3adf58ddad62455af241fd8882))

## [0.1.7](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.6...v0.1.7) (2026-12-13)


### Continuous Integration

* **security:** OSS-109 add read-only release credential verification ([#23](https://github.com/FantasticDevHQ/effect-config/issues/23)) ([0472131](https://github.com/FantasticDevHQ/effect-config/commit/0472131146c887306bfba3134bd9b049043c2806))

## [0.1.6](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.5...v0.1.6) (2026-12-12)


### Continuous Integration

* **security:** OSS-101 isolate release App credentials ([#22](https://github.com/FantasticDevHQ/effect-config/issues/22)) ([cf641ff](https://github.com/FantasticDevHQ/effect-config/commit/cf641ffff175a0b73f91a2efdb9cf4c482dacf20))
* **security:** OSS-92 harden contributor workflow ownership ([#20](https://github.com/FantasticDevHQ/effect-config/issues/20)) ([001eb8d](https://github.com/FantasticDevHQ/effect-config/commit/001eb8dea2763ccdb1213d1b44ebb150f212b67e))

## [0.1.5](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.4...v0.1.5) (2026-11-28)


### Continuous Integration

* **standards:** inherit pull request ticket linkage (OSS-60) ([a65ddcc](https://github.com/FantasticDevHQ/effect-config/commit/a65ddcc63a61680b7cc6c7457ba69c1660c2ccdc))
* **standards:** OSS-60 inherit ticket linkage from the pull request ([#18](https://github.com/FantasticDevHQ/effect-config/issues/18)) ([a65ddcc](https://github.com/FantasticDevHQ/effect-config/commit/a65ddcc63a61680b7cc6c7457ba69c1660c2ccdc))

## [0.1.4](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.3...v0.1.4) (2026-11-21)


### Continuous Integration

* **standards:** add the PR standard re-run workflow ([#16](https://github.com/FantasticDevHQ/effect-config/issues/16)) ([7899175](https://github.com/FantasticDevHQ/effect-config/commit/7899175ca1a4090cf19ca65324a1be7b1aa15f64))

## [0.1.3](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.2...v0.1.3) (2026-11-21)


### Continuous Integration

* **standards:** add the issue standard workflow ([#13](https://github.com/FantasticDevHQ/effect-config/issues/13)) ([c41ac87](https://github.com/FantasticDevHQ/effect-config/commit/c41ac879030788a60548107e5081d74e4a205a00))

## [0.1.2](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.1...v0.1.2) (2026-11-21)


### Documentation

* **community:** adopt organization community health defaults ([#11](https://github.com/FantasticDevHQ/effect-config/issues/11)) ([b79a42e](https://github.com/FantasticDevHQ/effect-config/commit/b79a42ecc7013824cc49859a5e58ef175efd975f))


### Continuous Integration

* **release:** OSS-43 make release PRs meet the PR standard ([#14](https://github.com/FantasticDevHQ/effect-config/issues/14)) ([b1835d5](https://github.com/FantasticDevHQ/effect-config/commit/b1835d5ddb2c60799985b28a79c295c5e202b986))

## [0.1.1](https://github.com/FantasticDevHQ/effect-config/compare/v0.1.0...v0.1.1) (2026-11-19)


### Documentation

* **readme:** FORG-156 adopt the OSS README header and quick start ([#7](https://github.com/FantasticDevHQ/effect-config/issues/7)) ([0297ac5](https://github.com/FantasticDevHQ/effect-config/commit/0297ac57b879ac96a3d808a663e1b1dd4b77e0f4))


### Continuous Integration

* **release:** FORG-157 build on the provenance runner and add a recovery path ([#8](https://github.com/FantasticDevHQ/effect-config/issues/8)) ([603b867](https://github.com/FantasticDevHQ/effect-config/commit/603b867a5a34296ef0b64b55e999fedf6479c9e1))
* **release:** FORG-162 automate release PRs and publishing ([#9](https://github.com/FantasticDevHQ/effect-config/issues/9)) ([84f90cd](https://github.com/FantasticDevHQ/effect-config/commit/84f90cdc9284bd918868a97888f8b7c861c566be))

## 0.1.0

First release.

- `defineKeys`: declare each configuration key once with its name, schema, required flag, secret flag and consumers.
- `makeConfig` and `keyConfig`: read the key list as one typed Effect `Config`. Secret keys load as `Redacted`, optional keys as `Option`, and a missing required key fails with a `ConfigError` that names it. An undeclared key is a TypeScript error.
- `effect-config check`: a CLI command that compares a key list module with `.env.example`, prints each `missing:` and `extra:` key, and exits 1 on drift.
- `@fantastic.dev/effect-config/doppler`: an optional Doppler `ConfigProvider` that reads only declared keys, plus `stageToConfig`. Apps that do not import this subpath do not bundle the Doppler client.
