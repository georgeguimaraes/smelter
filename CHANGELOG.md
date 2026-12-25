# Changelog

## [0.1.7](https://github.com/georgeguimaraes/smelter/compare/v0.1.6...v0.1.7) (2026-12-25)


### Miscellaneous

* **deps:** bump amannn/action-semantic-pull-request ([#22](https://github.com/georgeguimaraes/smelter/issues/22)) ([82d46b3](https://github.com/georgeguimaraes/smelter/commit/82d46b35a94746b66f94f93bcaf21e1914f63ae3))
* **deps:** bump georgeguimaraes/workflows/.github/workflows/on-release-published.yml ([#24](https://github.com/georgeguimaraes/smelter/issues/24)) ([e4bf7b0](https://github.com/georgeguimaraes/smelter/commit/e4bf7b0ff7347ad40ec70d0e145aa9bfc2eeb206))
* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.3 ([#26](https://github.com/georgeguimaraes/smelter/issues/26)) ([7a94381](https://github.com/georgeguimaraes/smelter/commit/7a943811406e95f99051f59c6bb93c6ad6d888c3))
* **deps:** Update dependencies ([2189568](https://github.com/georgeguimaraes/smelter/commit/21895682dbb40515c9d0cf512cf9d4540ed0c352))

## [0.1.6](https://github.com/georgeguimaraes/smelter/compare/v0.1.5...v0.1.6) (2026-11-25)


### Bug Fixes

* Generate a clause per field for field descriptions ([047740f](https://github.com/georgeguimaraes/smelter/commit/047740f9f78c8e2d2a12659f58591e7765d4512a))


### Miscellaneous

* **ci:** Pin georgeguimaraes/workflows to v1.0.1 ([8d56db1](https://github.com/georgeguimaraes/smelter/commit/8d56db1da49de3f67296e625ef2d7cfa0d36cbea))
* **ci:** Pin GitHub Actions to commit SHAs ([668253b](https://github.com/georgeguimaraes/smelter/commit/668253b60cb996bfaf99926f4f4bc2628d517a19))
* **ci:** Publish to Hex with a workload identity instead of an API key ([6380d05](https://github.com/georgeguimaraes/smelter/commit/6380d05ad039f0658e5a7f6ba416f5aedc8e846f))
* **deps:** Bump all dependencies ([ef68550](https://github.com/georgeguimaraes/smelter/commit/ef685501ab3bfbde743c41d8240864b2110ea0d2))

## [0.1.5](https://github.com/georgeguimaraes/smelter/compare/v0.1.4...v0.1.5) (2026-09-18)


### Bug Fixes

* Generate the right field for $refs to array and scalar schemas ([0a96eb2](https://github.com/georgeguimaraes/smelter/commit/0a96eb276c7e6f8bd29f3d3c195d5ae61210b28a))

## [0.1.4](https://github.com/georgeguimaraes/smelter/compare/v0.1.3...v0.1.4) (2026-09-17)


### Bug Fixes

* Cut recursive $refs instead of expanding them forever ([0eeaead](https://github.com/georgeguimaraes/smelter/commit/0eeaead37651caf946a5de1e05807f2cc6a9d5ca))


### Miscellaneous

* Pin Dependabot commit prefix to chore(deps) ([eecead1](https://github.com/georgeguimaraes/smelter/commit/eecead157a6263f1ce4208d3827c8d114b22d73f))

## [0.1.3](https://github.com/georgeguimaraes/smelter/compare/v0.1.2...v0.1.3) (2026-09-16)


### Miscellaneous

* **deps:** Bump ecto, credo, ex_doc and test on Elixir 1.20 / OTP 29 ([#14](https://github.com/georgeguimaraes/smelter/issues/14)) ([8d43623](https://github.com/georgeguimaraes/smelter/commit/8d436237799d0554b8534988802927cd45eedb77))


### Documentation

* Point the install snippet at the current release ([e6b34a9](https://github.com/georgeguimaraes/smelter/commit/e6b34a9a9caf00fc1c1fca4ebe42076024d27324))

## [0.1.2](https://github.com/georgeguimaraes/smelter/compare/v0.1.1...v0.1.2) (2026-02-17)


### Bug Fixes

* **ci:** publish to hex directly from release-please workflow ([3c07432](https://github.com/georgeguimaraes/smelter/commit/3c07432cf02b4186849fa6471b0134393da540f9))


### Miscellaneous

* **deps-dev:** bump credo from 1.7.15 to 1.7.16 ([#4](https://github.com/georgeguimaraes/smelter/issues/4)) ([20a16e4](https://github.com/georgeguimaraes/smelter/commit/20a16e4a69c25e5a47cce1b56fdf5f89b01fa259))
* **deps-dev:** bump ex_doc from 0.40.0 to 0.40.1 ([#5](https://github.com/georgeguimaraes/smelter/issues/5)) ([164409e](https://github.com/georgeguimaraes/smelter/commit/164409ee496211d563e637c0b7c10ca7dd147ffe))
* remove unused on-release workflow ([eed15c4](https://github.com/georgeguimaraes/smelter/commit/eed15c4c3ef42996cce932e205b42df4552d4514))

## [0.1.1](https://github.com/georgeguimaraes/smelter/compare/v0.1.0...v0.1.1) (2026-01-26)


### Bug Fixes

* preserve context isolation when resolving sibling schemas ([862b713](https://github.com/georgeguimaraes/smelter/commit/862b713cb58585dff5f7fe9c44d52fc17cace969))
* remove trailing whitespace from moduledoc blank lines ([564bd36](https://github.com/georgeguimaraes/smelter/commit/564bd36b744ab8fe946c9cb2dde48e3f5d1612cd))


### Miscellaneous

* bump version to 0.1.1 ([263f967](https://github.com/georgeguimaraes/smelter/commit/263f9679df57a2da0529363bc90250e4bd2ec8ff))
* **deps-dev:** bump ex_doc from 0.39.3 to 0.40.0 ([#1](https://github.com/georgeguimaraes/smelter/issues/1)) ([69dd467](https://github.com/georgeguimaraes/smelter/commit/69dd467ef67216cbb3d53d730d4828469b9ff558))


### Tests

* add coverage for context isolation and root self-reference ([9c64b40](https://github.com/georgeguimaraes/smelter/commit/9c64b402f4f28f4f8d52dc8598f7f487782dba08))

## [0.1.0] - 2026-01-20

### Features

- Initial release
- JSON Schema parsing with `$ref` resolution
- Schema composition support (`allOf`, `oneOf`, `anyOf`)
- Enum and const handling
- Format specifiers (date-time, uri, email, uuid)
- Ecto.Schema code generation with changeset/2
