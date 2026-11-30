# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [0.5.4](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.5.3...%40simplysf%2Fsimply-utam-core%400.5.4) (2026-11-29)

### Bug Fixes

- **deps:** bump @salesforce/core from 9.4.6 to 9.6.0 ([#52](https://github.com/SimplySF/simply-utam/issues/52)) ([f7480ae](https://github.com/SimplySF/simply-utam/commit/f7480ae404bc022d88b289c6c559347d8b3c5085))

## [0.5.3](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.5.2...%40simplysf%2Fsimply-utam-core%400.5.3) (2026-11-17)

### Bug Fixes

- **deps:** bump @cucumber/cucumber-expressions from 20.1.0 to 20.2.0 ([#39](https://github.com/SimplySF/simply-utam/issues/39)) ([2825e06](https://github.com/SimplySF/simply-utam/commit/2825e0639f28590dab644658d089f6ec28d41c64))

## [0.5.2](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.5.1...%40simplysf%2Fsimply-utam-core%400.5.2) (2026-11-17)

### Bug Fixes

- **deps:** bump prettier from 3.9.10 to 3.10.1 ([#40](https://github.com/SimplySF/simply-utam/issues/40)) ([c11d359](https://github.com/SimplySF/simply-utam/commit/c11d359232172a57ac8bfa30b320105aed63f666))

## [0.5.1](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.5.0...%40simplysf%2Fsimply-utam-core%400.5.1) (2026-11-17)

### Bug Fixes

- **deps:** bump @salesforce/core from 9.4.4 to 9.4.6 ([#38](https://github.com/SimplySF/simply-utam/issues/38)) ([b1b74d7](https://github.com/SimplySF/simply-utam/commit/b1b74d76839f27f2f12d353d6df6df5b55c50edf))

# [0.5.0](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.4.3...%40simplysf%2Fsimply-utam-core%400.5.0) (2026-11-12)

### Features

- **simply-utam-core:** prefix environment variables with SIMPLY_ ([#37](https://github.com/SimplySF/simply-utam/issues/37)) ([f94174f](https://github.com/SimplySF/simply-utam/commit/f94174f61c4d47d5b036455fda597cd6cabf4f97))

## [0.4.3](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.4.2...%40simplysf%2Fsimply-utam-core%400.4.3) (2026-11-08)

### Bug Fixes

- **deps:** bump @salesforce/core from 9.4.1 to 9.4.4 ([#34](https://github.com/SimplySF/simply-utam/issues/34)) ([40061ee](https://github.com/SimplySF/simply-utam/commit/40061ee717f7aa68465538b8c7926313ffc5416e))

## [0.4.2](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.4.1...%40simplysf%2Fsimply-utam-core%400.4.2) (2026-11-02)

**Note:** Version bump only for package @simplysf/simply-utam-core

## [0.4.1](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.4.0...%40simplysf%2Fsimply-utam-core%400.4.1) (2026-11-02)

**Note:** Version bump only for package @simplysf/simply-utam-core

# [0.4.0](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.3.2...%40simplysf%2Fsimply-utam-core%400.4.0) (2026-10-30)

### Bug Fixes

- give secondary template page objects unique names ([#26](https://github.com/SimplySF/simply-utam/issues/26)) ([9f3baad](https://github.com/SimplySF/simply-utam/commit/9f3baad5606c15849358c20eaf2a424ad1065bb4))

### BREAKING CHANGES

- simply-utam build now renames page objects generated
  from secondary LWC templates to <component><Template>, so tests that
  import one by its template name (pageObjects/fooTemplate) must import
  pageObjects/<component>FooTemplate instead, or run build --skip-names
  to keep the old names.

## [0.3.2](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.3.1...%40simplysf%2Fsimply-utam-core%400.3.2) (2026-10-26)

**Note:** Version bump only for package @simplysf/simply-utam-core

## [0.3.1](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.3.0...%40simplysf%2Fsimply-utam-core%400.3.1) (2026-10-26)

### Bug Fixes

- **deps:** bump @salesforce/core from 9.3.6 to 9.4.1 ([#21](https://github.com/SimplySF/simply-utam/issues/21)) ([2427d80](https://github.com/SimplySF/simply-utam/commit/2427d80e9dddab06a23c5ce59658abca8ed24dec))

# [0.3.0](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.2.0...%40simplysf%2Fsimply-utam-core%400.3.0) (2026-10-26)

### Features

- DOM snapshots for UTAM test authoring and failure diagnosis ([#20](https://github.com/SimplySF/simply-utam/issues/20)) ([560be28](https://github.com/SimplySF/simply-utam/commit/560be28390930af8a54d2ff6b4043cf7f24928ea)), closes [#id](https://github.com/SimplySF/simply-utam/issues/id)

# [0.2.0](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.1.3...%40simplysf%2Fsimply-utam-core%400.2.0) (2026-10-21)

### Bug Fixes

- let compiled page objects import each other ([#19](https://github.com/SimplySF/simply-utam/issues/19)) ([8e38a3c](https://github.com/SimplySF/simply-utam/commit/8e38a3ce0559296b90a1b55698ee7c8b686682e1))

### BREAKING CHANGES

- for a scoped package, init now writes the namespace with the scope
  ("@acme/my-app" instead of "my-app"). Existing projects keep their config until they re-run
  init --force. Pass --app-name my-app to keep the old namespace.

## [0.1.3](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.1.2...%40simplysf%2Fsimply-utam-core%400.1.3) (2026-10-19)

### Bug Fixes

- **deps:** bump prettier from 3.9.9 to 3.9.10 ([#14](https://github.com/SimplySF/simply-utam/issues/14)) ([ca2cbaf](https://github.com/SimplySF/simply-utam/commit/ca2cbaf3d1438d5dd44dfa1ae4da9eb0a9b96ee3))

## [0.1.2](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.1.1...%40simplysf%2Fsimply-utam-core%400.1.2) (2026-10-14)

### Bug Fixes

- **deps:** bump @salesforce/core from 9.2.0 to 9.3.6 ([#10](https://github.com/SimplySF/simply-utam/issues/10)) ([410df50](https://github.com/SimplySF/simply-utam/commit/410df50bbc85f43ec8563362c70d91dce97f8001))

## [0.1.1](https://github.com/SimplySF/simply-utam/compare/%40simplysf%2Fsimply-utam-core%400.1.0...%40simplysf%2Fsimply-utam-core%400.1.1) (2026-10-14)

### Bug Fixes

- add UTAM rules to .forceignore during init ([#7](https://github.com/SimplySF/simply-utam/issues/7)) ([c7737a7](https://github.com/SimplySF/simply-utam/commit/c7737a7fdee5ef06194b8526e838a1b911ca0985))

# 0.1.0 (2026-10-01)

### Features

- implement the SimplyUTAM framework ([#2](https://github.com/SimplySF/simply-utam/issues/2)) ([43ef999](https://github.com/SimplySF/simply-utam/commit/43ef999eb3ec62afb60301d574a010c6d9bc8a68))
- **simply-utam-core:** scaffold the monorepo and core library ([ea76fc9](https://github.com/SimplySF/simply-utam/commit/ea76fc9a87bff9540054fe7c8e956ac78aa656f1))
