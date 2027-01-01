# Changelog

## [v0.9.0](https://github.com/monkescience/reference-service-go/compare/v0.8.2...v0.9.0) (2027-01-01)

### ⚠ BREAKING CHANGES

- switch to hexagonal layout under internal/core ([4f47ae2](https://github.com/monkescience/reference-service-go/commit/4f47ae2e64495864d8477983f030f50cce2aa738))

### Features

- **observability:** wire opentelemetry tracing ([d498519](https://github.com/monkescience/reference-service-go/commit/d498519923de6f6898764c3db5a7ae4d52533fc7))

### Bug Fixes

- **deps:** update module github.com/jackc/pgx/v5 to v5.14.0 (#235) ([55b107f](https://github.com/monkescience/reference-service-go/commit/55b107f89c7f056f0546b4cb7ab4ef1974944379))
- **deps:** update module github.com/monkescience/testastic to v0.6.0 (#228) ([5e8b66b](https://github.com/monkescience/reference-service-go/commit/5e8b66bf7d5d86c637d39ec0df0f6a2311e45a53))
- **deps:** update module github.com/getkin/kin-openapi to v0.154.0 (#225) ([53cb6b9](https://github.com/monkescience/reference-service-go/commit/53cb6b990963ba2b1478a5c690cc95521c3e012d))
- **deps:** update module go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp to v0.73.0 (#226) ([5cce4e9](https://github.com/monkescience/reference-service-go/commit/5cce4e97a71208d3cc4b05248e09f233c5ddfd53))
- **deps:** update module github.com/oapi-codegen/runtime to v1.10.0 (#222) ([d5ed675](https://github.com/monkescience/reference-service-go/commit/d5ed675092d4f31e97003fe571bc11d7502e61b5))
- **deps:** update module github.com/exaring/otelpgx to v0.14.0 (#221) ([c473eef](https://github.com/monkescience/reference-service-go/commit/c473eef1d40f17be44c5b06600bcf07070df441e))
- **deps:** update testcontainers-go monorepo to v0.45.0 (#219) ([d20a97d](https://github.com/monkescience/reference-service-go/commit/d20a97da1f8928ef730eb41bb76e45ca8fb02f28))
- **deps:** update module go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc to v1.47.0 (#218) ([0432725](https://github.com/monkescience/reference-service-go/commit/0432725f40494cd025feb20531d8da7a1a085b35))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.9.0 (#217) ([1bda52c](https://github.com/monkescience/reference-service-go/commit/1bda52cca930a3353e9623711969aebd825a79a9))
- **deps:** update module github.com/pressly/goose/v3 to v3.30.2 (#216) ([a84ab60](https://github.com/monkescience/reference-service-go/commit/a84ab602fc00cb33dd19e34e463fc074c89f4c24))
- **deps:** update module github.com/jackc/pgx/v5 to v5.13.0 (#213) ([b2a2ae7](https://github.com/monkescience/reference-service-go/commit/b2a2ae79d7f0bf5b8728f16058b876e6a1aff857))
- **deps:** update module github.com/oapi-codegen/runtime to v1.9.1 (#212) ([81050f3](https://github.com/monkescience/reference-service-go/commit/81050f39ecb82fc96c3b476181eeab73593c8a80))
- **deps:** update module go.opentelemetry.io/otel to v1.47.0 [security] (#209) ([cafb5f3](https://github.com/monkescience/reference-service-go/commit/cafb5f3f886f6fdd56bc5ab64ece5b7683246675))
- **deps:** update module go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp to v0.72.0 (#199) ([4285432](https://github.com/monkescience/reference-service-go/commit/428543228a0479511890460382843681969c6fd1))
- **deps:** update module github.com/pressly/goose/v3 to v3.29.0 (#198) ([9d0951c](https://github.com/monkescience/reference-service-go/commit/9d0951c2583a4453161620afe46b7039155bce96))
- **deps:** update module github.com/go-chi/chi/v5 to v5.5.0 (#208) ([8a75d3a](https://github.com/monkescience/reference-service-go/commit/8a75d3ae13353744478047da34518e93ecdd6f24))
- **deps:** update module go.opentelemetry.io/otel/sdk to v1.47.0 [security] (#204) ([b6c2239](https://github.com/monkescience/reference-service-go/commit/b6c22393a1077efc247db43a0fddeac4778eb241))
- **deps:** update module github.com/oapi-codegen/runtime to v1.8.0 (#197) ([316a302](https://github.com/monkescience/reference-service-go/commit/316a302a531052e0225e09e5abf7d2fa3f88de97))
- **deps:** update module github.com/jackc/pgx/v5 to v5.12.0 (#196) ([1ea32c4](https://github.com/monkescience/reference-service-go/commit/1ea32c43e14bee4779d3a04262ddd8cbe3b00874))
- **deps:** update module github.com/getkin/kin-openapi to v0.152.0 (#195) ([ce7f077](https://github.com/monkescience/reference-service-go/commit/ce7f07707c2ff7d0690637500fed2c1088cec3f6))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.8.2 (#193) ([aa6e90b](https://github.com/monkescience/reference-service-go/commit/aa6e90b78e28e686f2e49976a7587e7ef10c8d77))
- **deps:** update module github.com/go-chi/chi/v5 to v5.4.0 [security] (#189) ([fad5044](https://github.com/monkescience/reference-service-go/commit/fad5044f3b914e4abf9963c976d6d61401a15d4b))
- **deps:** update module github.com/getkin/kin-openapi to v0.149.0 [security] (#184) ([b48816c](https://github.com/monkescience/reference-service-go/commit/b48816c0143e25b5d380488b5ae3dc1b54269139))
- **deps:** update module github.com/exaring/otelpgx to v0.13.0 (#185) ([54eb397](https://github.com/monkescience/reference-service-go/commit/54eb39760712013b0da04e471ab1088ddff36c65))
- **deps:** update module github.com/monkescience/vital to v0.7.3 (#171) ([9ffd84e](https://github.com/monkescience/reference-service-go/commit/9ffd84ed1eccc38f5990a6d221e4b013f33699fc))
- **deps:** update module go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc to v1.45.0 [security] (#168) ([c0f42ea](https://github.com/monkescience/reference-service-go/commit/c0f42ea5e5cb7599015590dccda7a19e5aae485c))
- **deps:** update module github.com/monkescience/testastic to v0.4.7 (#170) ([fe8c420](https://github.com/monkescience/reference-service-go/commit/fe8c42065f5eb9dd644a742d4c9e0b9df17395c6))
- **deps:** update module github.com/monkescience/testastic to v0.4.6 (#166) ([fc5db60](https://github.com/monkescience/reference-service-go/commit/fc5db60f5a46a9f23c4032ba80246c959fa10122))
- **deps:** update module github.com/go-chi/chi/v5 to v5.3.2 (#163) ([59ccabc](https://github.com/monkescience/reference-service-go/commit/59ccabcb1db42f3a29d73df9722b978a1c5566f5))
- **deps:** update module github.com/monkescience/vital to v0.7.1 (#164) ([954285b](https://github.com/monkescience/reference-service-go/commit/954285b91203e78eb8540509a0e961664a5194ee))
- **deps:** update module github.com/monkescience/vital to v0.7.0 (#162) ([ac4fa45](https://github.com/monkescience/reference-service-go/commit/ac4fa4514928138f696f8a3e356efa0fe8ccb7c1))
- **deps:** update module github.com/getkin/kin-openapi to v0.146.0 (#159) ([1e9f0b5](https://github.com/monkescience/reference-service-go/commit/1e9f0b5d0434c247f877bb1fe3bb695d9784df68))
- **deps:** update module github.com/pressly/goose/v3 to v3.27.3 (#155) ([d41939b](https://github.com/monkescience/reference-service-go/commit/d41939ba82b5a22290da204e723dd45d8050c579))
- **deps:** update module github.com/getkin/kin-openapi to v0.145.0 (#157) ([b972ba2](https://github.com/monkescience/reference-service-go/commit/b972ba2172c57aea8b70346a22048f67928087f2))
- **deps:** update module github.com/monkescience/testastic to v0.4.1 (#153) ([41abfb7](https://github.com/monkescience/reference-service-go/commit/41abfb788d60165d79470add7aca59bf228903ba))
- **deps:** update module github.com/getkin/kin-openapi to v0.144.0 [security] (#150) ([a703773](https://github.com/monkescience/reference-service-go/commit/a70377335b656c5cc9b779f5fb8f76552a640175))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.8.0 (#149) ([1e90119](https://github.com/monkescience/reference-service-go/commit/1e90119b875b0ba63640ebf933f3fbab39a1cecc))
- **deps:** update module github.com/getkin/kin-openapi to v0.142.0 (#148) ([a18028d](https://github.com/monkescience/reference-service-go/commit/a18028d3b3b30d15f971ec93f5bba0a3997aaf20))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.7.2 (#145) ([9ea651f](https://github.com/monkescience/reference-service-go/commit/9ea651f54a40bd87e6e4365855eb3b47b24c5209))
- **deps:** update module github.com/go-chi/chi/v5 to v5.3.1 (#144) ([6a03695](https://github.com/monkescience/reference-service-go/commit/6a036958cfc67ab444d90689eebdd31a4d5b5a45))
- **deps:** update module github.com/monkescience/testastic to v0.4.0 (#138) ([d2bf125](https://github.com/monkescience/reference-service-go/commit/d2bf12581d32239d6504e58c6c4d903f0b89cf42))
- **deps:** update module github.com/pressly/goose/v3 to v3.27.2 (#141) ([d689efd](https://github.com/monkescience/reference-service-go/commit/d689efd9ea39078ada4f383b6641f35ee1f4ad6c))
- **deps:** update module github.com/jackc/pgx/v5 to v5.10.0 (#137) ([0e9e4eb](https://github.com/monkescience/reference-service-go/commit/0e9e4ebc6ba17b9a157d71d6f37c0b06ca4207c8))
- **deps:** update module go.yaml.in/yaml/v4 to v4.0.0-rc.6 (#134) ([aa74cff](https://github.com/monkescience/reference-service-go/commit/aa74cff82ba7ded7409f5e4da2d5a43db2bd3063))
- **deps:** update module github.com/oapi-codegen/runtime to v1.4.2 (#133) ([0463291](https://github.com/monkescience/reference-service-go/commit/04632919d85df92494b01a087c37c0dfc64452c5))
- **deps:** update opentelemetry-go-contrib monorepo to v0.69.0 (#125) ([f0be9dc](https://github.com/monkescience/reference-service-go/commit/f0be9dc80d3346f1319894107149e4d4f70ee08d))
- **deps:** update module github.com/go-chi/chi/v5 to v5.3.0 (#123) ([0beeed3](https://github.com/monkescience/reference-service-go/commit/0beeed35fcb757cd2b984d1a94cbad4da449aa55))
- **deps:** update module go.yaml.in/yaml/v4 to v4.0.0-rc.5 (#130) ([326c6e8](https://github.com/monkescience/reference-service-go/commit/326c6e8f176b0b6b484e9c3dfe8b7420a5f9f620))
- **deps:** update opentelemetry-go monorepo to v1.44.0 (#124) ([57913e5](https://github.com/monkescience/reference-service-go/commit/57913e545f6ab70af35d41636b652019b6fc6479))
- **deps:** update module github.com/getkin/kin-openapi to v0.140.0 (#127) ([7326514](https://github.com/monkescience/reference-service-go/commit/732651459ba4cbaa1969ea24239c7e2213abb106))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.7.1 (#126) ([d2d3ae1](https://github.com/monkescience/reference-service-go/commit/d2d3ae180e4df55985d440ea42cba1743ae82784))
- **deps:** update module github.com/getkin/kin-openapi to v0.139.0 (#120) ([391db9b](https://github.com/monkescience/reference-service-go/commit/391db9b9d131731a8a7514de582d369aeadf201a))
- **deps:** update module github.com/monkescience/vital to v0.6.0 (#114) ([905f17c](https://github.com/monkescience/reference-service-go/commit/905f17c8ad0d062258ecd2fa6feb1303109138db))
- **deps:** update module github.com/exaring/otelpgx to v0.11.1 (#119) ([3c02b9f](https://github.com/monkescience/reference-service-go/commit/3c02b9f1c21f0c59e08b44f20543727321838729))
- **deps:** update module github.com/oapi-codegen/runtime to v1.4.1 (#118) ([4870fd9](https://github.com/monkescience/reference-service-go/commit/4870fd9da887e5f98f7e50620f0b1cc6436e5726))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.7.0 (#106) ([2d8ad0c](https://github.com/monkescience/reference-service-go/commit/2d8ad0c7c11e5694a59c9c334aa1407fde0a815b))
- **deps:** update module github.com/getkin/kin-openapi to v0.138.0 (#113) ([8a8fa90](https://github.com/monkescience/reference-service-go/commit/8a8fa900e0e2a842d5948052fc9351f6c6bf37f8))
- **deps:** update module github.com/monkescience/testastic to v0.3.5 (#110) ([4e0b4ec](https://github.com/monkescience/reference-service-go/commit/4e0b4ecd340a7762c4e52ceaff9817525fdb8081))
- **deps:** update module github.com/getkin/kin-openapi to v0.137.0 (#86) ([a2cf81f](https://github.com/monkescience/reference-service-go/commit/a2cf81f16fe7ca66586d2343dfd4e72c8657cc81))
- **deps:** update module github.com/pressly/goose/v3 to v3.27.1 (#105) ([8c2c725](https://github.com/monkescience/reference-service-go/commit/8c2c725cf14e6afc6d4f15b1526704da59997c3a))
- **deps:** update module github.com/monkescience/testastic to v0.3.4 (#104) ([6f95b89](https://github.com/monkescience/reference-service-go/commit/6f95b8909d94f8d9792fe5ab6738a68c4a9617d4))
- **deps:** update module github.com/sqlc-dev/sqlc to v1.31.1 (#101) ([1d9045b](https://github.com/monkescience/reference-service-go/commit/1d9045befed59af5b9763465defc4e1bd9117308))
- **deps:** update module github.com/monkescience/vital to v0.5.0 (#100) ([fc51fe0](https://github.com/monkescience/reference-service-go/commit/fc51fe04d6900e3e8db20fc8814ef3e14e68a932))
- **deps:** update testcontainers-go monorepo to v0.42.0 (#95) ([7446531](https://github.com/monkescience/reference-service-go/commit/744653138cde4e68f558152662fa7ea4d2876fb4))
- **deps:** update module github.com/monkescience/testastic to v0.3.0 (#98) ([adb9e51](https://github.com/monkescience/reference-service-go/commit/adb9e51b47bb28705a6f4aef14ccbe1daef9afd9))
- **deps:** update module go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp to v0.68.0 (#94) ([19d74a7](https://github.com/monkescience/reference-service-go/commit/19d74a7fd05cf49139ac5321a62586c51317ae17))
- **deps:** update module github.com/jackc/pgx/v5 to v5.9.2 [security] (#92) ([340c1b0](https://github.com/monkescience/reference-service-go/commit/340c1b0c1cb468f030d7eeb3aa05f0badf68cacb))

## [v0.8.2](https://github.com/monkescience/reference-service-go/compare/v0.8.1...v0.8.2) (2026-04-10)

### Features

- **ids:** use UUIDv7 for import and catch IDs ([a11081b](https://github.com/monkescience/reference-service-go/commit/a11081bd7804c38a19365d7837e3002c0f180350))
### Bug Fixes

- **build:** standardize service build flags ([903b3ed](https://github.com/monkescience/reference-service-go/commit/903b3ed50bae032502b8109f27a36ed3818ac449))

## [v0.8.1](https://github.com/monkescience/reference-service-go/compare/v0.8.0...v0.8.1) (2026-04-09)

### Bug Fixes

- **generate:** align oapi-codegen toolchain dependencies ([de90c10](https://github.com/monkescience/reference-service-go/commit/de90c107ad7338f96aa65f22c6ad514eb93f2f34))
- **deps:** update module github.com/oapi-codegen/runtime to v1.4.0 (#76) ([ac9012d](https://github.com/monkescience/reference-service-go/commit/ac9012d2659930984148deec33bb8f235aa8f537))
- **deps:** update module github.com/monkescience/vital to v0.4.0 (#74) ([2370a1c](https://github.com/monkescience/reference-service-go/commit/2370a1c7b622956243be2ea338d1e8a52eafcf6c))
- **deps:** update module github.com/getkin/kin-openapi to v0.135.0 (#84) ([b26b6c1](https://github.com/monkescience/reference-service-go/commit/b26b6c15a86d119abeeac8f73c61c1f008150989))
- **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.6.0 (#75) ([3328793](https://github.com/monkescience/reference-service-go/commit/3328793c3ae58d6ff66dc964cc63c70c53c0f66a))
- **deps:** update module github.com/getkin/kin-openapi to v0.134.0 (#73) ([e721a36](https://github.com/monkescience/reference-service-go/commit/e721a365fd36f547f6aa219b3a35fd00bbe0eaa4))
- **chart:** separate image tags from chart metadata ([ddab73c](https://github.com/monkescience/reference-service-go/commit/ddab73c85048865aa33fb0734c852efe6575ba16))

## [v0.8.0](https://github.com/monkescience/reference-service-go/compare/0.7.0...v0.8.0) (2026-04-09)

### ⚠ BREAKING CHANGES

- **api:** consolidate reference API and persist catches ([73a934c](https://github.com/monkescience/reference-service-go/commit/73a934c1ad1be555525eefa003d02ece44a70a36))
### Features

- **api:** consolidate reference API and persist catches ([73a934c](https://github.com/monkescience/reference-service-go/commit/73a934c1ad1be555525eefa003d02ece44a70a36))
- **config:** add server port config and align test tooling ([29d16b0](https://github.com/monkescience/reference-service-go/commit/29d16b048f576a05b831f158dd6b29f0fc699129))
- decouple migrations from service startup for K8s PreSync hook ([581f8ca](https://github.com/monkescience/reference-service-go/commit/581f8caae7bb86e15dc05db1e3b43124db41c409))
- add PokeAPI import, Pokeball gacha, and PostgreSQL persistence ([896cf65](https://github.com/monkescience/reference-service-go/commit/896cf65cbd8cfd16592cc026d8ac042e0959f80a))
- add Pokemon import API with OpenAPI-first design ([3c9dda6](https://github.com/monkescience/reference-service-go/commit/3c9dda6e780a33adfc3b4594a93a3584ff59c3d6))
- **ci:** migrate from release-please to yeet ([2f87154](https://github.com/monkescience/reference-service-go/commit/2f87154627f72fa20bcd3735120b88f17baee66b))
### Bug Fixes

- **tests:** clean up postgres before TestMain exit ([30cee5e](https://github.com/monkescience/reference-service-go/commit/30cee5ebc529ab1cde5c4176712c01bd984da695))

## [0.7.0](https://github.com/monkescience/reference-service-go/compare/0.6.0...0.7.0) (2025-12-12)


### Features

* **build,ci:** add Mage build tool, linting config, and initial tests ([6965c8a](https://github.com/monkescience/reference-service-go/commit/6965c8af85aa3a39aeef8292d3439707a0ed389c))
* **order:** add country support in order ID and enhance API responses ([ba759c3](https://github.com/monkescience/reference-service-go/commit/ba759c364b78d6b7fbc2229b840ab186f5bb89cb))
* **ui:** add dark mode toggle, improve styling consistency, and optimize responsiveness ([5c8e6e2](https://github.com/monkescience/reference-service-go/commit/5c8e6e2a4945f75ee5a1df323807f70d692624c5))
* **ui:** add instance dashboard with HTMX and dynamic tile updates ([b0394a8](https://github.com/monkescience/reference-service-go/commit/b0394a8dc302b31cd5b1ba70e64fa091becc9940))

## [0.6.0](https://github.com/monkescience/reference-service-go/compare/0.5.2...0.6.0) (2025-11-15)


### Features

* **release:** add force-release trigger file ([4f3f4d7](https://github.com/monkescience/reference-service-go/commit/4f3f4d745bd38bfc56228a125cf5e53c34d50797))

## [0.5.2](https://github.com/monkescience/reference-service-go/compare/0.5.1...0.5.2) (2025-11-08)


### Bug Fixes

* **ci:** update Helm push target to use HELM_REPOSITORY ([df41bdb](https://github.com/monkescience/reference-service-go/commit/df41bdb0b88cb04a33ad3c6980ce928bb26b10de))

## [0.5.1](https://github.com/monkescience/reference-service-go/compare/0.5.0...0.5.1) (2025-11-08)


### Bug Fixes

* **deps:** update module github.com/getkin/kin-openapi to v0.133.0 ([#33](https://github.com/monkescience/reference-service-go/issues/33)) ([7750519](https://github.com/monkescience/reference-service-go/commit/7750519e5ef468b5b641ed1a38d6cc6c2466fbdf))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.3 ([#32](https://github.com/monkescience/reference-service-go/issues/32)) ([21fa9d3](https://github.com/monkescience/reference-service-go/commit/21fa9d3e95c3c2e0d45f120244bc0eb430273ac2))
* **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.5.0 ([#23](https://github.com/monkescience/reference-service-go/issues/23)) ([1c84735](https://github.com/monkescience/reference-service-go/commit/1c84735ba7a65717b1f04edbef3db208c8e05e78))
* **deps:** update module github.com/oapi-codegen/oapi-codegen/v2 to v2.5.1 ([#47](https://github.com/monkescience/reference-service-go/issues/47)) ([4fa4268](https://github.com/monkescience/reference-service-go/commit/4fa42684b29b2299a1ae2b0fac32b56796369adb))
* **deps:** update module github.com/oapi-codegen/runtime to v1.1.2 ([#22](https://github.com/monkescience/reference-service-go/issues/22)) ([69f0efa](https://github.com/monkescience/reference-service-go/commit/69f0efaaea9dba08661de8077083c691c5854eaf))
* **deps:** update module github.com/prometheus/client_golang to v1.23.0 ([#25](https://github.com/monkescience/reference-service-go/issues/25)) ([e89651e](https://github.com/monkescience/reference-service-go/commit/e89651e4de6a64298b4442033e10d9864a641ba3))
* **deps:** update module github.com/prometheus/client_golang to v1.23.1 ([#35](https://github.com/monkescience/reference-service-go/issues/35)) ([19a9f67](https://github.com/monkescience/reference-service-go/commit/19a9f677f9d709d55fedd22e1292e6ae01e5f852))
* **deps:** update module github.com/prometheus/client_golang to v1.23.2 ([#37](https://github.com/monkescience/reference-service-go/issues/37)) ([8725711](https://github.com/monkescience/reference-service-go/commit/8725711419e02e4904d45894156961f2a0fdfc08))

## [0.5.0](https://github.com/monkescience/reference-service-go/compare/0.4.0...0.5.0) (2025-07-11)


### Features

* **ci:** add secrets for GitOps app private key in eu-central-1-prod deployment ([841a47b](https://github.com/monkescience/reference-service-go/commit/841a47b3515c3e00ecf0d89f0164c4e64bd2464f))
* **ci:** add support for GitOps app private key in workflows ([aa6d615](https://github.com/monkescience/reference-service-go/commit/aa6d615ff8a199b9a92aab23876be834c3c8237e))

## [0.4.0](https://github.com/monkescience/reference-service-go/compare/0.3.0...0.4.0) (2025-07-11)


### Features

* add Dockerfile and go.sum for service containerization ([173a832](https://github.com/monkescience/reference-service-go/commit/173a8320ba25a016e2ea45aac4a1c34c2ca09a4a))
* add initial service ([d7c230b](https://github.com/monkescience/reference-service-go/commit/d7c230b997b08b0944437bbdf8ac292f8c324f6b))
* add renovate config and github action setup ([47d0d76](https://github.com/monkescience/reference-service-go/commit/47d0d766e176b588c76abd18b5f4008caad43b6c))
* **build:** add multi-platform build support to Dockerfile and update build-sync workflow ([7e2607b](https://github.com/monkescience/reference-service-go/commit/7e2607be7eed098ff36030b027adf0160d2a451d))
* **ci:** add GitHub Actions workflow for building Docker image and syncing GitOps ([8dd68c9](https://github.com/monkescience/reference-service-go/commit/8dd68c9179016c373d847ffbee8587d59834c7fd))
* **ci:** add GitHub App token generation to release-please workflow ([1825f89](https://github.com/monkescience/reference-service-go/commit/1825f895adf109b790123405fccd85096fa62092))
* **ci:** add kustomize validation and release-please workflows ([bbd6195](https://github.com/monkescience/reference-service-go/commit/bbd6195741aa65b1e8857343a2db08ffe8ab24f8))
* **ci:** grant package write permissions in release-please workflow ([bd55243](https://github.com/monkescience/reference-service-go/commit/bd55243f669a380be0a8376de7c6a42b5c6cbd87))
* **ci:** modularize deployment workflows and add eu-central-1-prod deployment ([eca4a2c](https://github.com/monkescience/reference-service-go/commit/eca4a2cc0388b411bc5acb460cfc2c4276e4c768))
* **ci:** rename build.yaml to build-sync.yaml and update Kustomize download URL ([e413ea2](https://github.com/monkescience/reference-service-go/commit/e413ea209fb82eee60e24217cb315aa1224a8e79))
* **ci:** update Kustomize download method to use executable directly ([1a150ff](https://github.com/monkescience/reference-service-go/commit/1a150ff2f52e57bdaf141d7f181ba032d1ed5354))
* **ci:** update Kustomize version format and change download method to use tar.gz ([c8e1547](https://github.com/monkescience/reference-service-go/commit/c8e1547fe2e5a4024dd50186d81c75b42be764ed))
* **deployment:** add Kubernetes deployment, service, HPA, and kustomization for reference service ([480c000](https://github.com/monkescience/reference-service-go/commit/480c000dd2c0d4e1a2b2c491689e98b53e83270b))
* **kustomization:** add PodDisruptionBudget and update deployment configuration ([cbc4627](https://github.com/monkescience/reference-service-go/commit/cbc46277800775c8487bf36e0b5a6e2edbe333b2))
* **kustomization:** update apiVersion and restructure resource patches in kustomization.yaml ([2b04902](https://github.com/monkescience/reference-service-go/commit/2b049021e5c149d87207fcbaa55e4b0ec2e941ca))
* **kustomization:** update labels and image tags for deployment resources ([e170a3a](https://github.com/monkescience/reference-service-go/commit/e170a3a08775d9871adc035463697cb10756c35a))
* **metrics:** add HTTP response time metrics and health check API ([454dcba](https://github.com/monkescience/reference-service-go/commit/454dcba865664dfe68344a44fa00f148a9081d88))
* **namespace:** add ambient mode label to reference-service-go namespace ([5bc5e3a](https://github.com/monkescience/reference-service-go/commit/5bc5e3aa9df73a9ec3679a7d813d05a2f174eea5))
* update renovate config to use semantic commits ([9a6f371](https://github.com/monkescience/reference-service-go/commit/9a6f371f269cac1ae9106c8d1281583708e36cf8))


### Bug Fixes

* **build-sync:** enable push trigger for main branch ([9bc5401](https://github.com/monkescience/reference-service-go/commit/9bc540154858a58ac54e34d7657780f69cd9709f))
* **build-sync:** set git user configuration for GitOps app ([2b61f08](https://github.com/monkescience/reference-service-go/commit/2b61f088da64e0b64e5c1c89c21c48f83903db99))
* **build-sync:** update app-id reference to use vars and clean up git config commands ([17f854b](https://github.com/monkescience/reference-service-go/commit/17f854b6d0c8fdcb5ef50975f1c7801cde600429))
* **ci:** correct extraction command for Kustomize tar.gz file ([12346f8](https://github.com/monkescience/reference-service-go/commit/12346f8358ac44b1dcd8ca349dd5354963553ae0))
* **deployment:** remove cpu limit and increase memeory limit ([c0c9fb0](https://github.com/monkescience/reference-service-go/commit/c0c9fb05a48f0efe67402a42861b3ae670b30292))
* **deps:** update module github.com/getkin/kin-openapi to v0.131.0 [security] ([#2](https://github.com/monkescience/reference-service-go/issues/2)) ([5c7ddfa](https://github.com/monkescience/reference-service-go/commit/5c7ddfa43cd5fdc352eb4a6bec860ea1b7521a51))
* **deps:** update module github.com/getkin/kin-openapi to v0.132.0 ([#6](https://github.com/monkescience/reference-service-go/issues/6)) ([5512cbd](https://github.com/monkescience/reference-service-go/commit/5512cbd3268b37be628618146ec19c94d03f0957))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.1 ([#4](https://github.com/monkescience/reference-service-go/issues/4)) ([945a6c9](https://github.com/monkescience/reference-service-go/commit/945a6c9b3a7061bb7e6224857f6164cde26d1426))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.2 [security] ([#13](https://github.com/monkescience/reference-service-go/issues/13)) ([1e8690e](https://github.com/monkescience/reference-service-go/commit/1e8690e41e8c5cf1875ab386271d90faad03f77b))
* **deps:** update module github.com/oklog/ulid/v2 to v2.1.1 ([#7](https://github.com/monkescience/reference-service-go/issues/7)) ([2545f7e](https://github.com/monkescience/reference-service-go/commit/2545f7edd01f6eefc8cf36c842730fff8b90f791))
* **kustomization:** set includeSelectors to false ([1b1d9a3](https://github.com/monkescience/reference-service-go/commit/1b1d9a30d6edc00955851473e3208e68d07aaacf))
* **kustomization:** update label addition to include --without-selector flag ([0fe363b](https://github.com/monkescience/reference-service-go/commit/0fe363b7d86f95db09efd86a1c479fd4ad8e7886))
* **pdb:** reduce minAvailable to 50% for reference-service-go ([e5d3263](https://github.com/monkescience/reference-service-go/commit/e5d32630a7b8975dee61dbc55cfff925f60af859))
* **release-please:** disable inclusion of 'v' prefix in tags ([0af3286](https://github.com/monkescience/reference-service-go/commit/0af32864102e4f4b276a9606bd0f8928f2735e7b))
* **release-please:** remove draft mode from configuration ([b48a308](https://github.com/monkescience/reference-service-go/commit/b48a3082488cf50cb2ed7f1e7d6b793ee81abb50))

## [0.3.0](https://github.com/monkescience/reference-service-go/compare/v0.2.0...v0.3.0) (2025-07-11)


### Features

* add Dockerfile and go.sum for service containerization ([173a832](https://github.com/monkescience/reference-service-go/commit/173a8320ba25a016e2ea45aac4a1c34c2ca09a4a))
* add initial service ([d7c230b](https://github.com/monkescience/reference-service-go/commit/d7c230b997b08b0944437bbdf8ac292f8c324f6b))
* add renovate config and github action setup ([47d0d76](https://github.com/monkescience/reference-service-go/commit/47d0d766e176b588c76abd18b5f4008caad43b6c))
* **build:** add multi-platform build support to Dockerfile and update build-sync workflow ([7e2607b](https://github.com/monkescience/reference-service-go/commit/7e2607be7eed098ff36030b027adf0160d2a451d))
* **ci:** add GitHub Actions workflow for building Docker image and syncing GitOps ([8dd68c9](https://github.com/monkescience/reference-service-go/commit/8dd68c9179016c373d847ffbee8587d59834c7fd))
* **ci:** add GitHub App token generation to release-please workflow ([1825f89](https://github.com/monkescience/reference-service-go/commit/1825f895adf109b790123405fccd85096fa62092))
* **ci:** add kustomize validation and release-please workflows ([bbd6195](https://github.com/monkescience/reference-service-go/commit/bbd6195741aa65b1e8857343a2db08ffe8ab24f8))
* **ci:** grant package write permissions in release-please workflow ([bd55243](https://github.com/monkescience/reference-service-go/commit/bd55243f669a380be0a8376de7c6a42b5c6cbd87))
* **ci:** modularize deployment workflows and add eu-central-1-prod deployment ([eca4a2c](https://github.com/monkescience/reference-service-go/commit/eca4a2cc0388b411bc5acb460cfc2c4276e4c768))
* **ci:** rename build.yaml to build-sync.yaml and update Kustomize download URL ([e413ea2](https://github.com/monkescience/reference-service-go/commit/e413ea209fb82eee60e24217cb315aa1224a8e79))
* **ci:** update Kustomize download method to use executable directly ([1a150ff](https://github.com/monkescience/reference-service-go/commit/1a150ff2f52e57bdaf141d7f181ba032d1ed5354))
* **ci:** update Kustomize version format and change download method to use tar.gz ([c8e1547](https://github.com/monkescience/reference-service-go/commit/c8e1547fe2e5a4024dd50186d81c75b42be764ed))
* **deployment:** add Kubernetes deployment, service, HPA, and kustomization for reference service ([480c000](https://github.com/monkescience/reference-service-go/commit/480c000dd2c0d4e1a2b2c491689e98b53e83270b))
* **kustomization:** add PodDisruptionBudget and update deployment configuration ([cbc4627](https://github.com/monkescience/reference-service-go/commit/cbc46277800775c8487bf36e0b5a6e2edbe333b2))
* **kustomization:** update apiVersion and restructure resource patches in kustomization.yaml ([2b04902](https://github.com/monkescience/reference-service-go/commit/2b049021e5c149d87207fcbaa55e4b0ec2e941ca))
* **kustomization:** update labels and image tags for deployment resources ([e170a3a](https://github.com/monkescience/reference-service-go/commit/e170a3a08775d9871adc035463697cb10756c35a))
* **metrics:** add HTTP response time metrics and health check API ([454dcba](https://github.com/monkescience/reference-service-go/commit/454dcba865664dfe68344a44fa00f148a9081d88))
* **namespace:** add ambient mode label to reference-service-go namespace ([5bc5e3a](https://github.com/monkescience/reference-service-go/commit/5bc5e3aa9df73a9ec3679a7d813d05a2f174eea5))
* update renovate config to use semantic commits ([9a6f371](https://github.com/monkescience/reference-service-go/commit/9a6f371f269cac1ae9106c8d1281583708e36cf8))


### Bug Fixes

* **build-sync:** enable push trigger for main branch ([9bc5401](https://github.com/monkescience/reference-service-go/commit/9bc540154858a58ac54e34d7657780f69cd9709f))
* **build-sync:** set git user configuration for GitOps app ([2b61f08](https://github.com/monkescience/reference-service-go/commit/2b61f088da64e0b64e5c1c89c21c48f83903db99))
* **build-sync:** update app-id reference to use vars and clean up git config commands ([17f854b](https://github.com/monkescience/reference-service-go/commit/17f854b6d0c8fdcb5ef50975f1c7801cde600429))
* **ci:** correct extraction command for Kustomize tar.gz file ([12346f8](https://github.com/monkescience/reference-service-go/commit/12346f8358ac44b1dcd8ca349dd5354963553ae0))
* **deployment:** remove cpu limit and increase memeory limit ([c0c9fb0](https://github.com/monkescience/reference-service-go/commit/c0c9fb05a48f0efe67402a42861b3ae670b30292))
* **deps:** update module github.com/getkin/kin-openapi to v0.131.0 [security] ([#2](https://github.com/monkescience/reference-service-go/issues/2)) ([5c7ddfa](https://github.com/monkescience/reference-service-go/commit/5c7ddfa43cd5fdc352eb4a6bec860ea1b7521a51))
* **deps:** update module github.com/getkin/kin-openapi to v0.132.0 ([#6](https://github.com/monkescience/reference-service-go/issues/6)) ([5512cbd](https://github.com/monkescience/reference-service-go/commit/5512cbd3268b37be628618146ec19c94d03f0957))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.1 ([#4](https://github.com/monkescience/reference-service-go/issues/4)) ([945a6c9](https://github.com/monkescience/reference-service-go/commit/945a6c9b3a7061bb7e6224857f6164cde26d1426))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.2 [security] ([#13](https://github.com/monkescience/reference-service-go/issues/13)) ([1e8690e](https://github.com/monkescience/reference-service-go/commit/1e8690e41e8c5cf1875ab386271d90faad03f77b))
* **deps:** update module github.com/oklog/ulid/v2 to v2.1.1 ([#7](https://github.com/monkescience/reference-service-go/issues/7)) ([2545f7e](https://github.com/monkescience/reference-service-go/commit/2545f7edd01f6eefc8cf36c842730fff8b90f791))
* **kustomization:** set includeSelectors to false ([1b1d9a3](https://github.com/monkescience/reference-service-go/commit/1b1d9a30d6edc00955851473e3208e68d07aaacf))
* **kustomization:** update label addition to include --without-selector flag ([0fe363b](https://github.com/monkescience/reference-service-go/commit/0fe363b7d86f95db09efd86a1c479fd4ad8e7886))
* **pdb:** reduce minAvailable to 50% for reference-service-go ([e5d3263](https://github.com/monkescience/reference-service-go/commit/e5d32630a7b8975dee61dbc55cfff925f60af859))
* **release-please:** remove draft mode from configuration ([b48a308](https://github.com/monkescience/reference-service-go/commit/b48a3082488cf50cb2ed7f1e7d6b793ee81abb50))

## [0.2.0](https://github.com/monkescience/reference-service-go/compare/v0.1.0...v0.2.0) (2025-07-11)


### Features

* add Dockerfile and go.sum for service containerization ([173a832](https://github.com/monkescience/reference-service-go/commit/173a8320ba25a016e2ea45aac4a1c34c2ca09a4a))
* add initial service ([d7c230b](https://github.com/monkescience/reference-service-go/commit/d7c230b997b08b0944437bbdf8ac292f8c324f6b))
* add renovate config and github action setup ([47d0d76](https://github.com/monkescience/reference-service-go/commit/47d0d766e176b588c76abd18b5f4008caad43b6c))
* **build:** add multi-platform build support to Dockerfile and update build-sync workflow ([7e2607b](https://github.com/monkescience/reference-service-go/commit/7e2607be7eed098ff36030b027adf0160d2a451d))
* **ci:** add GitHub Actions workflow for building Docker image and syncing GitOps ([8dd68c9](https://github.com/monkescience/reference-service-go/commit/8dd68c9179016c373d847ffbee8587d59834c7fd))
* **ci:** add GitHub App token generation to release-please workflow ([1825f89](https://github.com/monkescience/reference-service-go/commit/1825f895adf109b790123405fccd85096fa62092))
* **ci:** add kustomize validation and release-please workflows ([bbd6195](https://github.com/monkescience/reference-service-go/commit/bbd6195741aa65b1e8857343a2db08ffe8ab24f8))
* **ci:** modularize deployment workflows and add eu-central-1-prod deployment ([eca4a2c](https://github.com/monkescience/reference-service-go/commit/eca4a2cc0388b411bc5acb460cfc2c4276e4c768))
* **ci:** rename build.yaml to build-sync.yaml and update Kustomize download URL ([e413ea2](https://github.com/monkescience/reference-service-go/commit/e413ea209fb82eee60e24217cb315aa1224a8e79))
* **ci:** update Kustomize download method to use executable directly ([1a150ff](https://github.com/monkescience/reference-service-go/commit/1a150ff2f52e57bdaf141d7f181ba032d1ed5354))
* **ci:** update Kustomize version format and change download method to use tar.gz ([c8e1547](https://github.com/monkescience/reference-service-go/commit/c8e1547fe2e5a4024dd50186d81c75b42be764ed))
* **deployment:** add Kubernetes deployment, service, HPA, and kustomization for reference service ([480c000](https://github.com/monkescience/reference-service-go/commit/480c000dd2c0d4e1a2b2c491689e98b53e83270b))
* **kustomization:** add PodDisruptionBudget and update deployment configuration ([cbc4627](https://github.com/monkescience/reference-service-go/commit/cbc46277800775c8487bf36e0b5a6e2edbe333b2))
* **kustomization:** update apiVersion and restructure resource patches in kustomization.yaml ([2b04902](https://github.com/monkescience/reference-service-go/commit/2b049021e5c149d87207fcbaa55e4b0ec2e941ca))
* **kustomization:** update labels and image tags for deployment resources ([e170a3a](https://github.com/monkescience/reference-service-go/commit/e170a3a08775d9871adc035463697cb10756c35a))
* **metrics:** add HTTP response time metrics and health check API ([454dcba](https://github.com/monkescience/reference-service-go/commit/454dcba865664dfe68344a44fa00f148a9081d88))
* **namespace:** add ambient mode label to reference-service-go namespace ([5bc5e3a](https://github.com/monkescience/reference-service-go/commit/5bc5e3aa9df73a9ec3679a7d813d05a2f174eea5))
* update renovate config to use semantic commits ([9a6f371](https://github.com/monkescience/reference-service-go/commit/9a6f371f269cac1ae9106c8d1281583708e36cf8))


### Bug Fixes

* **build-sync:** enable push trigger for main branch ([9bc5401](https://github.com/monkescience/reference-service-go/commit/9bc540154858a58ac54e34d7657780f69cd9709f))
* **build-sync:** set git user configuration for GitOps app ([2b61f08](https://github.com/monkescience/reference-service-go/commit/2b61f088da64e0b64e5c1c89c21c48f83903db99))
* **build-sync:** update app-id reference to use vars and clean up git config commands ([17f854b](https://github.com/monkescience/reference-service-go/commit/17f854b6d0c8fdcb5ef50975f1c7801cde600429))
* **ci:** correct extraction command for Kustomize tar.gz file ([12346f8](https://github.com/monkescience/reference-service-go/commit/12346f8358ac44b1dcd8ca349dd5354963553ae0))
* **deployment:** remove cpu limit and increase memeory limit ([c0c9fb0](https://github.com/monkescience/reference-service-go/commit/c0c9fb05a48f0efe67402a42861b3ae670b30292))
* **deps:** update module github.com/getkin/kin-openapi to v0.131.0 [security] ([#2](https://github.com/monkescience/reference-service-go/issues/2)) ([5c7ddfa](https://github.com/monkescience/reference-service-go/commit/5c7ddfa43cd5fdc352eb4a6bec860ea1b7521a51))
* **deps:** update module github.com/getkin/kin-openapi to v0.132.0 ([#6](https://github.com/monkescience/reference-service-go/issues/6)) ([5512cbd](https://github.com/monkescience/reference-service-go/commit/5512cbd3268b37be628618146ec19c94d03f0957))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.1 ([#4](https://github.com/monkescience/reference-service-go/issues/4)) ([945a6c9](https://github.com/monkescience/reference-service-go/commit/945a6c9b3a7061bb7e6224857f6164cde26d1426))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.2 [security] ([#13](https://github.com/monkescience/reference-service-go/issues/13)) ([1e8690e](https://github.com/monkescience/reference-service-go/commit/1e8690e41e8c5cf1875ab386271d90faad03f77b))
* **deps:** update module github.com/oklog/ulid/v2 to v2.1.1 ([#7](https://github.com/monkescience/reference-service-go/issues/7)) ([2545f7e](https://github.com/monkescience/reference-service-go/commit/2545f7edd01f6eefc8cf36c842730fff8b90f791))
* **kustomization:** set includeSelectors to false ([1b1d9a3](https://github.com/monkescience/reference-service-go/commit/1b1d9a30d6edc00955851473e3208e68d07aaacf))
* **kustomization:** update label addition to include --without-selector flag ([0fe363b](https://github.com/monkescience/reference-service-go/commit/0fe363b7d86f95db09efd86a1c479fd4ad8e7886))
* **pdb:** reduce minAvailable to 50% for reference-service-go ([e5d3263](https://github.com/monkescience/reference-service-go/commit/e5d32630a7b8975dee61dbc55cfff925f60af859))
