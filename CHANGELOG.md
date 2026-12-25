# Changelog

## [0.17.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.17.0...v0.17.1) (2026-12-10)


### Bug Fixes

* **deps:** update opentelemetry-go monorepo to v1.48.0 ([#207](https://github.com/apeirora/showroom-msp-chat-ui/issues/207)) ([42a2af2](https://github.com/apeirora/showroom-msp-chat-ui/commit/42a2af24e1eafb7d5a817977f211c92880b39097))
* **release:** bake immutable image digests into packaged Helm chart ([#215](https://github.com/apeirora/showroom-msp-chat-ui/issues/215)) ([1abaf3d](https://github.com/apeirora/showroom-msp-chat-ui/commit/1abaf3d94941d03987e5b5ad3a055417005b1cac))

## [0.17.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.16.1...v0.17.0) (2026-11-17)


### Features

* **auth:** name the login Secret after its instance ([#191](https://github.com/apeirora/showroom-msp-chat-ui/issues/191)) ([e1846a6](https://github.com/apeirora/showroom-msp-chat-ui/commit/e1846a622d660662541a261348a4b9fed2156b8d))
* **chart:** list only Chat UI login Secrets on the Login Secrets page ([#192](https://github.com/apeirora/showroom-msp-chat-ui/issues/192)) ([8c266ba](https://github.com/apeirora/showroom-msp-chat-ui/commit/8c266ba9683241d7d07deb2aa89620ee37776610))


### Bug Fixes

* **deps:** update module github.com/evanphx/json-patch/v5 to v5.9.11 ([#178](https://github.com/apeirora/showroom-msp-chat-ui/issues/178)) ([9bbdb2d](https://github.com/apeirora/showroom-msp-chat-ui/commit/9bbdb2db0cc1354a588de24e8186ce350c84d7da))
* **deps:** update module sigs.k8s.io/yaml to v1.6.0 ([#175](https://github.com/apeirora/showroom-msp-chat-ui/issues/175)) ([a74e974](https://github.com/apeirora/showroom-msp-chat-ui/commit/a74e974dde0366c58e7423e11bfa0c309eda8b8a))
* **deps:** update opentelemetry-go monorepo to v1.47.0 ([#176](https://github.com/apeirora/showroom-msp-chat-ui/issues/176)) ([5760256](https://github.com/apeirora/showroom-msp-chat-ui/commit/576025695ee4cdeaa1525357b1b3e0911b5b333d))

## [0.16.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.16.0...v0.16.1) (2026-11-16)


### Bug Fixes

* **auth:** let the password sign-in form post carry its origin ([#186](https://github.com/apeirora/showroom-msp-chat-ui/issues/186)) ([7eb2341](https://github.com/apeirora/showroom-msp-chat-ui/commit/7eb2341e24e9ba938afb3bc1f15a368c88deb97f))

## [0.16.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.15.0...v0.16.0) (2026-11-16)


### Features

* **portal:** Show the instance password in a Login Secrets view ([#184](https://github.com/apeirora/showroom-msp-chat-ui/issues/184)) ([f951437](https://github.com/apeirora/showroom-msp-chat-ui/commit/f9514370875ddb0dcc5e858bfa966f6994387aba))

## [0.15.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.5...v0.15.0) (2026-11-16)


### Features

* **auth:** Give instances without a reviewed mapping a generated password ([#180](https://github.com/apeirora/showroom-msp-chat-ui/issues/180)) ([4c182fa](https://github.com/apeirora/showroom-msp-chat-ui/commit/4c182fadd853a2525af9520a92cf1f67972c46e5))


### Bug Fixes

* **deps:** update module go.opentelemetry.io/otel/sdk to v1.47.0 [security] ([#173](https://github.com/apeirora/showroom-msp-chat-ui/issues/173)) ([26441e4](https://github.com/apeirora/showroom-msp-chat-ui/commit/26441e42df0d11a1118dd2812ef643abed3e53e7))

## [0.14.5](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.4...v0.14.5) (2026-11-09)


### Bug Fixes

* **auth:** Enroll new Chat UI instances through trusted platform APIs ([#172](https://github.com/apeirora/showroom-msp-chat-ui/issues/172)) ([604312c](https://github.com/apeirora/showroom-msp-chat-ui/commit/604312cdf67e3f00f1d9df0f3ed8a982ca06e653))
* **deps:** update module go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp to v1.45.0 [security] ([#156](https://github.com/apeirora/showroom-msp-chat-ui/issues/156)) ([4563fe0](https://github.com/apeirora/showroom-msp-chat-ui/commit/4563fe059a62c72ee10193ce12a1e3385321f00c))

## [0.14.4](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.4-rc.4...v0.14.4) (2026-11-05)


### Documentation

* Describe the stable release track ([#151](https://github.com/apeirora/showroom-msp-chat-ui/issues/151)) ([4d943ab](https://github.com/apeirora/showroom-msp-chat-ui/commit/4d943ab6a0d82cc2b2f75a38ff7513920f60a686))

## [0.14.4-rc.4](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.4-rc.3...v0.14.4-rc.4) (2026-11-02)


### Bug Fixes

* **controller:** Allow WebUI initialization before access liveness ([#148](https://github.com/apeirora/showroom-msp-chat-ui/issues/148)) ([6610dcf](https://github.com/apeirora/showroom-msp-chat-ui/commit/6610dcf9288ce4d08aac85ee3f8ea7ae48ae174b))

## [0.14.4-rc.3](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.4-rc.2...v0.14.4-rc.3) (2026-11-02)


### Bug Fixes

* **controller:** normalize OAuth cookie secret encoding ([#146](https://github.com/apeirora/showroom-msp-chat-ui/issues/146)) ([03a0b03](https://github.com/apeirora/showroom-msp-chat-ui/commit/03a0b035cbad3006876003fdf0e85fafb6a66d4f))

## [0.14.4-rc.2](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.4-rc.1...v0.14.4-rc.2) (2026-11-02)


### Bug Fixes

* **controller:** preserve trusted CA rollback history ([#143](https://github.com/apeirora/showroom-msp-chat-ui/issues/143)) ([3dca6d9](https://github.com/apeirora/showroom-msp-chat-ui/commit/3dca6d995b3a20234e7fb3e6eba2e7571a5cd0cd))

## [0.14.4-rc.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.3...v0.14.4-rc.1) (2026-10-28)


### Bug Fixes

* Enforce Chat UI image, hostname and instance access policies ([#139](https://github.com/apeirora/showroom-msp-chat-ui/issues/139)) ([d3c1929](https://github.com/apeirora/showroom-msp-chat-ui/commit/d3c192926f5121248bc435a1e47023a11d33ca4d))
* **release:** Prepare Chat UI development prereleases ([#141](https://github.com/apeirora/showroom-msp-chat-ui/issues/141)) ([0d650c1](https://github.com/apeirora/showroom-msp-chat-ui/commit/0d650c1afb14fe0f1769d2e1b36ee0ffeea9ef02))

## [0.14.3](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.2...v0.14.3) (2026-10-15)


### Bug Fixes

* **chart:** isolate runtime namespaces and credential replicas ([#135](https://github.com/apeirora/showroom-msp-chat-ui/issues/135)) ([5ebf573](https://github.com/apeirora/showroom-msp-chat-ui/commit/5ebf573a6143f5f94e55b9b007fc1905edcb2c49))

## [0.14.2](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.1...v0.14.2) (2026-10-14)


### Bug Fixes

* **chart:** attach Chat UI to the account ([#132](https://github.com/apeirora/showroom-msp-chat-ui/issues/132)) ([5c78cae](https://github.com/apeirora/showroom-msp-chat-ui/commit/5c78caed6d62734b39b0e055de590e7f11402daa))

## [0.14.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.14.0...v0.14.1) (2026-10-13)


### Bug Fixes

* **chart:** Remove the shared API Sync Agent CRD ([#130](https://github.com/apeirora/showroom-msp-chat-ui/issues/130)) ([b573284](https://github.com/apeirora/showroom-msp-chat-ui/commit/b5732848df81de385913691e15f7c8fa2ac115f0))

## [0.14.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.13.1-rc...v0.14.0) (2026-10-13)


### Features

* **chart:** Configure physical customer namespaces ([#127](https://github.com/apeirora/showroom-msp-chat-ui/issues/127)) ([9845495](https://github.com/apeirora/showroom-msp-chat-ui/commit/9845495dd065dfbb989caad0da43c6cbcc613c34))


### Documentation

* Document the stable release transition ([#129](https://github.com/apeirora/showroom-msp-chat-ui/issues/129)) ([575f2c3](https://github.com/apeirora/showroom-msp-chat-ui/commit/575f2c3388eb03846a988f52cd43b017dc43792e))

## [0.13.1-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.13.0-rc...v0.13.1-rc) (2026-08-25)


### Bug Fixes

* **chart:** add top spacing to ORD details ([#121](https://github.com/apeirora/showroom-msp-chat-ui/issues/121)) ([1fa8bf1](https://github.com/apeirora/showroom-msp-chat-ui/commit/1fa8bf1b4c3a7a1c1b3cacaa9c8555aac79704f5))

## [0.13.0-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.6-rc...v0.13.0-rc) (2026-08-24)


### Features

* **marketplace:** Refine provider compatibility details ([#119](https://github.com/apeirora/showroom-msp-chat-ui/issues/119)) ([e007934](https://github.com/apeirora/showroom-msp-chat-ui/commit/e0079349622b31c887c2b29711be9130038d7119))

## [0.12.6-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.5-rc...v0.12.6-rc) (2026-08-24)


### Bug Fixes

* show required API details in ORD matches ([#117](https://github.com/apeirora/showroom-msp-chat-ui/issues/117)) ([8627dd4](https://github.com/apeirora/showroom-msp-chat-ui/commit/8627dd4fbc1004be1a26d46b69ade74b44d87bcd))

## [0.12.5-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.4-rc...v0.12.5-rc) (2026-08-24)


### Bug Fixes

* compact ORD provider matches ([#115](https://github.com/apeirora/showroom-msp-chat-ui/issues/115)) ([1e641f8](https://github.com/apeirora/showroom-msp-chat-ui/commit/1e641f813a3296fc4529caf1ad2b2fe4f87b75ea))

## [0.12.4-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.3-rc...v0.12.4-rc) (2026-08-24)


### Bug Fixes

* version provider detail extension URL ([#113](https://github.com/apeirora/showroom-msp-chat-ui/issues/113)) ([1051a11](https://github.com/apeirora/showroom-msp-chat-ui/commit/1051a113624582ce8de3070f1a1e04ff23234a50))

## [0.12.3-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.2-rc...v0.12.3-rc) (2026-08-24)


### Bug Fixes

* **metadata:** track provider chart revision ([#111](https://github.com/apeirora/showroom-msp-chat-ui/issues/111)) ([3d2f3b3](https://github.com/apeirora/showroom-msp-chat-ui/commit/3d2f3b3792d922419ec9a3790f1e6d8eceb262e5))

## [0.12.2-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.1-rc...v0.12.2-rc) (2026-08-24)


### Bug Fixes

* **release:** roll provider metadata after schema update ([#109](https://github.com/apeirora/showroom-msp-chat-ui/issues/109)) ([30e5e23](https://github.com/apeirora/showroom-msp-chat-ui/commit/30e5e234d9109048d8cfb3f520a12b55bf6d2643))

## [0.12.1-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.12.0-rc...v0.12.1-rc) (2026-08-17)


### Bug Fixes

* rename provider detail view extension field ([#107](https://github.com/apeirora/showroom-msp-chat-ui/issues/107)) ([4812f95](https://github.com/apeirora/showroom-msp-chat-ui/commit/4812f9549cc37c91361960b6f9decd0ce21e6037))

## [0.12.0-rc](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.11.0...v0.12.0-rc) (2026-08-15)


### Features

* add ORD provider details extension ([#102](https://github.com/apeirora/showroom-msp-chat-ui/issues/102)) ([aa3cf39](https://github.com/apeirora/showroom-msp-chat-ui/commit/aa3cf39199b7a1ca268fb81b023e6df856edf1cf))

## [0.11.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.8...v0.11.0) (2026-08-13)


### Features

* **ord:** Publish Chat UI discovery metadata ([#98](https://github.com/apeirora/showroom-msp-chat-ui/issues/98)) ([98cdf00](https://github.com/apeirora/showroom-msp-chat-ui/commit/98cdf003914f5607fb4f40c6c05fb2c5455e6d38))


### Bug Fixes

* **chart:** force ORD JSON media type ([#101](https://github.com/apeirora/showroom-msp-chat-ui/issues/101)) ([a6ecb82](https://github.com/apeirora/showroom-msp-chat-ui/commit/a6ecb82e6b39d849eb679ad0df8fed1f1efea3e4))
* **ord:** Enforce provider transport contract ([#100](https://github.com/apeirora/showroom-msp-chat-ui/issues/100)) ([e29f597](https://github.com/apeirora/showroom-msp-chat-ui/commit/e29f5971264edb82bd63907ab58c578c6ddb57bf))

## [0.10.8](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.7...v0.10.8) (2026-07-07)


### Bug Fixes

* **chart:** migrate pm-content resourceDefinition to portal-ui-lib &gt;=0.43 schema ([#95](https://github.com/apeirora/showroom-msp-chat-ui/issues/95)) ([437fea9](https://github.com/apeirora/showroom-msp-chat-ui/commit/437fea9b7162628ab4dd1f29d2d03ecca0a2510b))

## [0.10.7](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.6...v0.10.7) (2026-06-21)


### Bug Fixes

* **go:** rename module path to github.com/apeirora/showroom-msp-chat-ui ([d9fef39](https://github.com/apeirora/showroom-msp-chat-ui/commit/d9fef39402c2135379b7cabcb51a29d217ba3d29))
* use publicHost for chat UI portal ingress ([82d6adc](https://github.com/apeirora/showroom-msp-chat-ui/commit/82d6adc1c3d6c75c620ef9cf0f47d319d285b8a5))

## [0.10.6](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.5...v0.10.6) (2026-04-24)


### Bug Fixes

* **release:** make OCM publish non-blocking ([d78e5e1](https://github.com/apeirora/showroom-msp-chat-ui/commit/d78e5e12de5ebb9881581ec5c80f719722986cd3))

## [0.10.5](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.4...v0.10.5) (2026-04-24)


### Bug Fixes

* **release:** keep OCM resources by reference ([9f603e9](https://github.com/apeirora/showroom-msp-chat-ui/commit/9f603e9ca2fc7f3b6b11bc0ef0183b8dcb7d3cf4))

## [0.10.4](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.3...v0.10.4) (2026-04-24)


### Bug Fixes

* **controller:** reconcile Open WebUI env drift ([841328f](https://github.com/apeirora/showroom-msp-chat-ui/commit/841328f00e74aa46eb853e5507a08431b330797c))

## [0.10.3](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.2...v0.10.3) (2026-04-24)


### Bug Fixes

* **controller:** Tolerate slow Open WebUI startup ([9eb3a55](https://github.com/apeirora/showroom-msp-chat-ui/commit/9eb3a55d2031aa297a317106363ff9b3cdecd18b))

## [0.10.2](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.1...v0.10.2) (2026-04-24)


### Bug Fixes

* **chart:** name chat-ui-operator-ocm chart after its directory ([#73](https://github.com/apeirora/showroom-msp-chat-ui/issues/73)) ([57a9fe0](https://github.com/apeirora/showroom-msp-chat-ui/commit/57a9fe0b466ad0555ae4ad7dd2ff3a19b7130cd2))
* **chart:** rewrite workspace-scoped KCP kubeconfigs ([8c2e360](https://github.com/apeirora/showroom-msp-chat-ui/commit/8c2e360173ee2b59aea6c804f53995ffd0afdaaa))

## [0.10.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.10.0...v0.10.1) (2026-04-23)


### Bug Fixes

* **controller:** drop grok default, add stable WEBUI_SECRET_KEY ([#71](https://github.com/apeirora/showroom-msp-chat-ui/issues/71)) ([a67063a](https://github.com/apeirora/showroom-msp-chat-ui/commit/a67063a3082f65f0d1826e0f878cfcbe7f2f5202))

## [0.10.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.7...v0.10.0) (2026-04-22)


### Features

* **ci:** build multi-arch (amd64 + arm64) operator image ([#68](https://github.com/apeirora/showroom-msp-chat-ui/issues/68)) ([404828e](https://github.com/apeirora/showroom-msp-chat-ui/commit/404828ec38a69fc1062cee9e5f85c91502fdedb3))

## [0.9.7](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.6...v0.9.7) (2026-04-21)


### Bug Fixes

* **chart:** drop permissionClaims from chart, let sync-agent own them ([#66](https://github.com/apeirora/showroom-msp-chat-ui/issues/66)) ([70c6ad2](https://github.com/apeirora/showroom-msp-chat-ui/commit/70c6ad2ad232765ce326259af4e439ddf3a85d0f))

## [0.9.6](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.5...v0.9.6) (2026-04-21)


### Reverts

* **chart:** APIExport claim shape to verbs-only (no all:true) ([#64](https://github.com/apeirora/showroom-msp-chat-ui/issues/64)) ([67b80c6](https://github.com/apeirora/showroom-msp-chat-ui/commit/67b80c6cb0912f2e459bb0ebf73b21a7014b5278))

## [0.9.5](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.4...v0.9.5) (2026-04-21)


### Bug Fixes

* **chart:** APIExport claims need both verbs and all:true ([#62](https://github.com/apeirora/showroom-msp-chat-ui/issues/62)) ([ec08d3d](https://github.com/apeirora/showroom-msp-chat-ui/commit/ec08d3d66269a201f00cebd1af0f139bd90c4f6c))

## [0.9.4](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.3...v0.9.4) (2026-04-21)


### Bug Fixes

* **chart:** emit APIExport permissionClaims with all:true ([#60](https://github.com/apeirora/showroom-msp-chat-ui/issues/60)) ([500bd33](https://github.com/apeirora/showroom-msp-chat-ui/commit/500bd33cf9c216a5aeb847725baa4e311e0a7de0))

## [0.9.3](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.2...v0.9.3) (2026-04-21)


### Bug Fixes

* **ci:** recursively pull deps before packaging umbrella charts ([#58](https://github.com/apeirora/showroom-msp-chat-ui/issues/58)) ([47c26df](https://github.com/apeirora/showroom-msp-chat-ui/commit/47c26df367d243b1b9a9697a15517a4387000694))

## [0.9.2](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.1...v0.9.2) (2026-04-21)


### Bug Fixes

* **chart:** widen umbrella sub-chart version constraints ([#56](https://github.com/apeirora/showroom-msp-chat-ui/issues/56)) ([1eb50ce](https://github.com/apeirora/showroom-msp-chat-ui/commit/1eb50ceffbfbecaadc55eeb832533255f2f1b1ba))

## [0.9.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.9.0...v0.9.1) (2026-04-21)


### Bug Fixes

* **build:** bump builder image to golang:1.24 to match go.mod ([#54](https://github.com/apeirora/showroom-msp-chat-ui/issues/54)) ([e25af96](https://github.com/apeirora/showroom-msp-chat-ui/commit/e25af96275a4ba2697ace434d44fd02fdbeff77b))

## [0.9.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.8.0...v0.9.0) (2026-04-21)


### Features

* **charts:** add chat-ui-msp-app and chat-ui-pm-app umbrellas ([#53](https://github.com/apeirora/showroom-msp-chat-ui/issues/53)) ([6deea0d](https://github.com/apeirora/showroom-msp-chat-ui/commit/6deea0dc9642fa352411cfb3a74189d1c17cec8c))
* enable OCM component publishing ([973d59c](https://github.com/apeirora/showroom-msp-chat-ui/commit/973d59cdfba69a5b3756c0f70ff7a31b3acd6f0d))
* enable OCM component publishing ([d36b086](https://github.com/apeirora/showroom-msp-chat-ui/commit/d36b086e6e000594b1ca94fec7e5c032c5f94d34))


### Bug Fixes

* add chat-ui-ui to HELM_CHARTS and fix docs imageRepository default ([a7fc91b](https://github.com/apeirora/showroom-msp-chat-ui/commit/a7fc91bdf735ce45a10a7ed81e00bafb7479769f))
* build-local.sh chart output path and bootstrap imagePullSecrets ([dd70d2d](https://github.com/apeirora/showroom-msp-chat-ui/commit/dd70d2d8ef18ed00abee73a0714c09e77c189406))
* correct default VERSION to 0.8.0 ([abde29e](https://github.com/apeirora/showroom-msp-chat-ui/commit/abde29ea8e9ae6839e609c632c105d47dd65af3a))
* correct imagePullSecrets path for chat-ui chart ([2da5e3c](https://github.com/apeirora/showroom-msp-chat-ui/commit/2da5e3cdcbcaf57730cc6d62a36eb9de1235a0d6))
* correct imagePullSecrets path in bootstrap.yaml ([616b607](https://github.com/apeirora/showroom-msp-chat-ui/commit/616b607e9667819528f5299d36e8b1f3ff910dd1))
* **metadata:** remove tracked contact email ([#42](https://github.com/apeirora/showroom-msp-chat-ui/issues/42)) ([aa63854](https://github.com/apeirora/showroom-msp-chat-ui/commit/aa63854da28e0400a6b3fbe48468fa32ea873419))
* OCM chart consistency improvements ([94af2f2](https://github.com/apeirora/showroom-msp-chat-ui/commit/94af2f241be8287418f7513eda50b385aaa50e09))
* replace KRO with plain OCM resources (tested on cluster) ([d27aa62](https://github.com/apeirora/showroom-msp-chat-ui/commit/d27aa628e3a005c96271830e0e9c9cfec2851765))
* resolve merge conflict in bootstrap.yaml (take main) ([598d776](https://github.com/apeirora/showroom-msp-chat-ui/commit/598d776f52d3ba251cad49d3ae7c6c8084768798))
* resolve merge conflict in OCM installation docs ([2abee27](https://github.com/apeirora/showroom-msp-chat-ui/commit/2abee27f878ece4ff6b18f2e778f930023018cca))
* **sync-agent:** bump api-syncagent to 0.5.1 for hostAliases support ([#48](https://github.com/apeirora/showroom-msp-chat-ui/issues/48)) ([d4235a2](https://github.com/apeirora/showroom-msp-chat-ui/commit/d4235a293af3bc593511a385b9226d5d315d59fc))
* **sync-agent:** fix hostAliases format and add apiExportEndpointSliceName ([#49](https://github.com/apeirora/showroom-msp-chat-ui/issues/49)) ([4c7dbe1](https://github.com/apeirora/showroom-msp-chat-ui/commit/4c7dbe1e1568255d8706f8e97e23966746b1753b))
* update OCM chart for controller v0.29.0 API compatibility ([2aca207](https://github.com/apeirora/showroom-msp-chat-ui/commit/2aca207ef605fd4726e1c08e712d37f666a87c6c))

## [0.8.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.7.0...v0.8.0) (2026-03-03)


### Features

* **chart:** make replicas field required ([#31](https://github.com/apeirora/showroom-msp-chat-ui/issues/31)) ([b43b3a8](https://github.com/apeirora/showroom-msp-chat-ui/commit/b43b3a8023a5ff3fe4711073ecbed6b90be8b7f1))

## [0.7.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.6.1...v0.7.0) (2026-03-03)


### Features

* **ui:** replace replicas text input with dropdown selector ([#29](https://github.com/apeirora/showroom-msp-chat-ui/issues/29)) ([24d7c6d](https://github.com/apeirora/showroom-msp-chat-ui/commit/24d7c6d9f2b4125bebe335c36ae81f1b65ea7d6d))

## [0.6.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.6.0...v0.6.1) (2026-03-02)


### Bug Fixes

* **controller:** update secret references when credentialsSecretRef changes ([#27](https://github.com/apeirora/showroom-msp-chat-ui/issues/27)) ([f80e3bf](https://github.com/apeirora/showroom-msp-chat-ui/commit/f80e3bfa0bb97d9e383e20f6da5735aa62de5763))

## [0.6.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.5.5...v0.6.0) (2026-02-26)


### Features

* **controller:** add DNS resolution gate to readiness checks ([#25](https://github.com/apeirora/showroom-msp-chat-ui/issues/25)) ([e874510](https://github.com/apeirora/showroom-msp-chat-ui/commit/e874510f462591e0ac5d0fb9730ebebaeb524c00))

## [0.5.5](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.5.4...v0.5.5) (2026-02-26)


### Bug Fixes

* **controller:** Gate chat UI readiness on deployment and service health ([#23](https://github.com/apeirora/showroom-msp-chat-ui/issues/23)) ([03397fe](https://github.com/apeirora/showroom-msp-chat-ui/commit/03397fe1441e4ac251573cc4b3c63555c23148a5))

## [0.5.4](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.5.3...v0.5.4) (2026-02-18)


### Bug Fixes

* add required verbs field to v1alpha2 permissionClaims ([#21](https://github.com/apeirora/showroom-msp-chat-ui/issues/21)) ([7ea3c44](https://github.com/apeirora/showroom-msp-chat-ui/commit/7ea3c4423258ab9795316d1ab304ea6b67128cea))

## [0.5.3](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.5.2...v0.5.3) (2026-02-18)


### Bug Fixes

* remove v1alpha1 'all' field from permissionClaims ([#19](https://github.com/apeirora/showroom-msp-chat-ui/issues/19)) ([ec0d337](https://github.com/apeirora/showroom-msp-chat-ui/commit/ec0d3373b9d29e24c48caa1cf9f91ffa81e4df8d))

## [0.5.2](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.5.1...v0.5.2) (2026-02-18)


### Bug Fixes

* update APIExport apiVersion to v1alpha2 ([#17](https://github.com/apeirora/showroom-msp-chat-ui/issues/17)) ([02bccc9](https://github.com/apeirora/showroom-msp-chat-ui/commit/02bccc90e0e7f4c7d177a38649c2175cf223be75))

## [0.5.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.5.0...v0.5.1) (2026-02-17)


### Bug Fixes

* **chart:** sync chat-ui credential secret from kcp ([7425611](https://github.com/apeirora/showroom-msp-chat-ui/commit/74256113c489d806b277bc685ad40742ccb13b49))
* **core:** Restore ChatUI Credentials Secret dropdown ([49b49fb](https://github.com/apeirora/showroom-msp-chat-ui/commit/49b49fb795fe2305a41a6a94fda791b412a05fc6))
* **sync-agent:** sync chat-ui credential secret from kcp ([1406d17](https://github.com/apeirora/showroom-msp-chat-ui/commit/1406d175db8c9f6187555673dbc74fd6e6feabc5))
* **ui:** add versioned Chat UI pm-content schema metadata ([623d9a2](https://github.com/apeirora/showroom-msp-chat-ui/commit/623d9a21443ab88e4a6deddd45cb66a438e10d34))
* **ui:** restore Credentials Secret dropdown for ChatUI create form ([ecc7dfb](https://github.com/apeirora/showroom-msp-chat-ui/commit/ecc7dfbed45d68c16ba06d836a6711c0d678309b))

## [0.5.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.4.3...v0.5.0) (2026-02-15)


### Features

* **ui:** display Chat UI URL as clickable link ([#12](https://github.com/apeirora/showroom-msp-chat-ui/issues/12)) ([bc66cd8](https://github.com/apeirora/showroom-msp-chat-ui/commit/bc66cd8b1613fa11a84de9786c2dcc59939bb629))

## [0.4.3](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.4.2...v0.4.3) (2026-02-15)


### Bug Fixes

* trigger pod rollout when credentials secret changes ([#10](https://github.com/apeirora/showroom-msp-chat-ui/issues/10)) ([4a9eddc](https://github.com/apeirora/showroom-msp-chat-ui/commit/4a9eddc95c54fdff49d5c9f07ab2c1e186f8337b))

## [0.4.2](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.4.1...v0.4.2) (2026-01-29)


### Bug Fixes

* **pm-integration:** add RBAC for sync-agent virtual workspace access ([0d6dc25](https://github.com/apeirora/showroom-msp-chat-ui/commit/0d6dc25520eaab2b2b94bc0949c0d9018b313d50))

## [0.4.1](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.4.0...v0.4.1) (2025-12-02)


### Bug Fixes

* valid json ([316719d](https://github.com/apeirora/showroom-msp-chat-ui/commit/316719d34a60eb6ebf3984ab047f4613ada78b27))

## [0.4.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.3.0...v0.4.0) (2025-12-02)


### Features

* add SVG chat icon and update metadata to use it ([#7](https://github.com/apeirora/showroom-msp-chat-ui/issues/7)) ([b25fb86](https://github.com/apeirora/showroom-msp-chat-ui/commit/b25fb867c3d66b3b5e00f79bf6ffdbba1ef5d74c))
* dns tenants ([#5](https://github.com/apeirora/showroom-msp-chat-ui/issues/5)) ([0608d2c](https://github.com/apeirora/showroom-msp-chat-ui/commit/0608d2c908093c038aecfa80517c6d6cd84aecb7))

## [0.3.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.2.0...v0.3.0) (2025-12-01)


### Features

* update build-push and ci workflows to include chat-ui-ui component and comment out coverage steps ([#3](https://github.com/apeirora/showroom-msp-chat-ui/issues/3)) ([0c00373](https://github.com/apeirora/showroom-msp-chat-ui/commit/0c0037317a83ccdb645b65f6d52e03fd3c22235b))

## [0.2.0](https://github.com/apeirora/showroom-msp-chat-ui/compare/v0.1.0...v0.2.0) (2025-12-01)


### Features

* add code, ci/cd and Helm charts ([#1](https://github.com/apeirora/showroom-msp-chat-ui/issues/1)) ([1e89a3b](https://github.com/apeirora/showroom-msp-chat-ui/commit/1e89a3b16206c358d4edd9357336e603512a81bf))
