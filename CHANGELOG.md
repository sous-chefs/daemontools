# daemontools

This file is used to list changes made in each version of the daemontools cookbook.

## [2.0.2](https://github.com/sous-chefs/daemontools/compare/v2.0.1...v2.0.2) (2026-12-08)


### Bug Fixes

* **ci:** grant PR title validation access ([4d07316](https://github.com/sous-chefs/daemontools/commit/4d073169ac2f1d88309df6665a13bec1da7d1c1d))

## [2.0.1](https://github.com/sous-chefs/daemontools/compare/v2.0.0...v2.0.1) (2026-07-09)


### Bug Fixes

* migrate to Policyfile and map Kitchen suites ([#52](https://github.com/sous-chefs/daemontools/issues/52)) ([9ded2ff](https://github.com/sous-chefs/daemontools/commit/9ded2ff88c89ec59df1dc0644b491ade9eb6c8c3))

## [2.0.0](https://github.com/sous-chefs/daemontools/compare/v1.6.19...v2.0.0) (2026-04-22)


### ⚠ BREAKING CHANGES

* migrate to custom resources ([#45](https://github.com/sous-chefs/daemontools/issues/45))

### Features

* migrate to custom resources ([#45](https://github.com/sous-chefs/daemontools/issues/45)) ([53a8193](https://github.com/sous-chefs/daemontools/commit/53a81936d280029183df3f168482b9cf06f79895))

## [1.6.19](https://github.com/sous-chefs/daemontools/compare/1.6.18...v1.6.19) (2025-10-15)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#39](https://github.com/sous-chefs/daemontools/issues/39)) ([95544f9](https://github.com/sous-chefs/daemontools/commit/95544f943a3e913ac38b30bd64a2fc35119121f0))

## 1.6.5 - *2023-02-14*

* Remove delivery folder

## 1.6.4 - *2022-01-06*

* resolved cookstyle error: recipes/svscan.rb:26:6 refactor: `Chef/Modernize/UseChefLanguageSystemdHelper`
* resolved cookstyle error: resources/service.rb:160:1 refactor: `Chef/Modernize/ClassEvalActionClass`

## 1.6.3 - *2021-08-29*

* Standardise files with files in sous-chefs/repo-management

## v1.6.1 (2020-10-26)

* Adapt to the latest cookstyle (6.21.1)

## v1.6.0 (2020-10-16)

* Transferred ownership to sous-chefs
* Updated supported platforms
* Rewrote for new (v12.5+) custom resource

## v1.5.0 (2014-12-30)

* Recursively create directory in `daemontools_service` provider (#16)
* Add `svscan` recipe for managing the `svscan` service so supervised services by `daemontools_service` work (#12, #21)
* Update test kitchen support, add tests (#18)
* Improve recipe readability, adding `package_name` attribute, and refactor `package`, `source` recipes
* Add `pacman` as a dependency so ArchLinux "just works"

## v1.4.0 (2014-12-15)

* Adding variables parameter to templates in service LWRP

## v1.3.0 (2014-04-23)

* COOK-2655 : Replace "execute" method with "`run_command_with_systems_locale`"

## v1.2.0 (2014-02-25)

* [COOK-4181] - Parameterize source tarball location

## v1.1.0

* Fix issue where templates could not be updated after service is enabled
* Add Gentoo platform support via package installation

## v1.0.2

* [COOK-2688]: missing space between link and name

## v1.0.0

* [COOK-1388] - Conditional fix-ups
* [COOK-1428] - Resolve foodcritic warnings
