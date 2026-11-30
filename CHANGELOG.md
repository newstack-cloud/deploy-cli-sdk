# Changelog

## [0.10.2](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.10.1...v0.10.2) (2026-11-30)


### Bug Fixes

* **stateio:** tell state written before encryption apart from a wrong key ([048dff0](https://github.com/newstack-cloud/deploy-cli-sdk/commit/048dff00176b94760175c8cd16ebdb6e48a5912e))


### Dependencies

* update blueprint, blueprint-state and deploy-engine-client to their latest releases ([9d37d8e](https://github.com/newstack-cloud/deploy-cli-sdk/commit/9d37d8e8bf22c11fd9338810902a7711203e5fd7))

## [0.10.1](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.10.0...v0.10.1) (2026-11-26)


### Bug Fixes

* **config:** treat a missing deploy config at the default path as no config ([27c3ab6](https://github.com/newstack-cloud/deploy-cli-sdk/commit/27c3ab601aad797fee7ff59b1b17a81f1c0d6ab0))

## [0.10.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.9.0...v0.10.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* **ui:** consts.FileSource* are now consts.FileLocation*; SelectFileConfig.SupportedSources is SupportedLocations; SelectFileSourceMsg is SelectFileLocationMsg with a Location field; SelectFileMsg.Source is SelectFileMsg.Location; SelectFileModel.SelectedSource() is SelectedLocation(). Code using the old names switches to the new ones. The error for a state file path that isn't s3://, gcs:// or azureblob:// now reads "unsupported location for path <path>: only s3://, gcs:// and azureblob:// are supported".

### refactor

* **ui:** call the file picker's choices locations, since it also picks where to save ([3bb6397](https://github.com/newstack-cloud/deploy-cli-sdk/commit/3bb6397854e0ae3e1d04b2330aff9fe596617715))


### Features

* encrypted files and objectstore state in the state import and export commands ([af5dab2](https://github.com/newstack-cloud/deploy-cli-sdk/commit/af5dab246c2488e7803e872d2c719e4197f5dca1))
* **stateio:** import and export objectstore and encrypted state ([94684b8](https://github.com/newstack-cloud/deploy-cli-sdk/commit/94684b84329b52c30f6a93af089dc7f6debcea84))


### Bug Fixes

* **tui:** resolve instance names before deploying and send the config when accepting drift ([a1496cc](https://github.com/newstack-cloud/deploy-cli-sdk/commit/a1496cc16fdafe8998440126ff5a39889537bd90))

## [0.9.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.8.1...v0.9.0) (2026-10-12)


### Features

* group expanded resources, filter panes by name and status, redact JSON output ([090eb53](https://github.com/newstack-cloud/deploy-cli-sdk/commit/090eb5362dde2ec44e487f088debffc160db25f6))


### Dependencies

* update fsouza/fake-gcs-server docker tag to v1.56.0 ([#52](https://github.com/newstack-cloud/deploy-cli-sdk/issues/52)) ([5533a61](https://github.com/newstack-cloud/deploy-cli-sdk/commit/5533a61f614ee8df5927bc02d369ea0d2640cabc))
* update fsouza/fake-gcs-server docker tag to v1.56.1 ([#54](https://github.com/newstack-cloud/deploy-cli-sdk/issues/54)) ([92e395b](https://github.com/newstack-cloud/deploy-cli-sdk/commit/92e395bb3ec6967f4b817ee04a67c63432db201c))
* update go dependencies ([#48](https://github.com/newstack-cloud/deploy-cli-sdk/issues/48)) ([5476cfa](https://github.com/newstack-cloud/deploy-cli-sdk/commit/5476cfadebd2ac6140a3c80b3a2e38c0b40ef0da))
* update go dependencies ([#50](https://github.com/newstack-cloud/deploy-cli-sdk/issues/50)) ([d767081](https://github.com/newstack-cloud/deploy-cli-sdk/commit/d7670818a662f1e05ad1ac579ed914334a7120ed))
* update go dependencies ([#53](https://github.com/newstack-cloud/deploy-cli-sdk/issues/53)) ([dbabb77](https://github.com/newstack-cloud/deploy-cli-sdk/commit/dbabb7732ab363827ffcf21dc39efb885deba0bc))
* update go dependencies ([#55](https://github.com/newstack-cloud/deploy-cli-sdk/issues/55)) ([fa97fb3](https://github.com/newstack-cloud/deploy-cli-sdk/commit/fa97fb35d1dcb8257ef281357aca6e06a5db0c02))
* update go dependencies ([#57](https://github.com/newstack-cloud/deploy-cli-sdk/issues/57)) ([1c8db03](https://github.com/newstack-cloud/deploy-cli-sdk/commit/1c8db03a0279daca67aaba5993d5a262bb56476f))
* update go dependencies ([#58](https://github.com/newstack-cloud/deploy-cli-sdk/issues/58)) ([4924a47](https://github.com/newstack-cloud/deploy-cli-sdk/commit/4924a47e10864c1f618481c3cd2684ee7c855d21))
* update go dependencies ([#60](https://github.com/newstack-cloud/deploy-cli-sdk/issues/60)) ([801cd0c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/801cd0ccccce79620cc17bc93fa35e1e4e5441bf))
* update go dependencies ([#61](https://github.com/newstack-cloud/deploy-cli-sdk/issues/61)) ([2fe6414](https://github.com/newstack-cloud/deploy-cli-sdk/commit/2fe64148e697b35bb8461f7bda3f93592a766a19))
* update go dependencies ([#63](https://github.com/newstack-cloud/deploy-cli-sdk/issues/63)) ([2828b02](https://github.com/newstack-cloud/deploy-cli-sdk/commit/2828b02423d3ad041f3a0fdf54ccffdcda8607d1))
* update go dependencies ([#64](https://github.com/newstack-cloud/deploy-cli-sdk/issues/64)) ([41ce1bf](https://github.com/newstack-cloud/deploy-cli-sdk/commit/41ce1bf23e12d7b92b2a0e11d96a37008ce74d91))
* update migrate/migrate docker tag to v4.20.1 ([#59](https://github.com/newstack-cloud/deploy-cli-sdk/issues/59)) ([dd7c059](https://github.com/newstack-cloud/deploy-cli-sdk/commit/dd7c059546802d9ee272813a49af614b18b0617c))
* update postgres docker tag to v17.11 ([#51](https://github.com/newstack-cloud/deploy-cli-sdk/issues/51)) ([bde20dc](https://github.com/newstack-cloud/deploy-cli-sdk/commit/bde20dc9560ac053c4d43ca9d97a6cb6b7066ea2))
* update yarn to v4.18.1 ([#62](https://github.com/newstack-cloud/deploy-cli-sdk/issues/62)) ([5809db2](https://github.com/newstack-cloud/deploy-cli-sdk/commit/5809db2a7f98a20bf2d9f9bdfcac977657be776f))

## [0.8.1](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.8.0...v0.8.1) (2026-08-08)


### Bug Fixes

* add missing operation config for destroy ([3617e0d](https://github.com/newstack-cloud/deploy-cli-sdk/commit/3617e0d5197a471624c853a19b64f23e466d5ece))

## [0.8.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.7.0...v0.8.0) (2026-08-08)


### Features

* pass blueprint operation config to engine across validate, stage and deploy ([7e3c1ae](https://github.com/newstack-cloud/deploy-cli-sdk/commit/7e3c1aef81d235bcf171a987c386d238258b5fff))


### Dependencies

* update go dependencies ([#37](https://github.com/newstack-cloud/deploy-cli-sdk/issues/37)) ([4a13a7a](https://github.com/newstack-cloud/deploy-cli-sdk/commit/4a13a7ade15bce698b05260e49b72c6684b0d513))
* update go dependencies ([#45](https://github.com/newstack-cloud/deploy-cli-sdk/issues/45)) ([8f4bfb8](https://github.com/newstack-cloud/deploy-cli-sdk/commit/8f4bfb86cceeb24a8aeb796f940ef734873751c1))
* update postgres docker tag to v17.10 ([#38](https://github.com/newstack-cloud/deploy-cli-sdk/issues/38)) ([bf26f9c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/bf26f9c717f34d7d24be1761d597a03acbeee608))
* update yarn to v4.17.1 ([#39](https://github.com/newstack-cloud/deploy-cli-sdk/issues/39)) ([3187824](https://github.com/newstack-cloud/deploy-cli-sdk/commit/318782493ba9c0df11403261193fa27efe8bd5d6))
* update yarn to v4.18.0 ([#46](https://github.com/newstack-cloud/deploy-cli-sdk/issues/46)) ([62b05ae](https://github.com/newstack-cloud/deploy-cli-sdk/commit/62b05ae4be2797b5ea8dda43200deec7679d75c8))

## [0.7.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.6.0...v0.7.0) (2026-07-26)


### Features

* thread cancellable context through tuis, remove model-cast panics, parameterise drift branding ([2fd958c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/2fd958c5b87e49698ecc702ba7118c331d78bc4f))


### Dependencies

* update aws-sdk-go-v2 monorepo ([#29](https://github.com/newstack-cloud/deploy-cli-sdk/issues/29)) ([7c4166b](https://github.com/newstack-cloud/deploy-cli-sdk/commit/7c4166bfc38b7e11d1770368929a7d1bda7c38bf))
* update azure-sdk-for-go monorepo ([#30](https://github.com/newstack-cloud/deploy-cli-sdk/issues/30)) ([90f2040](https://github.com/newstack-cloud/deploy-cli-sdk/commit/90f2040fa9aa3ff3eda8acf7db573654c317f59f))
* update fsouza/fake-gcs-server docker tag to v1.55.1 ([#31](https://github.com/newstack-cloud/deploy-cli-sdk/issues/31)) ([8b03a5c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/8b03a5c2c17121271a52e65b5a6fd85dd0097983))
* update github.com/charmbracelet/x/exp/teatest digest to bb9a970 ([#27](https://github.com/newstack-cloud/deploy-cli-sdk/issues/27)) ([44f44d0](https://github.com/newstack-cloud/deploy-cli-sdk/commit/44f44d033060f89d1ada96a5cfd0cef433ee6249))
* update localstack/localstack docker tag to v4.14.0 ([#32](https://github.com/newstack-cloud/deploy-cli-sdk/issues/32)) ([f2d9e49](https://github.com/newstack-cloud/deploy-cli-sdk/commit/f2d9e49721ad7c37e493e2b9a05c7dc323582995))
* update migrate/migrate docker tag to v4.19.1 ([#33](https://github.com/newstack-cloud/deploy-cli-sdk/issues/33)) ([9881bfb](https://github.com/newstack-cloud/deploy-cli-sdk/commit/9881bfb5916a6988ed53e3551f9c769b2fd45bf6))
* update module cloud.google.com/go/storage to v1.63.1 ([#34](https://github.com/newstack-cloud/deploy-cli-sdk/issues/34)) ([c6099d8](https://github.com/newstack-cloud/deploy-cli-sdk/commit/c6099d84c43877fc6052549cde7657a31a469711))
* update module github.com/burntsushi/toml to v1.6.0 ([#35](https://github.com/newstack-cloud/deploy-cli-sdk/issues/35)) ([e068e6c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/e068e6c231e0011ff9a8a3e5c79a56bf50416b66))
* update module github.com/charmbracelet/bubbles to v0.21.1 ([#28](https://github.com/newstack-cloud/deploy-cli-sdk/issues/28)) ([22ae3ff](https://github.com/newstack-cloud/deploy-cli-sdk/commit/22ae3ff5a1be43a0d97ea012d0df434cd01db2a4))
* update module github.com/jackc/pgx/v5 to v5.10.0 ([#36](https://github.com/newstack-cloud/deploy-cli-sdk/issues/36)) ([2752d41](https://github.com/newstack-cloud/deploy-cli-sdk/commit/2752d415804403bc52a04321b9c0cfd9abaddff0))
* update module github.com/newstack-cloud/bluelink/libs/deploy-engine-client to v0.5.1 ([#25](https://github.com/newstack-cloud/deploy-cli-sdk/issues/25)) ([c270665](https://github.com/newstack-cloud/deploy-cli-sdk/commit/c270665c188b2486eb41886d3684acf6fbb126e9))

## [0.6.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.5.0...v0.6.0) (2026-07-19)


### Features

* add support for rendering link intermediary changes as distinct section ([86130cb](https://github.com/newstack-cloud/deploy-cli-sdk/commit/86130cb0974a84e08c34882a89fedd465553e479))


### Bug Fixes

* update module github.com/newstack-cloud/bluelink/libs/blueprint to v0.51.2 ([a338284](https://github.com/newstack-cloud/deploy-cli-sdk/commit/a338284ad3e151f5d577713ec6fe57546d38266c))
* update module github.com/newstack-cloud/bluelink/libs/blueprint-state to v0.8.3 ([#22](https://github.com/newstack-cloud/deploy-cli-sdk/issues/22)) ([63884dd](https://github.com/newstack-cloud/deploy-cli-sdk/commit/63884ddb6fd01d38da97179c80f12b9d5522a208))

## [0.5.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.4.0...v0.5.0) (2026-06-01)


### Features

* add support for blueprint language ([9efaff6](https://github.com/newstack-cloud/deploy-cli-sdk/commit/9efaff696dc00f20769701a6b6156fa8fb292f1e))

## [0.4.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.3.1...v0.4.0) (2026-05-09)


### Features

* add support for transform validation options ([0750b07](https://github.com/newstack-cloud/deploy-cli-sdk/commit/0750b07bf7e68a62f58bf8797ec4c5b4f1cdab01))

## [0.3.1](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.3.0...v0.3.1) (2026-04-26)


### Dependencies

* bump up bluelink libs including various fixes ([9f5627c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/9f5627cf2b121a5a7b5648312c95cb61f98111c0))

## [0.3.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.2.1...v0.3.0) (2026-04-21)


### Features

* **deploy-cli-sdk:** add support for resource retention via removal policy ([a8c5ea6](https://github.com/newstack-cloud/deploy-cli-sdk/commit/a8c5ea608fe63c884398f1f4a8175a5a0aa260ff))

## [0.2.1](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.2.0...v0.2.1) (2026-04-19)


### Dependencies

* update blueprint, state and deploy engine client libs ([466d09e](https://github.com/newstack-cloud/deploy-cli-sdk/commit/466d09ec692f378e7b16d9a9e4aa66e38311661f))

## [0.2.0](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.6...v0.2.0) (2026-04-07)


### Features

* port bluelink cli commands and tuis for reuse in cli apps ([7a26112](https://github.com/newstack-cloud/deploy-cli-sdk/commit/7a26112bac323f87c2736b3ea4b58ab35d805ea5))


### Bug Fixes

* add behaviour to truncate long selected file paths ([4d85acd](https://github.com/newstack-cloud/deploy-cli-sdk/commit/4d85acd7e6021cc17f4c25e0b344e266841a6b23))
* correct race between waiting for next event and start staging command ([d44422f](https://github.com/newstack-cloud/deploy-cli-sdk/commit/d44422ffe2627889cd8b4cd0bdce729aaae803cf))

## [0.1.6](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.5...v0.1.6) (2026-01-12)


### Features

* add support for new cleanup tracking behaviour ([326bd16](https://github.com/newstack-cloud/deploy-cli-sdk/commit/326bd16312547864a28a294eeba6feb0835d4e32))

## [0.1.5](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.4...v0.1.5) (2026-01-10)


### Features

* add behaviour to skip default or other file selection when a default file is not provided ([9915a56](https://github.com/newstack-cloud/deploy-cli-sdk/commit/9915a56eda52432403c4d12daf0bb0c4c11acaf5))

## [0.1.4](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.3...v0.1.4) (2026-01-07)


### Features

* add general purpose file selector component supporting both remote and local file sources ([2a6128c](https://github.com/newstack-cloud/deploy-cli-sdk/commit/2a6128cd7fdf1a39cabb13cc69730b3e92d50069))

## [0.1.3](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.2...v0.1.3) (2026-01-06)


### Features

* add support for manually refreshing splitpane viewports ([5a95fcb](https://github.com/newstack-cloud/deploy-cli-sdk/commit/5a95fcbeb15f0ccade123c633b294295d9e499e4))
* add support for more deploy engine methods in stub engine ([03b5fc5](https://github.com/newstack-cloud/deploy-cli-sdk/commit/03b5fc53714b43076dcac97be30a4a8ce6d2ab0e))
* **deploy-cli-sdk:** add helpers and enhance shared functionality for deploy clis ([2f007b8](https://github.com/newstack-cloud/deploy-cli-sdk/commit/2f007b85dffc673da62f344fc999aa04d06d0190))
* update deploy engine interface to include listing blueprint instances ([575ffbc](https://github.com/newstack-cloud/deploy-cli-sdk/commit/575ffbc3d8cb5ed9f9d27e805c53e972dcff0c7e))


### Dependencies

* update bluelink libs ([e154ae2](https://github.com/newstack-cloud/deploy-cli-sdk/commit/e154ae2fd48f72b017f10e3818b81e8842254920))

## [0.1.2](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.1...v0.1.2) (2025-12-10)


### Features

* add helper functions for strings used in cli outputs ([9caa305](https://github.com/newstack-cloud/deploy-cli-sdk/commit/9caa305bcbf2faae32d6837cbf07aeece8b6943c))
* add shared helpers for headless (non-interactive) output ([6f23be6](https://github.com/newstack-cloud/deploy-cli-sdk/commit/6f23be682203d346b83f6fa0469026570c4ed7da))
* expand styles to include elements used in the split pane tui ([b201066](https://github.com/newstack-cloud/deploy-cli-sdk/commit/b201066816703e5cafcb3695e2b55b7cbd077781))
* expand test utils ([280ed31](https://github.com/newstack-cloud/deploy-cli-sdk/commit/280ed3196766f6b051de4f7080681e5bab7b7644))


### Dependencies

* bump the go-deps group across 1 directory with 3 updates ([5fdc924](https://github.com/newstack-cloud/deploy-cli-sdk/commit/5fdc9242cb1d154a4d517fde452b655a4e19d8f7))

## [0.1.1](https://github.com/newstack-cloud/deploy-cli-sdk/compare/v0.1.0...v0.1.1) (2025-12-08)


### Features

* add config provider that supports multiple config sources ([c13ae46](https://github.com/newstack-cloud/deploy-cli-sdk/commit/c13ae466706340403f2aad5e63223cc38f93b390))
* add helper and common interface for a deploy engine client ([de8753b](https://github.com/newstack-cloud/deploy-cli-sdk/commit/de8753bf2a3eb2d9aca13397c848a0ac618127e2))
* add shared select and list item components ([9806574](https://github.com/newstack-cloud/deploy-cli-sdk/commit/980657419fe0cdc8f8a64866a1f4d59c5ec4ac3a))
* add shared styles and project-specific color palettes ([4604a0f](https://github.com/newstack-cloud/deploy-cli-sdk/commit/4604a0f85272f7be02e4c39ac7760a44ac64491c))
* add shared utilities for headless command mode ([1c7f706](https://github.com/newstack-cloud/deploy-cli-sdk/commit/1c7f7069711d27ff4228595429b6ea2e01120ec7))
* add string helpers and shared constants ([8a18ea3](https://github.com/newstack-cloud/deploy-cli-sdk/commit/8a18ea366669c87e2289ed35b3a89db35cd0fa0f))
* add test utils that are to be used in library tests and by consumers ([5dbdb41](https://github.com/newstack-cloud/deploy-cli-sdk/commit/5dbdb41bf69eb4322afdcf72b08df3f1cc72ecae))
