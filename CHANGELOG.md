# Changelog

## [0.10.3](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.10.2...v0.10.3) (2027-01-02)


### Dependencies

* **deps:** lock file maintenance ([#322](https://github.com/TimSchoenle/discord-alertmanager/issues/322)) ([efab1e1](https://github.com/TimSchoenle/discord-alertmanager/commit/efab1e1097d1a3505edc66609973cf3605eb047e))
* **deps:** update rust crate reqwest to v0.13.6 ([#330](https://github.com/TimSchoenle/discord-alertmanager/issues/330)) ([d313577](https://github.com/TimSchoenle/discord-alertmanager/commit/d313577afdd0f8a903f1b7cd68ff8a8a369d8547))
* **deps:** update rust crate terrace-config to v0.20.3 ([#331](https://github.com/TimSchoenle/discord-alertmanager/issues/331)) ([9466248](https://github.com/TimSchoenle/discord-alertmanager/commit/94662487c5b21f9ffcd62914a1e5afbfd20a58cf))
* **deps:** update rust docker tag to v1.101 ([#324](https://github.com/TimSchoenle/discord-alertmanager/issues/324)) ([5c90f81](https://github.com/TimSchoenle/discord-alertmanager/commit/5c90f81a4f8b874033e64c82629cf66f34457d8b))

## [0.10.2](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.10.1...v0.10.2) (2026-12-27)


### Build System

* **deps:** keep ring as the only crypto provider under sentry ([#316](https://github.com/TimSchoenle/discord-alertmanager/issues/316)) ([73bbf60](https://github.com/TimSchoenle/discord-alertmanager/commit/73bbf60df717c758cfded880b1b03393cd9381b5))


### Dependencies

* **deps:** lock file maintenance ([#301](https://github.com/TimSchoenle/discord-alertmanager/issues/301)) ([5c37b72](https://github.com/TimSchoenle/discord-alertmanager/commit/5c37b72ec375b8b287e01187a8c70ce2c59e09ad))
* **deps:** update alpine:3.25 docker digest to deacde4 ([#309](https://github.com/TimSchoenle/discord-alertmanager/issues/309)) ([71a47bd](https://github.com/TimSchoenle/discord-alertmanager/commit/71a47bd0b5d1f808b48883a02de42b256b31589f))
* **deps:** update getsentry/sentry-cli docker tag to v4 ([#286](https://github.com/TimSchoenle/discord-alertmanager/issues/286)) ([006fa14](https://github.com/TimSchoenle/discord-alertmanager/commit/006fa1429cf113ac2719aeaa2cc9c245c7c27c50))
* **deps:** update rust crate rustls to v0.23.48 ([#282](https://github.com/TimSchoenle/discord-alertmanager/issues/282)) ([9c46d3c](https://github.com/TimSchoenle/discord-alertmanager/commit/9c46d3c92c7ef6d117a416625bf322c2a917d21b))
* **deps:** update rust crate terrace-config to v0.20.2 ([#319](https://github.com/TimSchoenle/discord-alertmanager/issues/319)) ([f9425c3](https://github.com/TimSchoenle/discord-alertmanager/commit/f9425c3ddd3354f8c5e1d91bce51d30d28b2e911))
* **deps:** update rust crate testcontainers-modules to 0.16 ([#305](https://github.com/TimSchoenle/discord-alertmanager/issues/305)) ([c78abc2](https://github.com/TimSchoenle/discord-alertmanager/commit/c78abc2d6afb55d495d0282f3cc0aa4110401c6d))
* **deps:** update rust crate thiserror to v2.0.24 ([#320](https://github.com/TimSchoenle/discord-alertmanager/issues/320)) ([1658bdd](https://github.com/TimSchoenle/discord-alertmanager/commit/1658bdd7af09d431f349cfddfa9ec073c4f432e5))
* **deps:** update rust to v1.101.0 ([#318](https://github.com/TimSchoenle/discord-alertmanager/issues/318)) ([6582d1d](https://github.com/TimSchoenle/discord-alertmanager/commit/6582d1d2df11065d5e1ed39f65177c3f461e1209))

## [0.10.1](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.10.0...v0.10.1) (2026-12-19)


### Dependencies

* **deps:** update rust crate chrono to v0.4.46 ([#300](https://github.com/TimSchoenle/discord-alertmanager/issues/300)) ([4cafb93](https://github.com/TimSchoenle/discord-alertmanager/commit/4cafb93f69008e1d77d30cfb62e4d546b8ca9cab))
* **deps:** update rust crate serde to v1.0.230 ([#296](https://github.com/TimSchoenle/discord-alertmanager/issues/296)) ([1342cc2](https://github.com/TimSchoenle/discord-alertmanager/commit/1342cc2195345c7dafb4fc95b201329b2fb1c4d0))
* **deps:** update rust crate tokio to v1.54.2 ([#302](https://github.com/TimSchoenle/discord-alertmanager/issues/302)) ([3b96247](https://github.com/TimSchoenle/discord-alertmanager/commit/3b96247f16b830aeaa849c53bdd505b13aa8202c))
* **deps:** update tokio-tracing monorepo ([3526495](https://github.com/TimSchoenle/discord-alertmanager/commit/3526495b0578f9d347896fee8aea9edf4e9e7509))
* **deps:** update tokio-tracing monorepo ([#307](https://github.com/TimSchoenle/discord-alertmanager/issues/307)) ([3526495](https://github.com/TimSchoenle/discord-alertmanager/commit/3526495b0578f9d347896fee8aea9edf4e9e7509))

## [0.10.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.7...v0.10.0) (2026-12-11)


### Features

* prune unnecessary cargo-deny skip entries automatically ([#275](https://github.com/TimSchoenle/discord-alertmanager/issues/275)) ([ee35d2a](https://github.com/TimSchoenle/discord-alertmanager/commit/ee35d2add545c3a509e1410c5155ea9f1cd4a780))


### Bug Fixes

* clear the failing cargo-deny advisories check ([#276](https://github.com/TimSchoenle/discord-alertmanager/issues/276)) ([cd6dc7b](https://github.com/TimSchoenle/discord-alertmanager/commit/cd6dc7b0d1204d61f455213983e6c64203a5155d))


### Dependencies

* **deps:** update alpine docker tag to v3.25 ([#285](https://github.com/TimSchoenle/discord-alertmanager/issues/285)) ([b30efd5](https://github.com/TimSchoenle/discord-alertmanager/commit/b30efd531836440e552a5b4b8f729fb20433caf5))
* **deps:** update getsentry/sentry-cli docker tag to v3.8.3 ([#287](https://github.com/TimSchoenle/discord-alertmanager/issues/287)) ([bff2548](https://github.com/TimSchoenle/discord-alertmanager/commit/bff254800294628c3970edb75b0d1400191c760d))
* **deps:** update getsentry/sentry-cli docker tag to v3.8.4 ([#293](https://github.com/TimSchoenle/discord-alertmanager/issues/293)) ([f8b5687](https://github.com/TimSchoenle/discord-alertmanager/commit/f8b56870ec2719582654baba6218c77e888a1415))
* **deps:** update rust crate metrics to 0.25 ([#272](https://github.com/TimSchoenle/discord-alertmanager/issues/272)) ([7a794fc](https://github.com/TimSchoenle/discord-alertmanager/commit/7a794fc7bb7908edb9074fae68c5588692d916d8))
* **deps:** update rust crate metrics-exporter-prometheus to 0.19 ([#273](https://github.com/TimSchoenle/discord-alertmanager/issues/273)) ([f692c4b](https://github.com/TimSchoenle/discord-alertmanager/commit/f692c4b632e31c041baa4f57121e1445ad1583af))
* **deps:** update rust crate rustls to v0.23.47 ([#279](https://github.com/TimSchoenle/discord-alertmanager/issues/279)) ([dbb9fa3](https://github.com/TimSchoenle/discord-alertmanager/commit/dbb9fa30e671bbd45da8423328978db58ab68f18))
* **deps:** update rust crate serde_json to v1.0.157 [security] ([#283](https://github.com/TimSchoenle/discord-alertmanager/issues/283)) ([5861852](https://github.com/TimSchoenle/discord-alertmanager/commit/58618523dbf4128d80a4edb52e9a7ffaea9003f8))

## [0.9.7](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.6...v0.9.7) (2026-12-03)


### Dependencies

* **deps:** lock file maintenance ([#267](https://github.com/TimSchoenle/discord-alertmanager/issues/267)) ([c4d8dfb](https://github.com/TimSchoenle/discord-alertmanager/commit/c4d8dfb7fc840628d9d689f97a2cdfaafb5f4826))
* **deps:** update rust crate anyhow to v1.0.105 ([#261](https://github.com/TimSchoenle/discord-alertmanager/issues/261)) ([39363d4](https://github.com/TimSchoenle/discord-alertmanager/commit/39363d49279accb289e3007458b97580e523622d))
* **deps:** update rust crate clap to v4.6.10 ([#263](https://github.com/TimSchoenle/discord-alertmanager/issues/263)) ([71d50b0](https://github.com/TimSchoenle/discord-alertmanager/commit/71d50b0a51177845cfe94f0b8186368fd8e320a4))
* **deps:** update rust crate rstest to 0.29 ([#259](https://github.com/TimSchoenle/discord-alertmanager/issues/259)) ([df4e0ac](https://github.com/TimSchoenle/discord-alertmanager/commit/df4e0ac816246ee829837405d4947f8d4767094a))
* **deps:** update rust crate terrace-config to v0.18.3 ([#258](https://github.com/TimSchoenle/discord-alertmanager/issues/258)) ([4195bf4](https://github.com/TimSchoenle/discord-alertmanager/commit/4195bf4ce50969432d93f0dba39c26c68bfaa68b))
* **deps:** update rust crate terrace-config to v0.19.0 ([#265](https://github.com/TimSchoenle/discord-alertmanager/issues/265)) ([37e4ca1](https://github.com/TimSchoenle/discord-alertmanager/commit/37e4ca141de8b95267ab2cc8758ba63a90aba273))
* **deps:** update rust to v1.100.1 ([#264](https://github.com/TimSchoenle/discord-alertmanager/issues/264)) ([f1f5366](https://github.com/TimSchoenle/discord-alertmanager/commit/f1f53661ed65202b74d39dac854b07eb743827b4))

## [0.9.6](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.5...v0.9.6) (2026-11-26)


### Dependencies

* **deps:** lock file maintenance ([#255](https://github.com/TimSchoenle/discord-alertmanager/issues/255)) ([b778a63](https://github.com/TimSchoenle/discord-alertmanager/commit/b778a63a9c7a83bb76601011cb0b01f7063199c7))
* **deps:** update lukemathwalker/cargo-chef:latest-rust-alpine docker digest to 3dc65f9 ([#243](https://github.com/TimSchoenle/discord-alertmanager/issues/243)) ([75f185f](https://github.com/TimSchoenle/discord-alertmanager/commit/75f185fb5dfa29cc6b53c3affc5035beebf17930))
* **deps:** update rust crate clap to v4.6.8 ([#245](https://github.com/TimSchoenle/discord-alertmanager/issues/245)) ([0a1868a](https://github.com/TimSchoenle/discord-alertmanager/commit/0a1868ab459cf7aeb9fdc78b09af4039024ac60b))
* **deps:** update rust crate clap to v4.6.9 ([#254](https://github.com/TimSchoenle/discord-alertmanager/issues/254)) ([724f560](https://github.com/TimSchoenle/discord-alertmanager/commit/724f56082859290cccf8d692fb753c13867be08f))
* **deps:** update rust crate regex to v1.13.2 ([#246](https://github.com/TimSchoenle/discord-alertmanager/issues/246)) ([d05c6ad](https://github.com/TimSchoenle/discord-alertmanager/commit/d05c6ad4472e9538ac274d507010c229a4b9e453))
* **deps:** update rust crate sentry to v0.49.6 ([#247](https://github.com/TimSchoenle/discord-alertmanager/issues/247)) ([1b517a1](https://github.com/TimSchoenle/discord-alertmanager/commit/1b517a1704a2ed7b2e98e5be9afd7b1c090fd066))
* **deps:** update rust crate sqlx to v0.9.1 ([#248](https://github.com/TimSchoenle/discord-alertmanager/issues/248)) ([6da44a7](https://github.com/TimSchoenle/discord-alertmanager/commit/6da44a77ad23d9e480e48cf8a59f96e8ff9bc3fa))
* **deps:** update rust crate terrace-config to v0.18.2 ([#253](https://github.com/TimSchoenle/discord-alertmanager/issues/253)) ([1817407](https://github.com/TimSchoenle/discord-alertmanager/commit/18174073736463e83714a0b86f370bb4db3a460a))
* **deps:** update rust crate url to v2.5.9 [security] ([#251](https://github.com/TimSchoenle/discord-alertmanager/issues/251)) ([93bcb87](https://github.com/TimSchoenle/discord-alertmanager/commit/93bcb87caae875207b3b71dbe4eb107bf08ffb4e))
* **deps:** update rust toolchain (minor) ([#242](https://github.com/TimSchoenle/discord-alertmanager/issues/242)) ([f4ac4df](https://github.com/TimSchoenle/discord-alertmanager/commit/f4ac4dfb29b6ee26eacfea1edfb1b7c69858214c))

## [0.9.5](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.4...v0.9.5) (2026-11-16)


### Dependencies

* **deps:** update alpine:3.24 docker digest to f59abe6 ([#229](https://github.com/TimSchoenle/discord-alertmanager/issues/229)) ([3c9ed8c](https://github.com/TimSchoenle/discord-alertmanager/commit/3c9ed8c11df2188de7dcc7ccdea79372d872cc8d))
* **deps:** update docker/dockerfile docker tag to v1.29 ([#241](https://github.com/TimSchoenle/discord-alertmanager/issues/241)) ([d37ee19](https://github.com/TimSchoenle/discord-alertmanager/commit/d37ee193ab49581377134bac4fe9824e78272e93))
* **deps:** update rust crate arc-swap to v1.9.4 ([#231](https://github.com/TimSchoenle/discord-alertmanager/issues/231)) ([25a6c32](https://github.com/TimSchoenle/discord-alertmanager/commit/25a6c32a7bbe346298e469c880491d9f202cf07c))
* **deps:** update rust crate arc-swap to v1.9.5 ([#240](https://github.com/TimSchoenle/discord-alertmanager/issues/240)) ([50140b6](https://github.com/TimSchoenle/discord-alertmanager/commit/50140b606b1c58d82c26aadcf760bdf6638c4224))
* **deps:** update rust crate minijinja to v3.1.0 ([#232](https://github.com/TimSchoenle/discord-alertmanager/issues/232)) ([bb30a29](https://github.com/TimSchoenle/discord-alertmanager/commit/bb30a2921f784eb994cf30b992e9dbb5ca403578))
* **deps:** update rust crate terrace-config to v0.18.1 ([#224](https://github.com/TimSchoenle/discord-alertmanager/issues/224)) ([e1fc881](https://github.com/TimSchoenle/discord-alertmanager/commit/e1fc881f30c58f8eded74651f257872854db5061))

## [0.9.4](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.3...v0.9.4) (2026-11-05)


### Bug Fixes

* **telemetry:** migrate to the split sentry-tracing layers ([#217](https://github.com/TimSchoenle/discord-alertmanager/issues/217)) ([12e68e4](https://github.com/TimSchoenle/discord-alertmanager/commit/12e68e4a55094f3b24f17483c1624a4c50b4c7c8))


### Dependencies

* **deps:** update alpine:3.24 docker digest to be26560 ([#205](https://github.com/TimSchoenle/discord-alertmanager/issues/205)) ([5fa872b](https://github.com/TimSchoenle/discord-alertmanager/commit/5fa872bfc185f565ede7445417497cc15628ba72))
* **deps:** update rust crate minijinja to v3.0.3 ([#206](https://github.com/TimSchoenle/discord-alertmanager/issues/206)) ([094b4d9](https://github.com/TimSchoenle/discord-alertmanager/commit/094b4d97dd8f23a20663d61129011ef3d4eabe1b))
* **deps:** update rust crate minijinja to v3.0.5 ([#213](https://github.com/TimSchoenle/discord-alertmanager/issues/213)) ([d5be9aa](https://github.com/TimSchoenle/discord-alertmanager/commit/d5be9aa82b1c34686a53f80c77c65d9f58b5fead))
* **deps:** update rust crate sentry to v0.49.5 ([#214](https://github.com/TimSchoenle/discord-alertmanager/issues/214)) ([5a13036](https://github.com/TimSchoenle/discord-alertmanager/commit/5a1303640b5b4de43596d5be404517abd98cad87))
* **deps:** update rust crate terrace-config to v0.18.0 ([#215](https://github.com/TimSchoenle/discord-alertmanager/issues/215)) ([df02604](https://github.com/TimSchoenle/discord-alertmanager/commit/df02604a0e5cf913f4943769d36e642b61cb3c1f))

## [0.9.3](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.2...v0.9.3) (2026-10-28)


### Bug Fixes

* **deps:** document why three rustls advisories do not apply ([#196](https://github.com/TimSchoenle/discord-alertmanager/issues/196)) ([6733c75](https://github.com/TimSchoenle/discord-alertmanager/commit/6733c7546e65aad005dcc376afd910021871f2df))
* **forum:** apply the policy keys the forum route documents ([#202](https://github.com/TimSchoenle/discord-alertmanager/issues/202)) ([100c089](https://github.com/TimSchoenle/discord-alertmanager/commit/100c089b0da7bc5f1dc9d037a1d76ca48cfb64c9))


### Code Refactoring

* move the running pipeline into a dam-runtime crate ([#195](https://github.com/TimSchoenle/discord-alertmanager/issues/195)) ([c94b243](https://github.com/TimSchoenle/discord-alertmanager/commit/c94b243a4f501e032081679e2ac663da7a4e885f))
* **store:** check every query at compile time ([#204](https://github.com/TimSchoenle/discord-alertmanager/issues/204)) ([1e6afac](https://github.com/TimSchoenle/discord-alertmanager/commit/1e6afac7a96a66b542b0a7064504e82daff6bc05))
* **store:** split each backend and the conformance suite by concern ([#197](https://github.com/TimSchoenle/discord-alertmanager/issues/197)) ([453e620](https://github.com/TimSchoenle/discord-alertmanager/commit/453e6204af3ded9a5d388d171313c7fc31e3acf9))


### Dependencies

* **deps:** update getsentry/sentry-cli docker tag to v3.8.2 ([#187](https://github.com/TimSchoenle/discord-alertmanager/issues/187)) ([9151851](https://github.com/TimSchoenle/discord-alertmanager/commit/9151851d62be3c39e610c8eb56d915c83ee758a5))
* **deps:** update rust crate minijinja to v3.0.2 ([#188](https://github.com/TimSchoenle/discord-alertmanager/issues/188)) ([f94a2a3](https://github.com/TimSchoenle/discord-alertmanager/commit/f94a2a38bd95876aefa7fc796714fbad94bb4350))
* **deps:** update rust crate terrace-config to v0.17.0 ([#189](https://github.com/TimSchoenle/discord-alertmanager/issues/189)) ([9a48e19](https://github.com/TimSchoenle/discord-alertmanager/commit/9a48e1978f4e277409cf4a57d8b4b3d14e5dc105))
* **deps:** update rust crate tokio to v1.54.1 ([#191](https://github.com/TimSchoenle/discord-alertmanager/issues/191)) ([5c3a20c](https://github.com/TimSchoenle/discord-alertmanager/commit/5c3a20ce57ac4e01cf5bae2c77cfb1b5d85c9b3d))

## [0.9.2](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.1...v0.9.2) (2026-10-22)


### Bug Fixes

* **docker:** stop compiling every dependency twice in CI ([#174](https://github.com/TimSchoenle/discord-alertmanager/issues/174)) ([2760ace](https://github.com/TimSchoenle/discord-alertmanager/commit/2760ace5faecf6774b5f9aebb1259dca2d9419db))


### Build System

* **renovate:** let rust-version follow the toolchain via rust-application ([#180](https://github.com/TimSchoenle/discord-alertmanager/issues/180)) ([bc8887f](https://github.com/TimSchoenle/discord-alertmanager/commit/bc8887fd4ff1c1266f6c198b64ef5aa7018cbc7f))


### Dependencies

* **deps:** lock file maintenance ([#173](https://github.com/TimSchoenle/discord-alertmanager/issues/173)) ([309cb18](https://github.com/TimSchoenle/discord-alertmanager/commit/309cb182eb26d4b478821058dbf15d0c3cfd08f0))
* **deps:** update rust crate minijinja to v3 ([#155](https://github.com/TimSchoenle/discord-alertmanager/issues/155)) ([121db8c](https://github.com/TimSchoenle/discord-alertmanager/commit/121db8cd499d406a781b386752efe8694dfefc95))
* **deps:** update rust crate rstest to 0.28 ([#179](https://github.com/TimSchoenle/discord-alertmanager/issues/179)) ([42ad39c](https://github.com/TimSchoenle/discord-alertmanager/commit/42ad39c33ff85acb32a45e344c4ea20c07ac8479))
* **deps:** update rust crate terrace-config to v0.15.2 ([#176](https://github.com/TimSchoenle/discord-alertmanager/issues/176)) ([6045d4e](https://github.com/TimSchoenle/discord-alertmanager/commit/6045d4e187877bcb36c99dd074696510929edc26))
* **deps:** update rust docker tag to v1.99 ([#181](https://github.com/TimSchoenle/discord-alertmanager/issues/181)) ([bfebfd1](https://github.com/TimSchoenle/discord-alertmanager/commit/bfebfd1bd52836c72a6eb4b4d7512e6bfb16b9ce))
* **deps:** update rust to v1.99.1 ([#171](https://github.com/TimSchoenle/discord-alertmanager/issues/171)) ([bf6e365](https://github.com/TimSchoenle/discord-alertmanager/commit/bf6e365c383774ef26b29c9b069a0901e00551d9))

## [0.9.1](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.9.0...v0.9.1) (2026-10-17)


### Bug Fixes

* **deps:** hold testcontainers at 0.27 until testcontainers-modules supports 0.28 ([#158](https://github.com/TimSchoenle/discord-alertmanager/issues/158)) ([f8dc043](https://github.com/TimSchoenle/discord-alertmanager/commit/f8dc043010db8be229fe016421d7cfc167efb8b7))


### Dependencies

* **deps:** update rust crate proptest to v1.12.0 ([#164](https://github.com/TimSchoenle/discord-alertmanager/issues/164)) ([9401d2f](https://github.com/TimSchoenle/discord-alertmanager/commit/9401d2fe9ec425988819c28b402b527d834e2469))
* **deps:** update rust crate rustls to v0.23.46 [security] ([#165](https://github.com/TimSchoenle/discord-alertmanager/issues/165)) ([2b6a177](https://github.com/TimSchoenle/discord-alertmanager/commit/2b6a177243c979074a0bbaa62b9867a05d880009))
* **deps:** update rust crate serde_json to v1.0.152 ([#163](https://github.com/TimSchoenle/discord-alertmanager/issues/163)) ([158f4e6](https://github.com/TimSchoenle/discord-alertmanager/commit/158f4e6c2e738e75ec6fa73ba2470d652222d51d))
* **deps:** update rust crate serde_json to v1.0.154 ([#166](https://github.com/TimSchoenle/discord-alertmanager/issues/166)) ([1a0a17d](https://github.com/TimSchoenle/discord-alertmanager/commit/1a0a17d9ee3e7d77e7d50827f4d17696089ebd70))
* **deps:** update rust crate testcontainers to 0.28 ([#91](https://github.com/TimSchoenle/discord-alertmanager/issues/91)) ([226ff12](https://github.com/TimSchoenle/discord-alertmanager/commit/226ff12b7cfa419d9199d8e88ddf7d951fd341c1))
* **deps:** update rust crate tokio to v1.53.3 ([#169](https://github.com/TimSchoenle/discord-alertmanager/issues/169)) ([509c595](https://github.com/TimSchoenle/discord-alertmanager/commit/509c595782a697a248ef4093cff276640735db78))
* **deps:** update rust crate tokio-util to v0.7.20 ([#159](https://github.com/TimSchoenle/discord-alertmanager/issues/159)) ([22e9044](https://github.com/TimSchoenle/discord-alertmanager/commit/22e90444b4f502d2d0e9baa11c21da12f29ff657))

## [0.9.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.8.1...v0.9.0) (2026-10-10)


### Features

* **discord:** add /debug merge to explain why two posts are separate ([#141](https://github.com/TimSchoenle/discord-alertmanager/issues/141)) ([11a8455](https://github.com/TimSchoenle/discord-alertmanager/commit/11a8455d5fee9ac118d32b0e7ec6d1558fc1f16b))


### Documentation

* **readme:** add a Helm chart badge and install section ([#137](https://github.com/TimSchoenle/discord-alertmanager/issues/137)) ([e44c902](https://github.com/TimSchoenle/discord-alertmanager/commit/e44c902fecfd12b1f05e0feb06dbe25d78e2bb46))
* **readme:** rewrite the template for the released service ([#140](https://github.com/TimSchoenle/discord-alertmanager/issues/140)) ([cc29b5d](https://github.com/TimSchoenle/discord-alertmanager/commit/cc29b5d610660b7ac678c7d6bdf6dbd9e1ec4d8f))


### Miscellaneous

* **deps:** update all non-major action updates ([6a0f9de](https://github.com/TimSchoenle/discord-alertmanager/commit/6a0f9dea41301d25f4c8c66f39cdd04a34c4b8b0))
* **deps:** update all non-major action updates ([#142](https://github.com/TimSchoenle/discord-alertmanager/issues/142)) ([6a0f9de](https://github.com/TimSchoenle/discord-alertmanager/commit/6a0f9dea41301d25f4c8c66f39cdd04a34c4b8b0))
* **deps:** update rust crate reqwest to 0.13 ([#90](https://github.com/TimSchoenle/discord-alertmanager/issues/90)) ([1c1e497](https://github.com/TimSchoenle/discord-alertmanager/commit/1c1e497c6c951d5923197583344baa7fd717e894))
* **deps:** update rust crate terrace-config to v0.15.1 ([#133](https://github.com/TimSchoenle/discord-alertmanager/issues/133)) ([bd707ed](https://github.com/TimSchoenle/discord-alertmanager/commit/bd707ed1e21fda03a8392a1f6bac010eb32c06f3))
* **deps:** update step-security/harden-runner action to v2.22.0 ([#130](https://github.com/TimSchoenle/discord-alertmanager/issues/130)) ([84d797c](https://github.com/TimSchoenle/discord-alertmanager/commit/84d797c7e18f304ecbc1028a7eaf49a1d0ad0987))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.6 ([#131](https://github.com/TimSchoenle/discord-alertmanager/issues/131)) ([efea2d2](https://github.com/TimSchoenle/discord-alertmanager/commit/efea2d24cd73df4873e621008f73270d15dd8ed2))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.6 ([#132](https://github.com/TimSchoenle/discord-alertmanager/issues/132)) ([101e818](https://github.com/TimSchoenle/discord-alertmanager/commit/101e818488c16a7dcb8635350c96935edd381d76))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.6 ([#134](https://github.com/TimSchoenle/discord-alertmanager/issues/134)) ([76278b7](https://github.com/TimSchoenle/discord-alertmanager/commit/76278b7e57df6541e4b485dca7255e3266f3a686))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.13 ([#135](https://github.com/TimSchoenle/discord-alertmanager/issues/135)) ([4db746e](https://github.com/TimSchoenle/discord-alertmanager/commit/4db746eba7b60e3b71cfc3ca6f53256f9fcceeac))
* **deps:** update timschoenle/actions/actions/docker/image-check to vactions-docker-image-check-v1.1.2 ([#136](https://github.com/TimSchoenle/discord-alertmanager/issues/136)) ([2d229d8](https://github.com/TimSchoenle/discord-alertmanager/commit/2d229d8a269fad9fc0a342b1e96d928fd32d02a9))
* **deps:** update timschoenle/actions/actions/docker/image-check-summary to vactions-docker-image-check-summary-v1.1.2 ([#138](https://github.com/TimSchoenle/discord-alertmanager/issues/138)) ([77a759d](https://github.com/TimSchoenle/discord-alertmanager/commit/77a759dac1c7d33ceefa9ff9a4cfa9110c11e1a6))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.6 ([#139](https://github.com/TimSchoenle/discord-alertmanager/issues/139)) ([672fa23](https://github.com/TimSchoenle/discord-alertmanager/commit/672fa234c6887615ab201c051fc96f41d5cf05e8))

## [0.8.1](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.8.0...v0.8.1) (2026-10-07)


### Bug Fixes

* **deps:** regenerate config contract and drop yanked yoke-derive ([#104](https://github.com/TimSchoenle/discord-alertmanager/issues/104)) ([95e8907](https://github.com/TimSchoenle/discord-alertmanager/commit/95e8907cd6b395c46a3628f7ec35663be42c2979))


### CI

* check the Docker image with the shared docker/image-check actions ([#106](https://github.com/TimSchoenle/discord-alertmanager/issues/106)) ([07f0a04](https://github.com/TimSchoenle/discord-alertmanager/commit/07f0a049dc5e7f04529f6cb78fc3768f684c79aa))
* regenerate config contract on pull requests ([#105](https://github.com/TimSchoenle/discord-alertmanager/issues/105)) ([8e0573e](https://github.com/TimSchoenle/discord-alertmanager/commit/8e0573e9ffbf0969126e102b968350f534edca26))


### Miscellaneous

* **deps:** update dependency rust to 1.99 ([#102](https://github.com/TimSchoenle/discord-alertmanager/issues/102)) ([12423cf](https://github.com/TimSchoenle/discord-alertmanager/commit/12423cf798eded2ca6f6a9b96988af7a1855ba5d))
* **deps:** update docker/dockerfile:1.27 docker digest to 4edf897 ([#101](https://github.com/TimSchoenle/discord-alertmanager/issues/101)) ([a9ffd4b](https://github.com/TimSchoenle/discord-alertmanager/commit/a9ffd4bbf55267c0523002608436a26822af79c7))
* **deps:** update oras-project/setup-oras action to v2.0.2 ([#94](https://github.com/TimSchoenle/discord-alertmanager/issues/94)) ([a7f3c29](https://github.com/TimSchoenle/discord-alertmanager/commit/a7f3c29fd48f7d7f44f720d65d677c978d8df9dc))
* **deps:** update rust crate insta to v1.49.0 ([#116](https://github.com/TimSchoenle/discord-alertmanager/issues/116)) ([b3f64a6](https://github.com/TimSchoenle/discord-alertmanager/commit/b3f64a696584cff073249b065796085c941007a9))
* **deps:** update rust crate terrace-config to v0.15.0 ([#92](https://github.com/TimSchoenle/discord-alertmanager/issues/92)) ([40f74bc](https://github.com/TimSchoenle/discord-alertmanager/commit/40f74bc486eb57364c0a756bc3d1d6b87dad4518))
* **deps:** update rust crate tokio to v1.53.2 ([#117](https://github.com/TimSchoenle/discord-alertmanager/issues/117)) ([330806d](https://github.com/TimSchoenle/discord-alertmanager/commit/330806d24c4ae1d9ccfd17d7165ee21109b312ac))
* **deps:** update rust to v1.99.0 ([#103](https://github.com/TimSchoenle/discord-alertmanager/issues/103)) ([68f9173](https://github.com/TimSchoenle/discord-alertmanager/commit/68f917343c969dcabc2940e72cc9dbb6df4a601c))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.26 ([#107](https://github.com/TimSchoenle/discord-alertmanager/issues/107)) ([32a4eb4](https://github.com/TimSchoenle/discord-alertmanager/commit/32a4eb42460df1ab5e3fb5fcf30037ff3aefcbb0))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.27 ([#118](https://github.com/TimSchoenle/discord-alertmanager/issues/118)) ([99c775d](https://github.com/TimSchoenle/discord-alertmanager/commit/99c775d49476751da5452d4219cbe71d9349af0a))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.38 ([#108](https://github.com/TimSchoenle/discord-alertmanager/issues/108)) ([7bd93e0](https://github.com/TimSchoenle/discord-alertmanager/commit/7bd93e0f9cb9b7301ac8a7caa797eeca2bd83cc0))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.39 ([#119](https://github.com/TimSchoenle/discord-alertmanager/issues/119)) ([1d70099](https://github.com/TimSchoenle/discord-alertmanager/commit/1d7009920bc867612dd6cdcb9bbfee64d0e28a58))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.4 ([#109](https://github.com/TimSchoenle/discord-alertmanager/issues/109)) ([aef8ba2](https://github.com/TimSchoenle/discord-alertmanager/commit/aef8ba27b8fdb85734ac5b34e42d6b23fb6a6f15))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.5 ([#120](https://github.com/TimSchoenle/discord-alertmanager/issues/120)) ([7f13206](https://github.com/TimSchoenle/discord-alertmanager/commit/7f13206c3c9d09c98e53985dc13582db3bece223))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.3 ([#95](https://github.com/TimSchoenle/discord-alertmanager/issues/95)) ([9ddeae6](https://github.com/TimSchoenle/discord-alertmanager/commit/9ddeae6bd05fb8d120bd032b3c89e39f9816f42d))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.4 ([#110](https://github.com/TimSchoenle/discord-alertmanager/issues/110)) ([66ce604](https://github.com/TimSchoenle/discord-alertmanager/commit/66ce604da5f761b1b8135fb4d0c9d53518f7f0d3))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.5 ([#121](https://github.com/TimSchoenle/discord-alertmanager/issues/121)) ([e3dfb19](https://github.com/TimSchoenle/discord-alertmanager/commit/e3dfb196c1cffaa05d22846e6eb7f2b6d7c911f3))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.3 ([#96](https://github.com/TimSchoenle/discord-alertmanager/issues/96)) ([bbd4d8f](https://github.com/TimSchoenle/discord-alertmanager/commit/bbd4d8f16ca6a0f15094d456da6de7ce2bb20537))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.4 ([#111](https://github.com/TimSchoenle/discord-alertmanager/issues/111)) ([074086c](https://github.com/TimSchoenle/discord-alertmanager/commit/074086cce46ee1c730d9d29c8a1aada1aa9b9371))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.5 ([#122](https://github.com/TimSchoenle/discord-alertmanager/issues/122)) ([5ba4505](https://github.com/TimSchoenle/discord-alertmanager/commit/5ba450513aa0a3f96ccfaa084cacdc4f73c2ca64))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.11 ([#112](https://github.com/TimSchoenle/discord-alertmanager/issues/112)) ([e7e915f](https://github.com/TimSchoenle/discord-alertmanager/commit/e7e915f5dd84cd11fe1069b83e87d54961da9ad2))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.12 ([#123](https://github.com/TimSchoenle/discord-alertmanager/issues/123)) ([9b9392a](https://github.com/TimSchoenle/discord-alertmanager/commit/9b9392aabda3b03f4dffec2e4ffe4d9adfdf3572))
* **deps:** update timschoenle/actions/actions/common/upsert-pr-comment to vactions-common-upsert-pr-comment-v1.1.3 ([#97](https://github.com/TimSchoenle/discord-alertmanager/issues/97)) ([02f2fd6](https://github.com/TimSchoenle/discord-alertmanager/commit/02f2fd6a815b0833128e547d663c0541dd36b5aa))
* **deps:** update timschoenle/actions/actions/docker/image-check to vactions-docker-image-check-v1.1.1 ([#124](https://github.com/TimSchoenle/discord-alertmanager/issues/124)) ([ee2a53a](https://github.com/TimSchoenle/discord-alertmanager/commit/ee2a53accdac4fd670647898d4a1a823e8e43896))
* **deps:** update timschoenle/actions/actions/docker/image-check-summary to vactions-docker-image-check-summary-v1.1.1 ([#125](https://github.com/TimSchoenle/discord-alertmanager/issues/125)) ([529599d](https://github.com/TimSchoenle/discord-alertmanager/commit/529599d5370a333e6f6a46bdbbf2eccddf3fdf5c))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.13 ([#98](https://github.com/TimSchoenle/discord-alertmanager/issues/98)) ([30d91fe](https://github.com/TimSchoenle/discord-alertmanager/commit/30d91fe024368c2456d1bd0e9ab7e69ee19fd9cc))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.14 ([#113](https://github.com/TimSchoenle/discord-alertmanager/issues/113)) ([eb83d46](https://github.com/TimSchoenle/discord-alertmanager/commit/eb83d46afe9ab1bc2b7c417cfffc06b1b5b0b68c))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.15 ([#126](https://github.com/TimSchoenle/discord-alertmanager/issues/126)) ([0185b41](https://github.com/TimSchoenle/discord-alertmanager/commit/0185b41cd1551c87993c411d26871dca36cf5de1))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.19 ([#114](https://github.com/TimSchoenle/discord-alertmanager/issues/114)) ([15c24ee](https://github.com/TimSchoenle/discord-alertmanager/commit/15c24ee2721d27a3303a17cf51f9ebb152372fd6))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.20 ([#127](https://github.com/TimSchoenle/discord-alertmanager/issues/127)) ([e4a27df](https://github.com/TimSchoenle/discord-alertmanager/commit/e4a27df468f6bf1d097fee2c6c0ba9338b45b445))
* **deps:** update timschoenle/actions/actions/rust/clippy to vactions-rust-clippy-v1.1.12 ([#99](https://github.com/TimSchoenle/discord-alertmanager/issues/99)) ([c0358aa](https://github.com/TimSchoenle/discord-alertmanager/commit/c0358aa3257f607af243111f06aa49db51d50168))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.3 ([#100](https://github.com/TimSchoenle/discord-alertmanager/issues/100)) ([1d7079f](https://github.com/TimSchoenle/discord-alertmanager/commit/1d7079fe79969a4d5cf632d03b9851fcfd97b421))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.4 ([#115](https://github.com/TimSchoenle/discord-alertmanager/issues/115)) ([6ac84b2](https://github.com/TimSchoenle/discord-alertmanager/commit/6ac84b2637d6bece92690f4e9cfd5ed161d6ffaa))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.5 ([#128](https://github.com/TimSchoenle/discord-alertmanager/issues/128)) ([f5eb243](https://github.com/TimSchoenle/discord-alertmanager/commit/f5eb2438d5f9b8a4cd3bd8e2ab09262c6a058168))

## [0.8.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.7.2...v0.8.0) (2026-09-30)


### Features

* key cards by alert identity and re-arm them in place ([#87](https://github.com/TimSchoenle/discord-alertmanager/issues/87)) ([941a1dc](https://github.com/TimSchoenle/discord-alertmanager/commit/941a1dcb439da55338577dc479dcff5265f2952c))


### Documentation

* add the build badge to the README ([#84](https://github.com/TimSchoenle/discord-alertmanager/issues/84)) ([d94c48b](https://github.com/TimSchoenle/discord-alertmanager/commit/d94c48b084380b0f4b0e334fa54f092a9b66dbb4))


### Miscellaneous

* **deps:** update github/codeql-action action to v4.38.2 ([#86](https://github.com/TimSchoenle/discord-alertmanager/issues/86)) ([2864b60](https://github.com/TimSchoenle/discord-alertmanager/commit/2864b6027531f5be656fce3956c5dcdc72c463a6))
* **deps:** update rust crate clap to v4.6.7 ([#88](https://github.com/TimSchoenle/discord-alertmanager/issues/88)) ([9cb2b31](https://github.com/TimSchoenle/discord-alertmanager/commit/9cb2b3108ff920a9783ff82805455eae6b814ac3))
* **deps:** update rust crate sentry to v0.49.3 ([#89](https://github.com/TimSchoenle/discord-alertmanager/issues/89)) ([3d2454b](https://github.com/TimSchoenle/discord-alertmanager/commit/3d2454b7d85d52cd69ff6bd2374886b53bc1c821))
* **deps:** update rust crate terrace-config to v0.13.0 ([#82](https://github.com/TimSchoenle/discord-alertmanager/issues/82)) ([e72fed1](https://github.com/TimSchoenle/discord-alertmanager/commit/e72fed1b1539b1dd3122b5aee824b1ae2f34f22f))
* **deps:** update rust crate terrace-config to v0.14.0 ([#85](https://github.com/TimSchoenle/discord-alertmanager/issues/85)) ([f6c30ec](https://github.com/TimSchoenle/discord-alertmanager/commit/f6c30ec1c00f1b62c5c516fbb743a1fbc7b46b03))


### Dependencies

* **deps:** lock file maintenance ([#35](https://github.com/TimSchoenle/discord-alertmanager/issues/35)) ([46ebb20](https://github.com/TimSchoenle/discord-alertmanager/commit/46ebb20bac7f23156cdb8513586d0a5bb23ac1d2))

## [0.7.2](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.7.1...v0.7.2) (2026-09-21)


### Miscellaneous

* **deps:** update alpine:3.24 docker digest to 294b683 ([#80](https://github.com/TimSchoenle/discord-alertmanager/issues/80)) ([a0519e3](https://github.com/TimSchoenle/discord-alertmanager/commit/a0519e37a6e37b8ca30d0fcee28673c77dce2cdc))
* **deps:** update dependency rust to 1.98 ([#72](https://github.com/TimSchoenle/discord-alertmanager/issues/72)) ([ff3c1a5](https://github.com/TimSchoenle/discord-alertmanager/commit/ff3c1a55f66899c4d5563cfc7d76f493c418b34b))
* **deps:** update docker/build-push-action digest to c3c9e26 ([#78](https://github.com/TimSchoenle/discord-alertmanager/issues/78)) ([5907c43](https://github.com/TimSchoenle/discord-alertmanager/commit/5907c43eb71116a6126bdc5807938a70d6603096))
* **deps:** update docker/setup-buildx-action digest to f87e599 ([#79](https://github.com/TimSchoenle/discord-alertmanager/issues/79)) ([315d737](https://github.com/TimSchoenle/discord-alertmanager/commit/315d737eacfef1ac12f6412f11f79cee3a466d08))
* **deps:** update github/codeql-action action to v4.38.1 ([#81](https://github.com/TimSchoenle/discord-alertmanager/issues/81)) ([fcacb9a](https://github.com/TimSchoenle/discord-alertmanager/commit/fcacb9a50e3fd672e2f9b6dd5d98583da45c3c83))
* **deps:** update rust crate reqwest to 0.13 ([#3](https://github.com/TimSchoenle/discord-alertmanager/issues/3)) ([ee3339e](https://github.com/TimSchoenle/discord-alertmanager/commit/ee3339e96b39b5e008f4533a1c9f1e9fcec4e182))
* **deps:** update rust crate terrace-config to v0.12.0 ([#58](https://github.com/TimSchoenle/discord-alertmanager/issues/58)) ([8ad421b](https://github.com/TimSchoenle/discord-alertmanager/commit/8ad421bc80b8d83fd0f753801f0bb0819efa8666))
* **deps:** update rust to v1.98.1 ([#8](https://github.com/TimSchoenle/discord-alertmanager/issues/8)) ([c03966b](https://github.com/TimSchoenle/discord-alertmanager/commit/c03966bd0f9252b4ef9df15e0f874864beba3a8a))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.24 ([#65](https://github.com/TimSchoenle/discord-alertmanager/issues/65)) ([1d42f27](https://github.com/TimSchoenle/discord-alertmanager/commit/1d42f2761ef7a7730b9e213f9a032cb0973599a8))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.25 ([#73](https://github.com/TimSchoenle/discord-alertmanager/issues/73)) ([f4f204b](https://github.com/TimSchoenle/discord-alertmanager/commit/f4f204bfa25a57c67fd48aba700c4c0df21a03f0))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.37 ([#74](https://github.com/TimSchoenle/discord-alertmanager/issues/74)) ([0f38e2c](https://github.com/TimSchoenle/discord-alertmanager/commit/0f38e2c5dffb037e77fb5b7e99feddec2c8978d9))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.2 ([#66](https://github.com/TimSchoenle/discord-alertmanager/issues/66)) ([9435ff2](https://github.com/TimSchoenle/discord-alertmanager/commit/9435ff266096b49e47aeb94fa7468d20e3387b5d))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.2 ([#68](https://github.com/TimSchoenle/discord-alertmanager/issues/68)) ([3fa8455](https://github.com/TimSchoenle/discord-alertmanager/commit/3fa84551d06f7704cc7f1a638c9cc4cce9a9ec63))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.10 ([#75](https://github.com/TimSchoenle/discord-alertmanager/issues/75)) ([5be6edf](https://github.com/TimSchoenle/discord-alertmanager/commit/5be6edff6688b7dd660fc6739870215d91bd1e8e))
* **deps:** update timschoenle/actions/actions/common/upsert-pr-comment to vactions-common-upsert-pr-comment-v1.1.2 ([#69](https://github.com/TimSchoenle/discord-alertmanager/issues/69)) ([491fd71](https://github.com/TimSchoenle/discord-alertmanager/commit/491fd71bd08f797b7f727389c5930940bb97af65))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.11 ([#70](https://github.com/TimSchoenle/discord-alertmanager/issues/70)) ([7def872](https://github.com/TimSchoenle/discord-alertmanager/commit/7def872b10db4fce366638d8b5ac2db12284a461))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.12 ([#76](https://github.com/TimSchoenle/discord-alertmanager/issues/76)) ([d3a69da](https://github.com/TimSchoenle/discord-alertmanager/commit/d3a69dadd20ed38a09f2b4e0a7d9eb0dc34c231e))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.18 ([#77](https://github.com/TimSchoenle/discord-alertmanager/issues/77)) ([036b1bd](https://github.com/TimSchoenle/discord-alertmanager/commit/036b1bd1db2cac9a3fbb34723df3c94ac2cf9a14))
* **deps:** update timschoenle/actions/actions/rust/clippy to vactions-rust-clippy-v1.1.11 ([#64](https://github.com/TimSchoenle/discord-alertmanager/issues/64)) ([0b1c525](https://github.com/TimSchoenle/discord-alertmanager/commit/0b1c52519940997d1a6a1c2d1bc8356012717c09))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.2 ([#71](https://github.com/TimSchoenle/discord-alertmanager/issues/71)) ([20f8751](https://github.com/TimSchoenle/discord-alertmanager/commit/20f8751c059ccc0689cb8ed6584788b9e75d56b5))

## [0.7.1](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.7.0...v0.7.1) (2026-09-14)


### CI

* migrate pr comments to shared action ([#45](https://github.com/TimSchoenle/discord-alertmanager/issues/45)) ([e389184](https://github.com/TimSchoenle/discord-alertmanager/commit/e3891846993dcf6c0518ee298d47b3471fcc830f))


### Miscellaneous

* add .gitattributes ([6e08d2f](https://github.com/TimSchoenle/discord-alertmanager/commit/6e08d2f419985199e16a19a8d21684387ca66534))
* **deps:** update actions-rust-lang/setup-rust-toolchain action to v2 ([#54](https://github.com/TimSchoenle/discord-alertmanager/issues/54)) ([4de4e9e](https://github.com/TimSchoenle/discord-alertmanager/commit/4de4e9e0c8295559fb36ea6448f448d9138a39f5))
* **deps:** update github/codeql-action action to v4.38.0 ([#57](https://github.com/TimSchoenle/discord-alertmanager/issues/57)) ([4d12f63](https://github.com/TimSchoenle/discord-alertmanager/commit/4d12f639f20f585963d29fc7ebc91f7552e9db8f))
* **deps:** update rust crate rstest to 0.27 ([#46](https://github.com/TimSchoenle/discord-alertmanager/issues/46)) ([3fb0148](https://github.com/TimSchoenle/discord-alertmanager/commit/3fb0148ce3ecf5c4b4ea236b0f18fb3d6ef97ba9))
* **deps:** update rust crate testcontainers to 0.28 ([#4](https://github.com/TimSchoenle/discord-alertmanager/issues/4)) ([d83f144](https://github.com/TimSchoenle/discord-alertmanager/commit/d83f144db10484e80994792599636de477690ce9))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.23 ([#36](https://github.com/TimSchoenle/discord-alertmanager/issues/36)) ([cfd5a39](https://github.com/TimSchoenle/discord-alertmanager/commit/cfd5a39c8a4e5407d191cbcb9d2c1521307bd4a9))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.35 ([#37](https://github.com/TimSchoenle/discord-alertmanager/issues/37)) ([480ca9f](https://github.com/TimSchoenle/discord-alertmanager/commit/480ca9f9ef82cf3993f064aedd77c02b23200793))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.36 ([#59](https://github.com/TimSchoenle/discord-alertmanager/issues/59)) ([8ff6ce2](https://github.com/TimSchoenle/discord-alertmanager/commit/8ff6ce2f4b0c8e50d10881c1b30689c760814f2d))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.0 ([#42](https://github.com/TimSchoenle/discord-alertmanager/issues/42)) ([2e5a838](https://github.com/TimSchoenle/discord-alertmanager/commit/2e5a8389f989e789227f6de0d778832a06c3d2e3))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.1 ([#47](https://github.com/TimSchoenle/discord-alertmanager/issues/47)) ([133c846](https://github.com/TimSchoenle/discord-alertmanager/commit/133c8466f18fa8f3d54bd662766929be26f4ea11))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.0 ([#43](https://github.com/TimSchoenle/discord-alertmanager/issues/43)) ([fb60b9e](https://github.com/TimSchoenle/discord-alertmanager/commit/fb60b9e55881509eb8c35d3f77cf2a9df98bf883))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.1 ([#48](https://github.com/TimSchoenle/discord-alertmanager/issues/48)) ([6ea4f33](https://github.com/TimSchoenle/discord-alertmanager/commit/6ea4f336de6932b17746e4fd8d60d8da86abc266))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.6 ([#38](https://github.com/TimSchoenle/discord-alertmanager/issues/38)) ([f284245](https://github.com/TimSchoenle/discord-alertmanager/commit/f28424520ee3af8788f5fb8541dee87a1dd79ab8))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.7 ([#49](https://github.com/TimSchoenle/discord-alertmanager/issues/49)) ([d46eb27](https://github.com/TimSchoenle/discord-alertmanager/commit/d46eb273a1ff1ae3887f845d9d6c2bef49acff7d))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.8 ([#55](https://github.com/TimSchoenle/discord-alertmanager/issues/55)) ([c648ed0](https://github.com/TimSchoenle/discord-alertmanager/commit/c648ed056ca3ff3a56c019fedb531097b82f6d02))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.9 ([#60](https://github.com/TimSchoenle/discord-alertmanager/issues/60)) ([ad57e26](https://github.com/TimSchoenle/discord-alertmanager/commit/ad57e26be13d4a14045b545c78bd0eaca12f3201))
* **deps:** update timschoenle/actions/actions/common/upsert-pr-comment to vactions-common-upsert-pr-comment-v1.1.1 ([#50](https://github.com/TimSchoenle/discord-alertmanager/issues/50)) ([6707103](https://github.com/TimSchoenle/discord-alertmanager/commit/67071031f8a7725baaf3ea785d13bc917c437820))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.10 ([#61](https://github.com/TimSchoenle/discord-alertmanager/issues/61)) ([8ccfbd2](https://github.com/TimSchoenle/discord-alertmanager/commit/8ccfbd2686eafd4bdff3ca88bc3367cea4b1baaa))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.7 ([#39](https://github.com/TimSchoenle/discord-alertmanager/issues/39)) ([109bd85](https://github.com/TimSchoenle/discord-alertmanager/commit/109bd85afb5f21bd71589feadc25ec5e13ce62fb))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.9 ([#51](https://github.com/TimSchoenle/discord-alertmanager/issues/51)) ([1e1580a](https://github.com/TimSchoenle/discord-alertmanager/commit/1e1580a85c1de8ff3bb249cd7f0f298c56139542))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.14 ([#41](https://github.com/TimSchoenle/discord-alertmanager/issues/41)) ([6748b49](https://github.com/TimSchoenle/discord-alertmanager/commit/6748b4912f834d73379d3cff7be5435cdecfb7e2))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.16 ([#52](https://github.com/TimSchoenle/discord-alertmanager/issues/52)) ([2ff5b61](https://github.com/TimSchoenle/discord-alertmanager/commit/2ff5b61fedd93779bdc486c84e4688456c5b9797))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.17 ([#62](https://github.com/TimSchoenle/discord-alertmanager/issues/62)) ([e1a3f32](https://github.com/TimSchoenle/discord-alertmanager/commit/e1a3f32322630e1beeb540461633a63fbf78c745))
* **deps:** update timschoenle/actions/actions/rust/cargo-check to vactions-rust-cargo-check-v1.1.7 ([#63](https://github.com/TimSchoenle/discord-alertmanager/issues/63)) ([5fb25a9](https://github.com/TimSchoenle/discord-alertmanager/commit/5fb25a9751d8bf2cf6052f2c8fa3d67bf778fa9f))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.0 ([#44](https://github.com/TimSchoenle/discord-alertmanager/issues/44)) ([7b01b08](https://github.com/TimSchoenle/discord-alertmanager/commit/7b01b080ecd70b28c146938b727dc903320d56fb))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.3.1 ([#53](https://github.com/TimSchoenle/discord-alertmanager/issues/53)) ([27d2fd1](https://github.com/TimSchoenle/discord-alertmanager/commit/27d2fd1682ffc570f9a98a8b1a957225a02bc348))
* **deps:** update zizmorcore/zizmor-action action to v0.6.4 ([#56](https://github.com/TimSchoenle/discord-alertmanager/issues/56)) ([f762fc3](https://github.com/TimSchoenle/discord-alertmanager/commit/f762fc309334a3ad6bf8d2f320ab90d6e626d50f))

## [0.7.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.6.0...v0.7.0) (2026-09-06)


### Features

* update terrace to 0.11.0 ([#33](https://github.com/TimSchoenle/discord-alertmanager/issues/33)) ([f4de7e5](https://github.com/TimSchoenle/discord-alertmanager/commit/f4de7e50aafcbec92f81def7f08b5b1dde0a5e6d))

## [0.6.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.5.0...v0.6.0) (2026-09-06)


### Features

* add `/cards resync` to force a redraw of forum cards ([#32](https://github.com/TimSchoenle/discord-alertmanager/issues/32)) ([b46927c](https://github.com/TimSchoenle/discord-alertmanager/commit/b46927c37819413dab0d1e642aef88c3cb3f757c))


### Miscellaneous

* **deps:** update docker/dockerfile docker tag to v1.27 ([#30](https://github.com/TimSchoenle/discord-alertmanager/issues/30)) ([14dd1df](https://github.com/TimSchoenle/discord-alertmanager/commit/14dd1df976751e07b7112bf94a452f92ff6f9310))

## [0.5.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.4.1...v0.5.0) (2026-09-05)


### Features

* add optional sentry support and move log level into telemetry c… ([#29](https://github.com/TimSchoenle/discord-alertmanager/issues/29)) ([bd8dcc5](https://github.com/TimSchoenle/discord-alertmanager/commit/bd8dcc5f90691875a343732a3190dd5c0f0ec733))


### Miscellaneous

* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.6 ([#26](https://github.com/TimSchoenle/discord-alertmanager/issues/26)) ([6947f92](https://github.com/TimSchoenle/discord-alertmanager/commit/6947f9213c0aa9194bb2afcf0eebf62f9f7d91df))
* **deps:** update timschoenle/actions/actions/rust/config-contract to vactions-rust-config-contract-v1.2.1 ([#27](https://github.com/TimSchoenle/discord-alertmanager/issues/27)) ([aea63c1](https://github.com/TimSchoenle/discord-alertmanager/commit/aea63c1cf5953dfacebae12e3a2bbc885669489d))

## [0.4.1](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.4.0...v0.4.1) (2026-09-05)


### Bug Fixes

* forum cards going out of sync ([#25](https://github.com/TimSchoenle/discord-alertmanager/issues/25)) ([2e5b6d3](https://github.com/TimSchoenle/discord-alertmanager/commit/2e5b6d3ccb0062778f70e77e56b1fcec8b4b18b4))


### Miscellaneous

* **deps:** update rust crate tower-http to 0.7 ([#7](https://github.com/TimSchoenle/discord-alertmanager/issues/7)) ([1a77cfa](https://github.com/TimSchoenle/discord-alertmanager/commit/1a77cfa1b143a9083c561f6ee06411f93ff32d84))
* **deps:** update step-security/harden-runner action to v2.21.1 ([#19](https://github.com/TimSchoenle/discord-alertmanager/issues/19)) ([92263f9](https://github.com/TimSchoenle/discord-alertmanager/commit/92263f942c3bb0309170403c72f9028249a8db0c))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.22 ([#21](https://github.com/TimSchoenle/discord-alertmanager/issues/21)) ([fb0bcbc](https://github.com/TimSchoenle/discord-alertmanager/commit/fb0bcbcf684db96a0e6a92ac1602f9f707fc769f))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.34 ([#22](https://github.com/TimSchoenle/discord-alertmanager/issues/22)) ([104d72c](https://github.com/TimSchoenle/discord-alertmanager/commit/104d72c15995a497174e542b691036d7975624f1))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.1.2 ([#23](https://github.com/TimSchoenle/discord-alertmanager/issues/23)) ([aa531e0](https://github.com/TimSchoenle/discord-alertmanager/commit/aa531e0758607a5fc2d45a289d200ea61896336d))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.1.3 ([#24](https://github.com/TimSchoenle/discord-alertmanager/issues/24)) ([42332cd](https://github.com/TimSchoenle/discord-alertmanager/commit/42332cda94bd7e1336bce581bde8784f5f1a9f40))

## [0.4.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.3.1...v0.4.0) (2026-09-02)


### Features

* update terrace to 0.10.0 and opt in to new nested feature ([#18](https://github.com/TimSchoenle/discord-alertmanager/issues/18)) ([6125ffc](https://github.com/TimSchoenle/discord-alertmanager/commit/6125ffc452397d0f8838ae05b96eff80751a4ef2))


### CI

* fix helm chart path ([772f1a7](https://github.com/TimSchoenle/discord-alertmanager/commit/772f1a7bd1231657133f5e289fa401bd10be0ad3))

## [0.3.1](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.3.0...v0.3.1) (2026-09-02)


### Bug Fixes

* discord forum re-open and pin bug ([#16](https://github.com/TimSchoenle/discord-alertmanager/issues/16)) ([39a14a3](https://github.com/TimSchoenle/discord-alertmanager/commit/39a14a37e25793b1e3cb6feeefc01655f5be0654))


### Documentation

* fix readme template ([0ecdd10](https://github.com/TimSchoenle/discord-alertmanager/commit/0ecdd10cdce742009b6a734664a225dd8103ad7e))
* improve readme discord notices ([d07b506](https://github.com/TimSchoenle/discord-alertmanager/commit/d07b506210c94427bb4eff2de0c0efc2c1f5c5b6))


### CI

* add helm auto updater release step ([58353ce](https://github.com/TimSchoenle/discord-alertmanager/commit/58353ceff2ec83401792ac03c17f92fd72d5de85))


### Miscellaneous

* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.5 ([#13](https://github.com/TimSchoenle/discord-alertmanager/issues/13)) ([fac5474](https://github.com/TimSchoenle/discord-alertmanager/commit/fac5474147b5d4691030504e00803e1d8083b6a3))
* **deps:** update timschoenle/actions/actions/helm/update-chart-version to vactions-helm-update-chart-version-v1.6.5 ([#14](https://github.com/TimSchoenle/discord-alertmanager/issues/14)) ([0903985](https://github.com/TimSchoenle/discord-alertmanager/commit/09039853c546bdfbffa70f602a3743908738e1de))
* **deps:** update timschoenle/actions/actions/rust/auto-format to vactions-rust-auto-format-v1.1.13 ([#15](https://github.com/TimSchoenle/discord-alertmanager/issues/15)) ([4e9e77b](https://github.com/TimSchoenle/discord-alertmanager/commit/4e9e77bc18d094b82c12f073d4bde804908579d2))

## [0.3.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.2.0...v0.3.0) (2026-09-01)


### Features

* update terrace-config version to v0.9.2 ([c66f203](https://github.com/TimSchoenle/discord-alertmanager/commit/c66f2037655e5b24df910859beb1ef8e6eb44253))


### Documentation

* fix readme docker target ([c789692](https://github.com/TimSchoenle/discord-alertmanager/commit/c78969253467a84fab76df954be490a2383fbeea))

## [0.2.0](https://github.com/TimSchoenle/discord-alertmanager/compare/v0.1.0...v0.2.0) (2026-09-01)


### Features

* add prototype ([#1](https://github.com/TimSchoenle/discord-alertmanager/issues/1)) ([618c503](https://github.com/TimSchoenle/discord-alertmanager/commit/618c5037a3d150d19940c0964d1a13d137896fcc))


### CI

* fix release-please permissions ([9c0a157](https://github.com/TimSchoenle/discord-alertmanager/commit/9c0a1576e2035f7cd81937850ecd197a40e2f456))


### Miscellaneous

* **deps:** update all non-major action updates (patch) ([#9](https://github.com/TimSchoenle/discord-alertmanager/issues/9)) ([3bbb99e](https://github.com/TimSchoenle/discord-alertmanager/commit/3bbb99ea8f0a0e2ce7b6e5cc3937df6f7527b8da))
