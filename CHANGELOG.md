# [4.0.0](https://github.com/audunru/reporting-api/compare/v3.1.0...v4.0.0) (2026-12-22)

* feat!: require PHP 8.4 ([#72](https://github.com/audunru/reporting-api/issues/72)) ([14d7c96](https://github.com/audunru/reporting-api/commit/14d7c96873cebebe736860ec76808d3edfd3bc1f))

### BREAKING CHANGES

* PHP 8.4 is now the minimum required version.

# [3.1.0](https://github.com/audunru/reporting-api/compare/v3.0.6...v3.1.0) (2026-10-30)


### Features

* let subclasses change the raw report in the log context ([#58](https://github.com/audunru/reporting-api/issues/58)) ([3f3006c](https://github.com/audunru/reporting-api/commit/3f3006c0893c215690140aabdd0a1b3b10037f87))

## [3.0.6](https://github.com/audunru/reporting-api/compare/v3.0.5...v3.0.6) (2026-10-24)


### Bug Fixes

* remove query strings and fragments from report URLs in log messages ([#55](https://github.com/audunru/reporting-api/issues/55)) ([642e0c8](https://github.com/audunru/reporting-api/commit/642e0c82951661c331bdd67eedd083822733f3c7))

## [3.0.5](https://github.com/audunru/reporting-api/compare/v3.0.4...v3.0.5) (2026-10-11)


### Bug Fixes

* strip line breaks from report values in log messages ([e6894b8](https://github.com/audunru/reporting-api/commit/e6894b8970fea2e0658f784bf0afb0aea05d3c1a)), closes [#45](https://github.com/audunru/reporting-api/issues/45)

## [3.0.4](https://github.com/audunru/reporting-api/compare/v3.0.3...v3.0.4) (2026-10-11)


### Bug Fixes

* map legacy CSP report keys to Reporting API names ([4728b46](https://github.com/audunru/reporting-api/commit/4728b46c2ad4f67da440159640d1e8df5f22f8eb)), closes [#47](https://github.com/audunru/reporting-api/issues/47)

## [3.0.3](https://github.com/audunru/reporting-api/compare/v3.0.2...v3.0.3) (2026-10-11)


### Bug Fixes

* ignore report fields with the wrong JSON type ([#51](https://github.com/audunru/reporting-api/issues/51)) ([09ac800](https://github.com/audunru/reporting-api/commit/09ac8003c7045333e976ea80a4a244282ba25ef6)), closes [#44](https://github.com/audunru/reporting-api/issues/44)

## [3.0.2](https://github.com/audunru/reporting-api/compare/v3.0.1...v3.0.2) (2026-10-11)


### Bug Fixes

* reject requests with more reports than max_reports ([#50](https://github.com/audunru/reporting-api/issues/50)) ([c049bb2](https://github.com/audunru/reporting-api/commit/c049bb2079cca94e098b21d9755527d246148fb3))

## [3.0.1](https://github.com/audunru/reporting-api/compare/v3.0.0...v3.0.1) (2026-10-11)


### Bug Fixes

* reject request bodies larger than max_body_size ([#48](https://github.com/audunru/reporting-api/issues/48)) ([0675d11](https://github.com/audunru/reporting-api/commit/0675d113efca23ff23a1c514c1b44dd7445340b2))

# [3.0.0](https://github.com/audunru/reporting-api/compare/v2.2.0...v3.0.0) (2026-09-19)


* feat(csp)!: exclude non-conformant CSP reports by default ([#36](https://github.com/audunru/reporting-api/issues/36)) ([eca1afd](https://github.com/audunru/reporting-api/commit/eca1afd314b15ca96bb9bb54d55258ab096fc3e3)), closes [#33](https://github.com/audunru/reporting-api/issues/33)
* feat(csp)!: remove page from CSP violation log context ([#35](https://github.com/audunru/reporting-api/issues/35)) ([4153ba2](https://github.com/audunru/reporting-api/commit/4153ba2ad93b7c41126a64913f234d88ec49f13e))


### BREAKING CHANGES

* LogCspViolation::shouldExclude() now excludes reports
without both effectiveDirective and blockedURL. Subclasses that
override shouldExclude() should call parent::shouldExclude() first to
keep the filter.
* LogCspViolation no longer sets context['page']. The
page URL is in the log message and in context['report']['url'].

# [2.2.0](https://github.com/audunru/reporting-api/compare/v2.1.0...v2.2.0) (2026-09-19)


### Features

* **csp:** log the full report and page URL for CSP violations ([#34](https://github.com/audunru/reporting-api/issues/34)) ([8272a98](https://github.com/audunru/reporting-api/commit/8272a986969968fc482df5b460600a5cd98221b9)), closes [#32](https://github.com/audunru/reporting-api/issues/32)

# [2.1.0](https://github.com/audunru/reporting-api/compare/v2.0.0...v2.1.0) (2026-05-25)


### Features

* add Trivy security scan workflow ([#17](https://github.com/audunru/reporting-api/issues/17)) ([5e6700e](https://github.com/audunru/reporting-api/commit/5e6700ee5903b288a2a4e99eece61237dc298211))

# [2.0.0](https://github.com/audunru/reporting-api/compare/v1.2.2...v2.0.0) (2026-05-03)


### Features

* exclude CSP violations from LogReport by default and log at warning level ([#12](https://github.com/audunru/reporting-api/issues/12)) ([680e885](https://github.com/audunru/reporting-api/commit/680e8858bd2889bcacdb0e2e34af74193642c0cb)), closes [#11](https://github.com/audunru/reporting-api/issues/11)


### BREAKING CHANGES

* LogReport no longer logs CSP violations by default, and log
level changed from info to warning. Override shouldExclude() returning false
to restore the previous CSP logging behavior.

## [1.2.2](https://github.com/audunru/reporting-api/compare/v1.2.1...v1.2.2) (2026-05-03)


### Bug Fixes

* use PHP string interpolation in log messages ([#8](https://github.com/audunru/reporting-api/issues/8)) ([3ba58d9](https://github.com/audunru/reporting-api/commit/3ba58d9874d4a49b47f91e3f62c5bd3dc8218d32)), closes [#2](https://github.com/audunru/reporting-api/issues/2) [#3](https://github.com/audunru/reporting-api/issues/3)

## [1.2.1](https://github.com/audunru/reporting-api/compare/v1.2.0...v1.2.1) (2026-05-03)


### Bug Fixes

* exclude all CSRF middleware variants from reports route ([#7](https://github.com/audunru/reporting-api/issues/7)) ([2d57754](https://github.com/audunru/reporting-api/commit/2d577542c2f4e59427bfb94d7f451e859dcc3dbf)), closes [#2](https://github.com/audunru/reporting-api/issues/2)

# [1.2.0](https://github.com/audunru/reporting-api/compare/v1.1.0...v1.2.0) (2026-05-03)


### Features

* add middleware to set Reporting-Endpoints response header ([#6](https://github.com/audunru/reporting-api/issues/6)) ([c6ebea9](https://github.com/audunru/reporting-api/commit/c6ebea962fabb9d3547f7b3ca7fedb9fcbcb4742))

# [1.1.0](https://github.com/audunru/reporting-api/compare/v1.0.0...v1.1.0) (2026-05-03)


### Features

* add report listeners and error handling ([22fe192](https://github.com/audunru/reporting-api/commit/22fe19229fdbc8717c6e7090b3f117952fda7a81))

# 1.0.0 (2026-05-01)


### Features

* initial package scaffold ([ff39237](https://github.com/audunru/reporting-api/commit/ff39237e2d5e89c55184c29e35d64110f15fed37))
