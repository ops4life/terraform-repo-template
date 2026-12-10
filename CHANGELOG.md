# Changelog

All notable changes to this project will be documented in this file.

## [1.20.6](https://github.com/ops4life/terraform-repo-template/compare/v1.20.5...v1.20.6) (2026-12-10)


### Bug Fixes

* **ci:** grant statuses:write permission for lint-pr workflow ([#133](https://github.com/ops4life/terraform-repo-template/issues/133)) ([90b260d](https://github.com/ops4life/terraform-repo-template/commit/90b260df636eac40a60ee8bdfbe7d157630b9b69))

## [1.20.5](https://github.com/ops4life/terraform-repo-template/compare/v1.20.4...v1.20.5) (2026-12-10)


### Bug Fixes

* **ci:** migrate pull_request_target workflows to pull_request and reuse update-license branch ([#132](https://github.com/ops4life/terraform-repo-template/issues/132)) ([160c469](https://github.com/ops4life/terraform-repo-template/commit/160c469ab2eadab85cf5319b0f8a489c08293c89))

## [1.20.4](https://github.com/ops4life/terraform-repo-template/compare/v1.20.3...v1.20.4) (2026-11-26)


### Bug Fixes

* **ci:** authenticate the gitleaks release lookup in pre-commit CI ([3791da6](https://github.com/ops4life/terraform-repo-template/commit/3791da682a422554822db7fe06ab0fbc5088aea9)), closes [#123](https://github.com/ops4life/terraform-repo-template/issues/123) [ops4life/org-maintenance#55](https://github.com/ops4life/org-maintenance/issues/55)

## [1.20.3](https://github.com/ops4life/terraform-repo-template/compare/v1.20.2...v1.20.3) (2026-11-26)


### Bug Fixes

* **ci:** stop Dependabot PRs failing on terraform-docs and tflint ([a555ddd](https://github.com/ops4life/terraform-repo-template/commit/a555ddd902e4e081f3c8c0df9d68a59000b8e122)), closes [#121](https://github.com/ops4life/terraform-repo-template/issues/121) [#122](https://github.com/ops4life/terraform-repo-template/issues/122) [ops4life/org-maintenance#55](https://github.com/ops4life/org-maintenance/issues/55)

## [1.20.2](https://github.com/ops4life/terraform-repo-template/compare/v1.20.1...v1.20.2) (2026-11-23)


### Bug Fixes

* **ci:** use Python 3.12 in docs-deploy ([#120](https://github.com/ops4life/terraform-repo-template/issues/120)) ([bbf3e7f](https://github.com/ops4life/terraform-repo-template/commit/bbf3e7ff44677a4ff0549bd9339ce4295e1fe993))

## [1.20.1](https://github.com/ops4life/terraform-repo-template/compare/v1.20.0...v1.20.1) (2026-11-13)


### Bug Fixes

* **ci:** stop running pre-commit auto-update on pull_request ([#118](https://github.com/ops4life/terraform-repo-template/issues/118)) ([ca60e45](https://github.com/ops4life/terraform-repo-template/commit/ca60e45003ae6b6b2f5b02cf2beaea867d45c657))

# [1.20.0](https://github.com/ops4life/terraform-repo-template/compare/v1.19.4...v1.20.0) (2026-11-09)


### Features

* **ci:** merge minor/patch Dependabot PRs as ops4life-otto after required checks pass ([#112](https://github.com/ops4life/terraform-repo-template/issues/112)) ([767edeb](https://github.com/ops4life/terraform-repo-template/commit/767edebfe0c901e7020841406bf9345d6ccb7389))

## [1.19.4](https://github.com/ops4life/terraform-repo-template/compare/v1.19.3...v1.19.4) (2026-11-09)


### Bug Fixes

* **ci:** full git fetch in pre-commit so mkdocs --strict passes ([#110](https://github.com/ops4life/terraform-repo-template/issues/110)) ([2a58650](https://github.com/ops4life/terraform-repo-template/commit/2a586501e52eb5fcf94f06479a64e6119057e968))

## [1.19.3](https://github.com/ops4life/terraform-repo-template/compare/v1.19.2...v1.19.3) (2026-11-09)


### Bug Fixes

* **ci:** pre-commit on Python 3.12 and regenerate the aws provider lock ([#109](https://github.com/ops4life/terraform-repo-template/issues/109)) ([63582c7](https://github.com/ops4life/terraform-repo-template/commit/63582c78102810cf7fc3db1e408c62cef3b6022f))

## [1.19.2](https://github.com/ops4life/terraform-repo-template/compare/v1.19.1...v1.19.2) (2026-11-09)


### Bug Fixes

* run pre-commit-ci on the PR head ([#106](https://github.com/ops4life/terraform-repo-template/issues/106)) ([a672c16](https://github.com/ops4life/terraform-repo-template/commit/a672c163e12228e7cb5b3b2af31df29f69a5d94c))

## [1.19.1](https://github.com/ops4life/terraform-repo-template/compare/v1.19.0...v1.19.1) (2026-11-07)


### Bug Fixes

* **checkov:** skip CKV_AWS_394 on aws_availability_zones data source ([#95](https://github.com/ops4life/terraform-repo-template/issues/95)) ([7a45167](https://github.com/ops4life/terraform-repo-template/commit/7a45167fd2fd9853be21d336af0e657080f6e120))
* **ci:** fall back to free gitleaks CLI when license secret is unavailable ([#94](https://github.com/ops4life/terraform-repo-template/issues/94)) ([6fffe46](https://github.com/ops4life/terraform-repo-template/commit/6fffe4655e80f1467a583c6b5ae79f30d86d088b))
* **ci:** install checkov with pipx to avoid breaking pre-commit's virtualenv ([#96](https://github.com/ops4life/terraform-repo-template/issues/96)) ([3a78e99](https://github.com/ops4life/terraform-repo-template/commit/3a78e9961d1871e95e480577a860604e0761702d))

# [1.19.0](https://github.com/ops4life/terraform-repo-template/compare/v1.18.0...v1.19.0) (2026-02-11)


### Bug Fixes

* **gitleaks:** add GITLEAKS_LICENSE environment variable for GitLeaks action ([c990b3a](https://github.com/ops4life/terraform-repo-template/commit/c990b3aab701642556e07b19aecd9c5434c614cd))


### Features

* **docs:** add MkDocs documentation site with GitHub Pages deployment ([#6](https://github.com/ops4life/terraform-repo-template/issues/6)) ([ba40171](https://github.com/ops4life/terraform-repo-template/commit/ba4017144aff3e2bb6872933c7971cdc315009ca))

# [1.18.0](https://github.com/ops4life/terraform-repo-template/compare/v1.17.0...v1.18.0) (2026-01-23)


### Features

* Update template-repo-sync.yaml ([694adc0](https://github.com/ops4life/terraform-repo-template/commit/694adc0dfc134eca8fc320239f1b3096123ecc08))

# [1.17.0](https://github.com/ops4life/terraform-repo-template/compare/v1.16.0...v1.17.0) (2026-01-17)


### Features

* Change license update to use repo owner name ([c4e879c](https://github.com/ops4life/terraform-repo-template/commit/c4e879c92a2efc6f34dd6b8c577886b94f5d015d))

# [1.16.0](https://github.com/duyluann/terraform-repo-template/compare/v1.15.0...v1.16.0) (2026-01-13)


### Features

* **devcontainer:** add missing pre-commit tools and improve terminal UX ([#133](https://github.com/duyluann/terraform-repo-template/issues/133)) ([c9270aa](https://github.com/duyluann/terraform-repo-template/commit/c9270aad5a0411635417e0b453e20796b75903a2))

# [1.15.0](https://github.com/duyluann/terraform-repo-template/compare/v1.14.1...v1.15.0) (2026-01-13)


### Features

* **devcontainer:** add terraform-docs and gitleaks to setup.sh ([#132](https://github.com/duyluann/terraform-repo-template/issues/132)) ([b031247](https://github.com/duyluann/terraform-repo-template/commit/b031247cd0b2b1ad5bbb570a9822ddc4b48374f6))
* **workflows:** update runners to ubuntu-24.04 and improve formatting ([#131](https://github.com/duyluann/terraform-repo-template/issues/131)) ([165dbd8](https://github.com/duyluann/terraform-repo-template/commit/165dbd8e5141173a2f6cd2f31709f297bb22cd1e))

## [1.14.1](https://github.com/duyluann/terraform-repo-template/compare/v1.14.0...v1.14.1) (2026-01-12)


### Bug Fixes

* **release:** configure semantic-release to trigger releases for refactor commits ([#130](https://github.com/duyluann/terraform-repo-template/issues/130)) ([77b7db9](https://github.com/duyluann/terraform-repo-template/commit/77b7db9cb86fed43a4513b9c5b5c287749a1dc25))

# [1.14.0](https://github.com/duyluann/terraform-repo-template/compare/v1.13.1...v1.14.0) (2025-11-18)


### Features

* **devcontainer:** add multi-cloud support for AWS, Azure, and GCP ([#119](https://github.com/duyluann/terraform-repo-template/issues/119)) ([f632bb0](https://github.com/duyluann/terraform-repo-template/commit/f632bb0fa64a67543a4614ace0da2f82e09c432e))

## [1.13.1](https://github.com/duyluann/terraform-repo-template/compare/v1.13.0...v1.13.1) (2025-11-18)


### Bug Fixes

* remove deprecated tfsec pre-commit hook ([#118](https://github.com/duyluann/terraform-repo-template/issues/118)) ([2685fb2](https://github.com/duyluann/terraform-repo-template/commit/2685fb23ffc431f3608929cbaaae59e517435fa4))

# [1.13.0](https://github.com/duyluann/terraform-repo-template/compare/v1.12.1...v1.13.0) (2025-11-17)


### Features

* implement comprehensive terraform best practices ([#115](https://github.com/duyluann/terraform-repo-template/issues/115)) ([4855d28](https://github.com/duyluann/terraform-repo-template/commit/4855d284cb7ff92b3dee085ec60483e55cae549e))

## [1.12.1](https://github.com/duyluann/terraform-repo-template/compare/v1.12.0...v1.12.1) (2025-08-13)


### Bug Fixes

* correct conditional logic for auto-merge PRs ([#98](https://github.com/duyluann/terraform-repo-template/issues/98)) ([de81fe8](https://github.com/duyluann/terraform-repo-template/commit/de81fe856027b5444763eec1c7c6a68cf5167323))

# [1.12.0](https://github.com/duyluann/terraform-repo-template/compare/v1.11.0...v1.12.0) (2025-07-20)


### Features

* Add GitHub Actions workflow for auto-merging bot PRs ([#93](https://github.com/duyluann/terraform-repo-template/issues/93)) ([0210285](https://github.com/duyluann/terraform-repo-template/commit/021028519b7c2fdf52cc6721078d0bb745577e07))

# [1.11.0](https://github.com/duyluann/terraform-repo-template/compare/v1.10.0...v1.11.0) (2025-01-18)


### Features

* Create update-license.yml ([1e5d1cc](https://github.com/duyluann/terraform-repo-template/commit/1e5d1cc8848760be4b2107046d308864c83f7fcd))

# [1.10.0](https://github.com/duyluann/terraform-repo-template/compare/v1.9.1...v1.10.0) (2024-09-24)


### Features

* Create GitLeaks workflow ([#56](https://github.com/duyluann/terraform-repo-template/issues/56)) ([993c555](https://github.com/duyluann/terraform-repo-template/commit/993c55508ea28e70466ac766eabb65c1fe93bad1))

## [1.9.1](https://github.com/duyluann/terraform-repo-template/compare/v1.9.0...v1.9.1) (2024-09-24)


### Bug Fixes

* gitleaks in pre-commit ([#55](https://github.com/duyluann/terraform-repo-template/issues/55)) ([3e10677](https://github.com/duyluann/terraform-repo-template/commit/3e106779830d187c6c5ed60bf5069e0ed59a033f))

# [1.9.0](https://github.com/duyluann/terraform-repo-template/compare/v1.8.0...v1.9.0) (2024-09-19)


### Features

* update `devcontainer` ([#50](https://github.com/duyluann/terraform-repo-template/issues/50)) ([6999ecf](https://github.com/duyluann/terraform-repo-template/commit/6999ecfee2186144a68f3a33e6f5620ab119b88a))

# [1.8.0](https://github.com/duyluann/terraform-repo-template/compare/v1.7.0...v1.8.0) (2024-09-14)


### Features

* update devcontainer config ([e35f57a](https://github.com/duyluann/terraform-repo-template/commit/e35f57ad6a9218050a3746a14d61cbc34a154f59))

# [1.7.0](https://github.com/duyluann/terraform-repo-template/compare/v1.6.0...v1.7.0) (2024-09-14)


### Features

* udpate devcontainer config ([1c978ac](https://github.com/duyluann/terraform-repo-template/commit/1c978acd63d0f1b4ec8d5f39c8c1ae974a73cb6b))
* udpate devcontainer config ([ffad5ab](https://github.com/duyluann/terraform-repo-template/commit/ffad5abdb5264316046a32f6c966bf4290870aec))

# [1.6.0](https://github.com/duyluann/terraform-repo-template/compare/v1.5.0...v1.6.0) (2024-09-12)


### Features

* config template ignore ([#43](https://github.com/duyluann/terraform-repo-template/issues/43)) ([272568e](https://github.com/duyluann/terraform-repo-template/commit/272568e79298f2dffaffc938b9e5fef12bf4fbd5))

# [1.5.0](https://github.com/duyluann/terraform-repo-template/compare/v1.4.0...v1.5.0) (2024-09-12)


### Features

* configure terraform-docs ([#40](https://github.com/duyluann/terraform-repo-template/issues/40)) ([858ade9](https://github.com/duyluann/terraform-repo-template/commit/858ade92f5747ead9072320b5ce5ed6dc63c0789))

# [1.4.0](https://github.com/duyluann/terraform-repo-template/compare/v1.3.0...v1.4.0) (2024-09-12)


### Features

* configure checkov ([#39](https://github.com/duyluann/terraform-repo-template/issues/39)) ([5167b4d](https://github.com/duyluann/terraform-repo-template/commit/5167b4ddb3e2cb627b2ae0ec5766668d400f0705))

# [1.3.0](https://github.com/duyluann/terraform-repo-template/compare/v1.2.0...v1.3.0) (2024-09-12)


### Features

* configure infracost ([#38](https://github.com/duyluann/terraform-repo-template/issues/38)) ([9636d95](https://github.com/duyluann/terraform-repo-template/commit/9636d95ecf1977f9e55152f0c2f3228637fa9193))

# [1.2.0](https://github.com/duyluann/terraform-repo-template/compare/v1.1.0...v1.2.0) (2024-09-12)


### Features

* Workflow for pre-commit ([#34](https://github.com/duyluann/terraform-repo-template/issues/34)) ([902ee5c](https://github.com/duyluann/terraform-repo-template/commit/902ee5cefe8467bbbbf787b0c0b490dfff8f677a))

# [1.1.0](https://github.com/duyluann/terraform-repo-template/compare/v1.0.2...v1.1.0) (2024-09-11)


### Features

* Semantic release ([#31](https://github.com/duyluann/terraform-repo-template/issues/31)) ([8e2ebca](https://github.com/duyluann/terraform-repo-template/commit/8e2ebcab3256214dbc24f3b938f462e23a38a934))
