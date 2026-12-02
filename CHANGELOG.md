# Changelog

## [0.3.4](https://github.com/Dynatrace/feature-management-sdk-proxy/compare/v0.3.3...v0.3.4) (2026-12-02)


### 🐛 Bug Fixes

* **deps:** bump golang from 1.26-alpine to 1.27-alpine in the minor-and-patch group ([#56](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/56)) ([087df9a](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/087df9a24334d1622d6b20fb34d5fd964732d6e9))


### 🧹 Chore

* fix ci dead-end if no releases ([#54](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/54)) ([6742d9b](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/6742d9b66b46a9b1dbafa749840b2883ab6debfe))

## [0.3.3](https://github.com/Dynatrace/feature-management-sdk-proxy/compare/v0.3.2...v0.3.3) (2026-11-12)


### 🐛 Bug Fixes

* Parse both the origin and url formats for SSE. ([#41](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/41)) ([3636bbc](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/3636bbcb0d38b2aaade997bf156b3d15667ff98f))
* Update parsing and refactor logic ([#43](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/43)) ([a8938ee](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/a8938ee0312d866f3e5f5b7ca104e04cf6d36f00))

## [0.3.2](https://github.com/Dynatrace/feature-management-sdk-proxy/compare/v0.3.1...v0.3.2) (2026-11-09)


### ✨ New Features

* **chart:** template per-environment values and make the test pod optional ([#39](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/39)) ([9e570b0](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/9e570b0ed0ba46ef6471c772d9a733629f49ad71))

## [0.3.1](https://github.com/Dynatrace/feature-management-sdk-proxy/compare/v0.3.0...v0.3.1) (2026-11-06)


### ✨ New Features

* **chart:** template image.registry ([#38](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/38)) ([36c6e07](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/36c6e079c58d59f5b815f46930f2659728578563))


### 🐛 Bug Fixes

* create releases as non-prerelease so they are marked latest ([#36](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/36)) ([05fa857](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/05fa857440163217fc19493a5648085764ab9da7))


### 🧹 Chore

* **deps:** bump github.com/go-jose/go-jose/v4 from 4.1.4 to 4.1.6 ([#34](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/34)) ([51a7f8c](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/51a7f8c8d0c922467f483a9d86ca24c509c106b3))
* **deps:** bump go.opentelemetry.io/otel/exporters/otlp/otlptrace from 1.43.0 to 1.45.0 ([#26](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/26)) ([509ccc2](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/509ccc22fe33a0a919f4f5da07cb7c9937f3b4b7))
* **deps:** bump go.opentelemetry.io/otel/sdk from 1.44.0 to 1.45.0 ([#25](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/25)) ([a3ba0c5](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/a3ba0c56b95f46bea615acae67b3d03355d0681e))
* **deps:** bump google.golang.org/grpc from 1.83.1 to 1.83.2 ([#22](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/22)) ([001b799](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/001b7990b07b08318eabc3ac11ee56a0f1f37590))

## [0.3.0](https://github.com/Dynatrace/feature-management-sdk-proxy/compare/v0.2.0...v0.3.0) (2026-11-04)


### ⚠ BREAKING CHANGES

* generic blob store compatibility ([#29](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/29))

### ✨ New Features

* add banner ([#14](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/14)) ([324c261](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/324c2618b2da03b2cda16aad4b5a05629d00d62f))
* add helm chart ([#28](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/28)) ([1221c5e](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/1221c5ebb665707318a088d704d92b1a20a1411c))
* ensure that polling updates are redistributed. ([#32](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/32)) ([89a0863](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/89a0863ad0e4f87cc82d5dad34b367004a5826a5))
* generic blob store compatibility ([#29](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/29)) ([a0bf40a](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/a0bf40ad874750df42bb869a923700c7c12c097a))


### 🧹 Chore

* **deps:** bump github.com/quic-go/quic-go from 0.59.0 to 0.59.1 ([#15](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/15)) ([ec0cab2](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/ec0cab2107760e9694dd003b84bde92029252eeb))
* **deps:** bump golang.org/x/crypto from 0.51.0 to 0.52.0 ([#18](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/18)) ([6ef6e4f](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/6ef6e4f009fe1325f9aaab30be8a22c82b50677f))
* **deps:** bump golang.org/x/net from 0.54.0 to 0.55.0 ([#16](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/16)) ([cee9465](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/cee94654526062ec92b1f9b5372d950b208a0f49))
* **deps:** bump google.golang.org/grpc from 1.81.1 to 1.83.1 ([#21](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/21)) ([5d7e3ba](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/5d7e3bad6d5dfb81f032938bcfc6eac2937673f3))
* exclude generated CHANGELOG.md from markdownlint ([b4bfe76](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/b4bfe769f7b0d7258f46c56da36a910b98bea761))
* upgrade docker/login-action to node24 ([@v4](https://github.com/v4)), ref: ASDY-27739 ([#23](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/23)) ([7ba4869](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/7ba4869862d2cfbcd4ea8c5a545f8c24b33278ac))
* upgrade GitHub Actions to Node 24 compatible versions ([#17](https://github.com/Dynatrace/feature-management-sdk-proxy/issues/17)) ([13a6ff8](https://github.com/Dynatrace/feature-management-sdk-proxy/commit/13a6ff86388ebdfc20f7bd6371d60511a0d62ff4))
