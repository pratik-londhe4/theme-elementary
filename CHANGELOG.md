# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- In the starter, release-please writes each release below from the Conventional Commit pull request titles merged to main, so don't add entries under `## Unreleased` here. Projects made from the starter keep `## Unreleased` for `npm run release:changelog`. -->

## Unreleased

## [3.0.0](https://github.com/pratik-londhe4/theme-elementary/compare/v2.0.1...v3.0.0) (2026-12-28)


### ⚠ BREAKING CHANGES

* **assets:** replace AssetLoaderTrait with AssetLoader class ([#705](https://github.com/pratik-londhe4/theme-elementary/issues/705))

### Added

* add [@package](https://github.com/package) tag and description ([9cb04aa](https://github.com/pratik-londhe4/theme-elementary/commit/9cb04aa221d11ac853d337ce30a556dda0b7aca7))
* add [@since](https://github.com/since) tags ([eb0e482](https://github.com/pratik-londhe4/theme-elementary/commit/eb0e482068c541c8e2be4de59ab5720cf7ace8bd))
* add bootstrap file to phpstan for defining constants ([6b33091](https://github.com/pratik-londhe4/theme-elementary/commit/6b330912cc4bea000397cd84802f06cda6d33660))
* add BrowserSync port configuration to .env.local.example and docs ([91b954c](https://github.com/pratik-londhe4/theme-elementary/commit/91b954cfd23d29bf2f894c44a95b258845adf8ff))
* add Copilot/AI instructions and framework instruction sync ([#708](https://github.com/pratik-londhe4/theme-elementary/issues/708)) ([3534df9](https://github.com/pratik-londhe4/theme-elementary/commit/3534df9a3db4f028153fd242b1d3f21f21a488b4))
* add dir tree for each path ([14d97a8](https://github.com/pratik-londhe4/theme-elementary/commit/14d97a85005aee8b6462390c1f064d43e46edbec))
* add empty baseline ([98cc596](https://github.com/pratik-londhe4/theme-elementary/commit/98cc5960e3d6d6dd910867875468334c9ada1fd0))
* Add example for JS modules ([f852ec6](https://github.com/pratik-londhe4/theme-elementary/commit/f852ec6798521ab32f9e1233106ed3a2f312ea40))
* add filter and constant ([3ba0cb9](https://github.com/pratik-londhe4/theme-elementary/commit/3ba0cb9a606b5ed2e68a31817827128179a36249))
* add live reload via BrowserSync ([bee5ac9](https://github.com/pratik-londhe4/theme-elementary/commit/bee5ac96aad6c635fca4aea6a0327de9dc0ecac6))
* add phpstan and resolve issues ([b1e6215](https://github.com/pratik-londhe4/theme-elementary/commit/b1e6215a7f351f297bc83662dd8df626d5649bda))
* add PostCSS configuration for Tailwind CSS support ([6a0c0e9](https://github.com/pratik-londhe4/theme-elementary/commit/6a0c0e9ab700eff5bfa8056b3d5f4e64c5eaf726))
* add sniffs for PSR4 conventions ([78caffb](https://github.com/pratik-londhe4/theme-elementary/commit/78caffb6816144a510b7c5dff759ad4630dc731c))
* add source dir ([5653c98](https://github.com/pratik-londhe4/theme-elementary/commit/5653c982295dd91403a18da9f3158c8a0ab23f75))
* add Tailwind CSS as a scaffold feature ([#718](https://github.com/pratik-londhe4/theme-elementary/issues/718)) ([0f6f471](https://github.com/pratik-londhe4/theme-elementary/commit/0f6f471df625d5591671d3069e57a2b06eba9c7d))
* add Tailwind CSS integration details to the development guide ([051b4ca](https://github.com/pratik-londhe4/theme-elementary/commit/051b4cad88032aaadefb46191c62478eac0fde8d))
* add THEME_ELEMENTARY_DISABLE_BROWSER_SYNC and BS_PORT support ([bff802c](https://github.com/pratik-londhe4/theme-elementary/commit/bff802c8888dadbae7e98e231c6062a4e86ad1c1))
* add watch options to Webpack configuration ([0234ec6](https://github.com/pratik-londhe4/theme-elementary/commit/0234ec6e419fba7e3e1490446b798ff7c75aac89))
* address issue with the analyseAndScan and scanFiles ([50374ec](https://github.com/pratik-londhe4/theme-elementary/commit/50374ecf41e8e8b22b9cc6799a818e97ebaa089f))
* AI skills, Logger service, and graphify knowledge graph ([#726](https://github.com/pratik-londhe4/theme-elementary/issues/726)) ([21ddd31](https://github.com/pratik-londhe4/theme-elementary/commit/21ddd310927badbba5b139bbfe81a609c44d49f9))
* **components:** wire framework ComponentLoader ([65634b9](https://github.com/pratik-londhe4/theme-elementary/commit/65634b92e4ad55bad9c1d4f3a10194042ff74b7e))
* enable HMR for blocks in start script and update webpack config for dev server ([24090e9](https://github.com/pratik-londhe4/theme-elementary/commit/24090e935ccae7309b9181bfb334d79629b8d478))
* enable Tailwind CSS support by adding configuration and styles ([fea00c9](https://github.com/pratik-londhe4/theme-elementary/commit/fea00c9e27057784fa6b82564560c1cdb28e2214))
* **encryption:** add a shared Encryption service over the framework Encryptor ([#713](https://github.com/pratik-londhe4/theme-elementary/issues/713)) ([9149001](https://github.com/pratik-londhe4/theme-elementary/commit/91490019978631f99e9c494c40b35e31b22f4826))
* enqueue BrowserSync client in local environment ([a41a661](https://github.com/pratik-londhe4/theme-elementary/commit/a41a6616666809bae97080f65540d22b2a8e50db))
* feature-flag system over framework FeatureSelector ([#714](https://github.com/pratik-londhe4/theme-elementary/issues/714)) ([8906a1d](https://github.com/pratik-londhe4/theme-elementary/commit/8906a1dc626de9816e5eefbe2d26ddd99c136623))
* fix phpcs, package name and strict typing ([8726699](https://github.com/pratik-londhe4/theme-elementary/commit/8726699b5787cdb18717af3a1ea8ee20d7b0791d))
* hot reload ([c166ed4](https://github.com/pratik-londhe4/theme-elementary/commit/c166ed4cd6ca720e78ab423578bb9981962b5224))
* modify start script, remove dev ([b76ec0a](https://github.com/pratik-londhe4/theme-elementary/commit/b76ec0a49ebe37b5d1eebb83e53eedf18361cc46))
* remove [@return](https://github.com/return) void in function comment ([b77068d](https://github.com/pratik-londhe4/theme-elementary/commit/b77068dc230080979063ad74592cb37146e5ac85))
* remove autoprefixer dependency from package.json ([b1e90da](https://github.com/pratik-londhe4/theme-elementary/commit/b1e90da1989986fc0295e83a1df0869382a943cc))
* remove autoprefixer from package-lock.json ([3ddb7fd](https://github.com/pratik-londhe4/theme-elementary/commit/3ddb7fdf53aaebfdf799288e07f1f31450cb401e))
* resolve phpcs issues ([cab57d3](https://github.com/pratik-londhe4/theme-elementary/commit/cab57d3dfd2196edbb3cd2c88324c8c5b298afb6))
* **scaffold:** declare feature config (manage mode ready) ([4e3bf84](https://github.com/pratik-londhe4/theme-elementary/commit/4e3bf842113d729f6ba94c3afd706e2f1ec46fcd))
* **scaffold:** delegate theme setup to the shared engine ([bd98586](https://github.com/pratik-londhe4/theme-elementary/commit/bd9858642633cb1300a7ed2696b010b08522d149))
* **scaffold:** delegate theme setup to the shared wp-framework engine ([b3ddc06](https://github.com/pratik-londhe4/theme-elementary/commit/b3ddc0603cdb48940e26e24784410656c3dbe165))
* tailwind support ([c59f218](https://github.com/pratik-londhe4/theme-elementary/commit/c59f218027da9506316710836af51110312c7c5c))
* **templates:** add theme template loader via framework TemplateLoader ([#709](https://github.com/pratik-londhe4/theme-elementary/issues/709)) ([1bab6af](https://github.com/pratik-londhe4/theme-elementary/commit/1bab6af226b1b50b03a3c1345063e96cbcec74bf))
* update BrowserSync script enqueue to use null version ([723174d](https://github.com/pratik-londhe4/theme-elementary/commit/723174d710ff82f22e06bbf33ea00d212f78a178))
* update BrowserSync script handle to include theme version ([2da575d](https://github.com/pratik-londhe4/theme-elementary/commit/2da575d8e8450e753941cd54659dd7f81a4f1624))
* update deps in package .json ([7867b3b](https://github.com/pratik-londhe4/theme-elementary/commit/7867b3bc6986e4ecd3c47ecdf80aacf61577d648))
* update theme.json to v3 ([6a6426c](https://github.com/pratik-londhe4/theme-elementary/commit/6a6426cadde0a28e208ffb499a2a46b46896349f))
* update versions ([7376359](https://github.com/pratik-londhe4/theme-elementary/commit/73763597aa80b26d854b47910ae55f64080a34c6))
* Update webpack config to support modules ([bbbd6c9](https://github.com/pratik-londhe4/theme-elementary/commit/bbbd6c9b34b3675af51e2ea2a8a8c70cc63de35c))


### Fixed

* actually load the shared PHPStan baseline ([537168c](https://github.com/pratik-londhe4/theme-elementary/commit/537168c9f4d39280695524f3d42baececedc82e4))
* actually load the shared PHPStan baseline ([940d601](https://github.com/pratik-londhe4/theme-elementary/commit/940d601fcee87155f28b21ff17897c524db0c7cb))
* add markdown files to stylelintignore ([62fd3d6](https://github.com/pratik-londhe4/theme-elementary/commit/62fd3d6835fddd745bb56f4a8047f1bfb79c2439))
* add the import resolver ts dep ([6802de7](https://github.com/pratik-londhe4/theme-elementary/commit/6802de7bbde8ca7e025ecfc0f76a8818f9ea7b60))
* address feedback ([9dc6a43](https://github.com/pratik-londhe4/theme-elementary/commit/9dc6a4345a39fae56b41c723dab98c9a477af6c3))
* **build:** compile blocks under assets/build/blocks/ ([#707](https://github.com/pratik-londhe4/theme-elementary/issues/707)) ([5cb8d57](https://github.com/pratik-londhe4/theme-elementary/commit/5cb8d57e632232c20e74406ef73610e654cc75da))
* cast filemtime return value to string in get_file_version method ([35f27e0](https://github.com/pratik-londhe4/theme-elementary/commit/35f27e05f622362af7a253b0c8be1628e0878c66))
* **ci:** separate file and project lint commands ([#834](https://github.com/pratik-londhe4/theme-elementary/issues/834)) ([0bb2118](https://github.com/pratik-londhe4/theme-elementary/commit/0bb211824cb7cad5ba802cb4662fa86534f0fcf6))
* composer related issues ([65d57f4](https://github.com/pratik-londhe4/theme-elementary/commit/65d57f4fda2557b551f5c1b8bdf7ae6a54752a1b))
* **deps:** clear every security advisory before v2 moves to main ([#790](https://github.com/pratik-londhe4/theme-elementary/issues/790)) ([b88eb54](https://github.com/pratik-londhe4/theme-elementary/commit/b88eb545be25b46ae69d16435fd83fbc0abfa928))
* **deps:** pin webpack-dev-server to 6.0.0 to stop the block editor reload loop ([#846](https://github.com/pratik-londhe4/theme-elementary/issues/846)) ([c908371](https://github.com/pratik-londhe4/theme-elementary/commit/c908371b699b280fcee6fd3603b0ba3b25e4288a))
* **deps:** require patched Node for CVE-2026-111497 ([#820](https://github.com/pratik-londhe4/theme-elementary/issues/820)) ([58aaf12](https://github.com/pratik-londhe4/theme-elementary/commit/58aaf12c2795414c6d6e95fe75ffdaece910cfce))
* **deps:** update @wordpress/scripts to 37 and refresh stale npm overrides ([#842](https://github.com/pratik-londhe4/theme-elementary/issues/842)) ([3aa32b9](https://github.com/pratik-londhe4/theme-elementary/commit/3aa32b948da54756f704c565b3a18f186ac4ed1b))
* **deps:** update dev dependencies with security advisories ([#839](https://github.com/pratik-londhe4/theme-elementary/issues/839)) ([d09415e](https://github.com/pratik-londhe4/theme-elementary/commit/d09415e0151116c1480c6cf0c68a2f0a8777c8e8))
* eslint config ([33d2deb](https://github.com/pratik-londhe4/theme-elementary/commit/33d2deb35abf89533b9c09e184c85b1eb787b13e))
* eslint workflow ([ef64a66](https://github.com/pratik-londhe4/theme-elementary/commit/ef64a66179a46885e95d7dca588b83e210ce3cf2))
* Fixed phpcs issues ([3927a38](https://github.com/pratik-londhe4/theme-elementary/commit/3927a38191b34140384676b35b6171dcfe94341e))
* **i18n:** include theme.json and built block strings in the POT ([#849](https://github.com/pratik-londhe4/theme-elementary/issues/849)) ([c05c7f6](https://github.com/pratik-londhe4/theme-elementary/commit/c05c7f660a9b2ef4bf252843fc26516bca2a7a03))
* **init:** drop the docs workflow and starter descriptions ([#848](https://github.com/pratik-londhe4/theme-elementary/issues/848)) ([616d377](https://github.com/pratik-londhe4/theme-elementary/commit/616d377a799dba631a65629eb5d7cb046a98bffe))
* keep the plain theme bootstrap ([3012bf6](https://github.com/pratik-londhe4/theme-elementary/commit/3012bf62e5a025a0ee127671098746dc9b60c822))
* Made requested changes in feedback ([fead75c](https://github.com/pratik-londhe4/theme-elementary/commit/fead75c8d601a96ab41446c9a4cd3358ac326ad0))
* PHPCS comment formatting ([41b6c59](https://github.com/pratik-londhe4/theme-elementary/commit/41b6c59fce2448d820e6d54303573fa720b29570))
* README.md update. ([f4931d0](https://github.com/pratik-londhe4/theme-elementary/commit/f4931d0f831a29c76338931b6f85879381a1eb1f))
* regenerate package-lock ([1d37072](https://github.com/pratik-londhe4/theme-elementary/commit/1d37072003a2daaa460cec1f3e5774cfeb46a6d4))
* remove additional trailing space ([97bedf3](https://github.com/pratik-londhe4/theme-elementary/commit/97bedf3ec01205f0fc142e3d1b1b15436a3d0564))
* remove deprecated plugin ([3abca1c](https://github.com/pratik-londhe4/theme-elementary/commit/3abca1c8e51c7fcbc925f8a9830da2132f554169))
* remove ecmaVersion ([6cc98f0](https://github.com/pratik-londhe4/theme-elementary/commit/6cc98f0f7a06f80cd6e692bf1c61c2e9b23d8467))
* remove extra line breaks ([113b382](https://github.com/pratik-londhe4/theme-elementary/commit/113b38245f4300aab1ce424821da448c409ef7f1))
* remove ranges from overrides ([2f56374](https://github.com/pratik-londhe4/theme-elementary/commit/2f563743829c6f9a339c79039aa54fbd7ebabebd))
* remove tailwind and deps ([e31821c](https://github.com/pratik-londhe4/theme-elementary/commit/e31821ca64f433fb25cf441e60e322f9971b1291))
* remove unused dep ([fa46e50](https://github.com/pratik-londhe4/theme-elementary/commit/fa46e50e4406c86ea18a73501133dd3a590dced0))
* remove wordpress-stubs.php vendor ([e8282a6](https://github.com/pratik-londhe4/theme-elementary/commit/e8282a670c21c4cc87caaf60c9cdd55b8082880b))
* remove wp InvalidClassFileName & NotHyphenatedLowercase sniffs ([37adaa6](https://github.com/pratik-londhe4/theme-elementary/commit/37adaa651ede7e12dcfd39b408b120818f257933))
* replace short ternary with explicit ternary in get_asset_meta ([933429f](https://github.com/pratik-londhe4/theme-elementary/commit/933429f1556f67ca0f0577280877746f6200c246))
* resolve copilot reviews ([68445eb](https://github.com/pratik-londhe4/theme-elementary/commit/68445eb95d443fc34e89e28ed3c68c0a02639c44))
* resolve phpcs issues ([cfddf41](https://github.com/pratik-londhe4/theme-elementary/commit/cfddf415d8c4ff9ec6aff8c62415d3f4a96cf73d))
* resolve review feedback for frontend source reorganization ([5186ec4](https://github.com/pratik-londhe4/theme-elementary/commit/5186ec473624947a24b9aaedb519058d62fefb30))
* resolve serialize-javascript advisory and review dev audit findings ([c7707e4](https://github.com/pratik-londhe4/theme-elementary/commit/c7707e4fbf48654781473a1573d922e82137fe9c))
* resolve serialize-javascript advisory and review dev audit findings ([1e67f20](https://github.com/pratik-londhe4/theme-elementary/commit/1e67f20fcb627104357879bb019676b8b8ece8b2))
* resolve serialize-javascript and minimatch advisories via overrides ([0333f2a](https://github.com/pratik-londhe4/theme-elementary/commit/0333f2a516dcb0bf44962ed71bc4937370cf04a1))
* resolve strict type variable issues ([8e92d02](https://github.com/pratik-londhe4/theme-elementary/commit/8e92d02d664b652a3aa84f8de5763310c5780c2b))
* revert the ranges ([2b2aa50](https://github.com/pratik-londhe4/theme-elementary/commit/2b2aa5042165c21421f678665c8ec9eac6d0f273))
* rtl css path and css reload ([2d79a32](https://github.com/pratik-londhe4/theme-elementary/commit/2d79a3249ef8bda55f8d814883ed47b0145f58b0))
* **scaffold:** declare review/edit fields explicitly ([aa7d99c](https://github.com/pratik-londhe4/theme-elementary/commit/aa7d99cb55e1432098c29f367004c1a11567ef32))
* stop running the scaffolder from the prepare hook ([93d87ca](https://github.com/pratik-londhe4/theme-elementary/commit/93d87ca70fb9da541d2a012867e30b079952d24a))
* stop running the scaffolder from the prepare hook ([77dd8a8](https://github.com/pratik-londhe4/theme-elementary/commit/77dd8a893d438a1cde971fb6fb02130116ed6d7a))
* turn ghostMode off ([2c09222](https://github.com/pratik-londhe4/theme-elementary/commit/2c09222ed52be1f8f3d15eaf0ce379860a7284ee))
* turn ghostMode off ([151a4bb](https://github.com/pratik-londhe4/theme-elementary/commit/151a4bb55dc5f2a71e3307e5ce9ed21d6ec3d72f))
* typo ([6161512](https://github.com/pratik-londhe4/theme-elementary/commit/61615126af6c71816e917d20daaddc365d9ea9a0))
* Undo auto-formatting changes ([5b314e8](https://github.com/pratik-londhe4/theme-elementary/commit/5b314e8e35630e141f0b025e4931f090bd4c8d66))
* update comment ([28a011d](https://github.com/pratik-londhe4/theme-elementary/commit/28a011daed4e1e8903934ee0755293b2ae0db576))
* update constant name for Tailwind CSS support ([c32d013](https://github.com/pratik-londhe4/theme-elementary/commit/c32d0139337c257ee0d6985c2414f0f748510f23))
* update doc blocks and trait check ([0e239f1](https://github.com/pratik-londhe4/theme-elementary/commit/0e239f190066d2e99c4cf44f8217372e89e3ea8b))
* update docblock to correct values ([0b56932](https://github.com/pratik-londhe4/theme-elementary/commit/0b56932fa902e6a1b03dafbe24eb8e83cc455d83))
* update eslint version ([97fae5e](https://github.com/pratik-londhe4/theme-elementary/commit/97fae5ef6fe6780e629bfa8d5848f9a6f4ecd205))
* update spacing ([0cae641](https://github.com/pratik-londhe4/theme-elementary/commit/0cae641ff9e17a90f0838d30bd350ee6bf3592f1))
* update the return type message ([f01955a](https://github.com/pratik-londhe4/theme-elementary/commit/f01955a5732c3a85e55f71f052dd0e7dffb9b935))
* update WP requirement ot at least 6.6 ([2927aed](https://github.com/pratik-londhe4/theme-elementary/commit/2927aedbc2bc4ad175513f4ecdd4d0a8612f54ee))
* use [] consistently and remove bool from file type ([4212bb4](https://github.com/pratik-londhe4/theme-elementary/commit/4212bb47803e93140ffbd2c2227bc3cf3c62d9d5))
* use array&lt;string, mixed&gt; instead ([986aa71](https://github.com/pratik-londhe4/theme-elementary/commit/986aa71ec8cebda7083ed33caf6a815593ca38e0))
* wp-admin login and WP-CLI with the examples kept ([d8a88b4](https://github.com/pratik-londhe4/theme-elementary/commit/d8a88b4c7a5b55e4fe0c4846588a5d0c99fbb6f2))
* WP-CLI commands fail with the theme active ([17bdd31](https://github.com/pratik-londhe4/theme-elementary/commit/17bdd31e2df306d1f414978d3e50b250203f5d6c))


### Changed

* **deps-dev:** Bump @babel/core from 7.29.7 to 7.29.13 ([#857](https://github.com/pratik-londhe4/theme-elementary/issues/857)) ([0c641de](https://github.com/pratik-londhe4/theme-elementary/commit/0c641de34bbb8c983b767de4fcd56adda4bbbfc6))
* **deps-dev:** Bump @rtcamp/stylelint-config from 1.1.0 to 2.0.0 ([#858](https://github.com/pratik-londhe4/theme-elementary/issues/858)) ([685a8cf](https://github.com/pratik-londhe4/theme-elementary/commit/685a8cf0e0bc8a780996ef0ea25bb8d308bf9546))
* **deps-dev:** Bump browserslist from 4.29.3 to 4.29.5 ([#832](https://github.com/pratik-londhe4/theme-elementary/issues/832)) ([84a51b1](https://github.com/pratik-londhe4/theme-elementary/commit/84a51b104b8ef6218f5caa38f3fa59f33a393579))
* **deps-dev:** Bump browserslist from 4.29.5 to 4.29.6 ([#861](https://github.com/pratik-londhe4/theme-elementary/issues/861)) ([0377e53](https://github.com/pratik-londhe4/theme-elementary/commit/0377e536203d615b6a5ae5c2af0365768235268c))
* **deps-dev:** Bump cross-spawn from 7.0.6 to 7.1.2 ([#869](https://github.com/pratik-londhe4/theme-elementary/issues/869)) ([8b115ab](https://github.com/pratik-londhe4/theme-elementary/commit/8b115ab96012077b0b58790adbef6d0d9ad5a722))
* **deps-dev:** Bump dotenv from 18.0.4 to 18.0.9 ([#829](https://github.com/pratik-londhe4/theme-elementary/issues/829)) ([6e0f0b5](https://github.com/pratik-londhe4/theme-elementary/commit/6e0f0b57f6e1446f19a56c6a1742d02c113326a3))
* **deps-dev:** Bump dotenv from 18.0.9 to 18.0.10 ([#855](https://github.com/pratik-londhe4/theme-elementary/issues/855)) ([079af87](https://github.com/pratik-londhe4/theme-elementary/commit/079af87ec4bb96f3672d99bcce6e9149509eef1f))
* **deps-dev:** Bump eslint from 10.11.0 to 10.14.0 ([#837](https://github.com/pratik-londhe4/theme-elementary/issues/837)) ([9629c1e](https://github.com/pratik-londhe4/theme-elementary/commit/9629c1e10a99a1007e569a24acefa4a9351d67d8))
* **deps-dev:** Bump eslint-plugin-jest from 29.16.6 to 29.17.0 ([#831](https://github.com/pratik-londhe4/theme-elementary/issues/831)) ([e3158bc](https://github.com/pratik-londhe4/theme-elementary/commit/e3158bc05d9569d06b2b13aee158341c9502ce88))
* **deps-dev:** Bump eslint-plugin-jest from 29.17.0 to 29.17.5 ([#864](https://github.com/pratik-londhe4/theme-elementary/issues/864)) ([7af0d87](https://github.com/pratik-londhe4/theme-elementary/commit/7af0d87cafaeb6719ba7754376845aa70101618a))
* **deps-dev:** Bump globals from 17.6.0 to 17.14.0 ([#838](https://github.com/pratik-londhe4/theme-elementary/issues/838)) ([4ad8bc6](https://github.com/pratik-londhe4/theme-elementary/commit/4ad8bc6e20278e8481726d4158baa3bf4728f012))
* **deps-dev:** Bump lint-staged from 17.6.0 to 17.6.2 ([#859](https://github.com/pratik-londhe4/theme-elementary/issues/859)) ([9d23e68](https://github.com/pratik-londhe4/theme-elementary/commit/9d23e6885ae57c7b2412051a0ba096b94736ca81))
* **deps-dev:** Bump phpstan/phpstan-phpunit from 2.0.21 to 2.1.1 ([#826](https://github.com/pratik-londhe4/theme-elementary/issues/826)) ([c0ad46a](https://github.com/pratik-londhe4/theme-elementary/commit/c0ad46a66c7754a2f0514e6749b6f32468baa8f9))
* **deps-dev:** Bump phpstan/phpstan-phpunit from 2.1.1 to 2.1.7 ([#854](https://github.com/pratik-londhe4/theme-elementary/issues/854)) ([fee4ce1](https://github.com/pratik-londhe4/theme-elementary/commit/fee4ce1e97b37afe721b6c19eae23125b15574b5))
* **deps-dev:** Bump rtlcss from 4.3.0 to 4.4.0 ([#863](https://github.com/pratik-londhe4/theme-elementary/issues/863)) ([1ab7955](https://github.com/pratik-londhe4/theme-elementary/commit/1ab7955efff52e0057e18f044fefe3707e44b6ea))
* **deps-dev:** Bump terser from 5.51.2 to 5.51.4 ([#870](https://github.com/pratik-londhe4/theme-elementary/issues/870)) ([d2ca825](https://github.com/pratik-londhe4/theme-elementary/commit/d2ca825ef29582cb50ce79928a23c7c5b8a3cec0))
* **deps-dev:** Bump webpack from 5.112.2 to 5.113.0 ([#862](https://github.com/pratik-londhe4/theme-elementary/issues/862)) ([ac14626](https://github.com/pratik-londhe4/theme-elementary/commit/ac1462684d2262bb7395854b82d67846c380f1ba))
* **deps-dev:** Bump webpack-dev-server from 6.0.0 to 6.2.1 ([#865](https://github.com/pratik-londhe4/theme-elementary/issues/865)) ([5cc0b1a](https://github.com/pratik-londhe4/theme-elementary/commit/5cc0b1ab25877ae23d036cd579a9429737779a00))
* **deps-dev:** Bump wp-phpunit/wp-phpunit from 7.1.1 to 7.1.3 ([#825](https://github.com/pratik-londhe4/theme-elementary/issues/825)) ([07bdb0b](https://github.com/pratik-londhe4/theme-elementary/commit/07bdb0b245773372fb0790bce722c6a434243bfb))
* **deps-dev:** move to @rtcamp/eslint-config 2 and its Jest entry ([#847](https://github.com/pratik-londhe4/theme-elementary/issues/847)) ([dc96b6f](https://github.com/pratik-londhe4/theme-elementary/commit/dc96b6fb8dabb8f3a6845e55c0740f827bb7066d))
* **deps-dev:** update rtcamp/wp-phpstan and rtcamp/wp-phpcs to 2.0 ([#867](https://github.com/pratik-londhe4/theme-elementary/issues/867)) ([4588519](https://github.com/pratik-londhe4/theme-elementary/commit/4588519b2e227351e5a9d86a844713e9df1d49c3))
* **deps:** Bump amannn/action-semantic-pull-request ([30fc7bf](https://github.com/pratik-londhe4/theme-elementary/commit/30fc7bfd5d30f1e762173aef11aae1683d32792e))
* **deps:** Bump amannn/action-semantic-pull-request from 6.1.1 to 6.1.4 ([#852](https://github.com/pratik-londhe4/theme-elementary/issues/852)) ([30fc7bf](https://github.com/pratik-londhe4/theme-elementary/commit/30fc7bfd5d30f1e762173aef11aae1683d32792e))
* **deps:** combine fourteen Dependabot updates ([c49e333](https://github.com/pratik-londhe4/theme-elementary/commit/c49e333ffd96122cb8c68bde73840ffad87236e3))
* **deps:** combine fourteen Dependabot updates ([c64dd68](https://github.com/pratik-londhe4/theme-elementary/commit/c64dd683623d08cc96e7b3f598d0deae93f7af17))
* **deps:** match package versions with plugin-elementary and WordPress 6.9 ([#888](https://github.com/pratik-londhe4/theme-elementary/issues/888)) ([8351048](https://github.com/pratik-londhe4/theme-elementary/commit/8351048f1daa13ef6444e3b5adf1a98bf64326a9))
* require WordPress 6.9 or newer ([#886](https://github.com/pratik-londhe4/theme-elementary/issues/886)) ([c95281f](https://github.com/pratik-londhe4/theme-elementary/commit/c95281f5868115b13aeaea99492f51ec43f2ac08))
* **test:** reuse a running wp-env test environment ([#850](https://github.com/pratik-londhe4/theme-elementary/issues/850)) ([7c87a15](https://github.com/pratik-londhe4/theme-elementary/commit/7c87a156c003b41dbfd6c63119df3fec554f629b))


### Code Refactoring

* **assets:** replace AssetLoaderTrait with AssetLoader class ([#705](https://github.com/pratik-londhe4/theme-elementary/issues/705)) ([a83e275](https://github.com/pratik-londhe4/theme-elementary/commit/a83e275c6fc837cafe8d2bf1aac4e52b3378ac4d))

## [2.0.1](https://github.com/rtCamp/theme-elementary/compare/v2.0.0...v2.0.1) (2026-11-11)


### Fixed

* **ci:** separate file and project lint commands ([#834](https://github.com/rtCamp/theme-elementary/issues/834)) ([0bb2118](https://github.com/rtCamp/theme-elementary/commit/0bb211824cb7cad5ba802cb4662fa86534f0fcf6))
* **deps:** pin webpack-dev-server to 6.0.0 to stop the block editor reload loop ([#846](https://github.com/rtCamp/theme-elementary/issues/846)) ([c908371](https://github.com/rtCamp/theme-elementary/commit/c908371b699b280fcee6fd3603b0ba3b25e4288a))
* **deps:** require patched Node for CVE-2026-111497 ([#820](https://github.com/rtCamp/theme-elementary/issues/820)) ([58aaf12](https://github.com/rtCamp/theme-elementary/commit/58aaf12c2795414c6d6e95fe75ffdaece910cfce))
* **deps:** update @wordpress/scripts to 37 and refresh stale npm overrides ([#842](https://github.com/rtCamp/theme-elementary/issues/842)) ([3aa32b9](https://github.com/rtCamp/theme-elementary/commit/3aa32b948da54756f704c565b3a18f186ac4ed1b))
* **deps:** update dev dependencies with security advisories ([#839](https://github.com/rtCamp/theme-elementary/issues/839)) ([d09415e](https://github.com/rtCamp/theme-elementary/commit/d09415e0151116c1480c6cf0c68a2f0a8777c8e8))


### Changed

* **deps-dev:** Bump browserslist from 4.29.3 to 4.29.5 ([#832](https://github.com/rtCamp/theme-elementary/issues/832)) ([84a51b1](https://github.com/rtCamp/theme-elementary/commit/84a51b104b8ef6218f5caa38f3fa59f33a393579))
* **deps-dev:** Bump dotenv from 18.0.4 to 18.0.9 ([#829](https://github.com/rtCamp/theme-elementary/issues/829)) ([6e0f0b5](https://github.com/rtCamp/theme-elementary/commit/6e0f0b57f6e1446f19a56c6a1742d02c113326a3))
* **deps-dev:** Bump eslint from 10.11.0 to 10.14.0 ([#837](https://github.com/rtCamp/theme-elementary/issues/837)) ([9629c1e](https://github.com/rtCamp/theme-elementary/commit/9629c1e10a99a1007e569a24acefa4a9351d67d8))
* **deps-dev:** Bump eslint-plugin-jest from 29.16.6 to 29.17.0 ([#831](https://github.com/rtCamp/theme-elementary/issues/831)) ([e3158bc](https://github.com/rtCamp/theme-elementary/commit/e3158bc05d9569d06b2b13aee158341c9502ce88))
* **deps-dev:** Bump globals from 17.6.0 to 17.14.0 ([#838](https://github.com/rtCamp/theme-elementary/issues/838)) ([4ad8bc6](https://github.com/rtCamp/theme-elementary/commit/4ad8bc6e20278e8481726d4158baa3bf4728f012))
* **deps-dev:** Bump phpstan/phpstan-phpunit from 2.0.21 to 2.1.1 ([#826](https://github.com/rtCamp/theme-elementary/issues/826)) ([c0ad46a](https://github.com/rtCamp/theme-elementary/commit/c0ad46a66c7754a2f0514e6749b6f32468baa8f9))
* **deps-dev:** Bump wp-phpunit/wp-phpunit from 7.1.1 to 7.1.3 ([#825](https://github.com/rtCamp/theme-elementary/issues/825)) ([07bdb0b](https://github.com/rtCamp/theme-elementary/commit/07bdb0b245773372fb0790bce722c6a434243bfb))

## 2.0.0 - 2026-10-01

v2 rebuilds the starter on rtCamp's shared WordPress stack: runtime code from [`rtcamp/wp-primitives`](https://github.com/rtCamp/wp-primitives), and setup, scaffolding, releases and lint configs from [`@rtcamp/wp-tooling`](https://github.com/rtCamp/wp-tooling) and the `@rtcamp` npm packages. It is a new starter, not an in-place upgrade: themes built on 1.x keep working as they are.

### Added

- `npm run init` turns the starter into your theme: name, namespace, text domain and prefixes, which example sets to keep, and which optional features to enable. Run it again later to manage features.
- Feature scaffolding with `npx wp-tooling add` (custom post types, blocks, REST controllers, WP-CLI commands, settings pages and more), with tests for what it generates.
- Optional development features: HMR (BrowserSync live reload for the frontend and React Fast Refresh for blocks) and Tailwind CSS v4 with theme tokens generated from `theme.json`.
- Theme services on `rtcamp/wp-primitives` ^2.1: asset loading, components, template parts, runtime feature flags under Settings → Features, logging and encryption.
- Example sets that init can keep or remove: button and card components, an interactive media-text block extension, a theme options settings page, an author bio shortcode and a page-creation pattern.
- PHPUnit and Jest suites, PHPCS with `rtcamp/wp-phpcs`, PHPStan with `rtcamp/wp-phpstan`, and ESLint and Stylelint with `@rtcamp/eslint-config` and `@rtcamp/stylelint-config`.
- CI through [rtCamp/wp-shared-workflows](https://github.com/rtCamp/wp-shared-workflows) (`@v1`): lint, Jest, build, and PHPUnit across PHP 8.2 to 8.4 and WordPress 6.5 to 7.0.
- AI tooling: shared conventions in `AGENTS.md`, Claude Code skills (`/init`, `/scaffold`, `/setup`), GitHub Copilot prompts and instructions synced from wp-primitives, and a committed knowledge graph in `graphify-out/`.
- Documentation, published at [opensource.rtcamp.com/theme-elementary](https://opensource.rtcamp.com/theme-elementary/).
- This changelog, and `release:bump` / `release:changelog` scripts provided by `@rtcamp/wp-tooling`.

### Changed

- **Breaking:** PSR-4 PHP under `inc/` (`Core/`, `Modules/`, `Abstracts/`, `Helpers/`) in the `rtCamp\Theme\Elementary` namespace, with a `Main` bootstrap and an `Autoloader`. Replaces 1.x's `inc/classes`, `inc/helpers` and `inc/traits`.
- **Breaking:** sources live in `src/` and build to `assets/build/`, with blocks under `assets/build/blocks/`. Builds use `@wordpress/scripts` 36.
- **Breaking:** requires PHP 8.2+, WordPress 6.6+ and Node.js 22.22.2+.
- **Breaking:** the Composer package is now `rtcamp/theme-elementary`.
- PHP tests run in their own wp-env environment (`.wp-env.tests.json`), so they never touch the development site.

## 1.0.1 - 2022-08-29

### Added

- Script and style injection samples.
- Theme screenshot images.

## 1.0.0 - 2022-08-26

First release: block templates, template parts and patterns, asset bundling with the WordPress coding standards, PHPCS and PHPCBF scripts, PHPUnit and Jest setups, and theme initialization.
