# Changelog

## [1.2.3](https://github.com/k2gl/pragmatic-franken/compare/v1.2.2...v1.2.3) (2026-12-30)

### Bug Fixes

* Update the attestation verifier to [Sigstore Verify 1.7.1](https://github.com/k2gl/sigstore-verify/releases/tag/1.7.1) and [TUF 1.3.0](https://github.com/k2gl/tuf/releases/tag/1.3.0) to enforce targets expiry and retain version history on repeated refreshes.
* Update Predis to [3.9.0](https://github.com/predis/predis/releases/tag/v3.9.0) to address [GHSA-76pm-m236-89rf](https://github.com/predis/predis/security/advisories/GHSA-76pm-m236-89rf) on persistent connections.

Thank you to Dickson Wu (SEAL & CertiK) for privately reporting both TUF issues and providing test cases. [Dependency changes in #85](https://github.com/k2gl/pragmatic-franken/pull/85).

## [1.2.2](https://github.com/k2gl/pragmatic-franken/compare/v1.2.1...v1.2.2) (2026-12-21)


### Bug Fixes

* **deps:** patch phpseclib and Twig vulnerabilities (phpseclib 4.0.5, Twig 3.32.1) ([36ef494](https://github.com/k2gl/pragmatic-franken/commit/36ef49407eb54ec0e97c27a8173184e9ab25f100))

## [1.2.1](https://github.com/k2gl/pragmatic-franken/compare/v1.2.0...v1.2.1) (2026-12-20)


### Bug Fixes

* **deps:** refresh locked dependencies and stale workflow ([9b755ba](https://github.com/k2gl/pragmatic-franken/commit/9b755ba1884de6ea6907d12d21c92abe69e1f6ac))

## [1.2.0](https://github.com/k2gl/pragmatic-franken/compare/v1.1.2...v1.2.0) (2026-12-18)


### Features

* **dev:** auto-restart FrankenPHP workers on source changes ([#56](https://github.com/k2gl/pragmatic-franken/issues/56)) ([4fc53f5](https://github.com/k2gl/pragmatic-franken/commit/4fc53f525d4006cd6f549ae78bc91ac033c5d2b1))


### Bug Fixes

* **deps:** refresh dependencies and verification tooling ([898b9cd](https://github.com/k2gl/pragmatic-franken/commit/898b9cd4b626a3ffc233b4aa6b4e29e777202f91))
* **docker:** patch c-ares CVE-2026-33630 in the base image ([#57](https://github.com/k2gl/pragmatic-franken/issues/57)) ([3dd9a6c](https://github.com/k2gl/pragmatic-franken/commit/3dd9a6c8ca02c16f65c26d7f6111aa66ba6552e6))

## [1.1.2](https://github.com/k2gl/pragmatic-franken/compare/v1.1.1...v1.1.2) (2026-06-13)


### Bug Fixes

* **ci:** bump docker actions to Node 24 majors ([1f03c1a](https://github.com/k2gl/pragmatic-franken/commit/1f03c1ade2b400e9b5944e446c22fd02c1de3267))

## [1.1.1](https://github.com/k2gl/pragmatic-franken/compare/v1.1.0...v1.1.1) (2026-06-13)


### Bug Fixes

* align ADRs, AGENTS.md and slice scaffolder with shipped code ([46b361f](https://github.com/k2gl/pragmatic-franken/commit/46b361fb21366079dd10ab32d7119d227f8ad3be))

## [1.1.0](https://github.com/k2gl/pragmatic-franken/compare/v1.0.2...v1.1.0) (2026-06-13)


### Features

* enforce domain invariants in the aggregate (ADR-0018) ([c24a98e](https://github.com/k2gl/pragmatic-franken/commit/c24a98e2cc0e25c66f407155b4f14b69feb77889))


### Bug Fixes

* **init:** drop TaskTitle Doctrine type on --prune-examples ([56097a7](https://github.com/k2gl/pragmatic-franken/commit/56097a749bd695cc12100af01b85d4c4a75b7e32))

## [1.0.2](https://github.com/k2gl/pragmatic-franken/compare/v1.0.1...v1.0.2) (2026-06-13)


### Bug Fixes

* **http:** validate live-update payload via a Request DTO ([d9fdac2](https://github.com/k2gl/pragmatic-franken/commit/d9fdac2cde375117175b8fa83250097272b5bd07))


### Documentation

* add v1.0.2 upgrade note ([12b0dc8](https://github.com/k2gl/pragmatic-franken/commit/12b0dc884baaf4828ccf649f9d29a41bef3c19d2))

## [1.0.1](https://github.com/k2gl/pragmatic-franken/compare/v1.0.0...v1.0.1) (2026-06-12)


### Documentation

* add v1.0.1 upgrade note ([e9ac71f](https://github.com/k2gl/pragmatic-franken/commit/e9ac71fe86d4b63fe6481c29532a9024d9439302))

## 1.0.0 (2026-06-12)


### Features

* add AI agent configuration with security measures ([a673cbc](https://github.com/k2gl/pragmatic-franken/commit/a673cbca4ad10ce8affe1779acce33cae22b61b4))
* add AI automation guide and Dependabot configuration ([94982f9](https://github.com/k2gl/pragmatic-franken/commit/94982f93532828bea535fbdea9c7b55e246f6739))
* add comprehensive documentation and Shared Kernel ([3514b52](https://github.com/k2gl/pragmatic-franken/commit/3514b52e6747d0eb4a7b598dab49ba1785b41299))
* add contribution guidelines and GitHub configuration ([81439c5](https://github.com/k2gl/pragmatic-franken/commit/81439c541d425702ce0feaf244ce00f2f2c56ef0))
* add Dependabot auto-merge workflow ([d2277bc](https://github.com/k2gl/pragmatic-franken/commit/d2277bcfdac1ef45ac785fa51b6627d478532a22))
* add Email Value Object to Shared/Domain/ValueObject ([cdd1fbb](https://github.com/k2gl/pragmatic-franken/commit/cdd1fbb64ae2380261e1fb1416ce4fcad9f14f43))
* add Health module and update documentation ([ac9be07](https://github.com/k2gl/pragmatic-franken/commit/ac9be07fa4670271c06b0401bda1409b04e9fdd8))
* add IDE rules and AI Copilot Mode ([b188553](https://github.com/k2gl/pragmatic-franken/commit/b188553b4681a3b1ef4bc3b7becd6930f61195de))
* add Legacy vs Pragmatic section, pretty CLI, and IDE rules ([da9169f](https://github.com/k2gl/pragmatic-franken/commit/da9169fa19d68e0ed41b978193b55298c2aa87fd))
* add personal and documentation preferences ([18b9839](https://github.com/k2gl/pragmatic-franken/commit/18b98395a420a4b64f7f68dc0d563f971a7980c5))
* add PR template and CI workflow for ADR compliance ([#12](https://github.com/k2gl/pragmatic-franken/issues/12)) ([0d17003](https://github.com/k2gl/pragmatic-franken/commit/0d17003557309c8f6367aa2c1de718b8dd3f3a36))
* add slice generation script and make target ([7ac8d35](https://github.com/k2gl/pragmatic-franken/commit/7ac8d354cc3bd8aa56bbbb3206c5e8f9aa54141c))
* add stale bot workflow ([d2cd5f6](https://github.com/k2gl/pragmatic-franken/commit/d2cd5f6fc015f198d885937bc5da55e9ca6de451))
* **ci:** agent smoke gate — scaffolded code must pass all gates untouched ([a350154](https://github.com/k2gl/pragmatic-franken/commit/a35015418fcb9434e9314d3003151dc96b4d031d))
* complete development toolchain ([a66985c](https://github.com/k2gl/pragmatic-franken/commit/a66985c3f61b46c4443f773e4043e692f9390cd6))
* complete README redesign with Vibe Coding approach ([d5a32c1](https://github.com/k2gl/pragmatic-franken/commit/d5a32c1a728bf1cfaa1636a892f9d7bb99f54463))
* **dx:** make init fork identity + capability recipes ([ab67cd7](https://github.com/k2gl/pragmatic-franken/commit/ab67cd75be8fc2aae565ab9dfa27095ea6d25a8c))
* enable Dependabot auto-merge ([cd95e31](https://github.com/k2gl/pragmatic-franken/commit/cd95e3137d8fed012793d34aeef59be260314bec))
* enhance README with badges, Key Features, and Performance section ([5e6b420](https://github.com/k2gl/pragmatic-franken/commit/5e6b420177d2b717d9f6c9e3beb199a7764b7a02))
* **messenger:** switch async transport to doctrine ([3f595a5](https://github.com/k2gl/pragmatic-franken/commit/3f595a58e5478b92c136a560a04ec86105e4680b))
* **ops:** production deployment suite ported from real projects ([a76759c](https://github.com/k2gl/pragmatic-franken/commit/a76759c32de37a3eb0c01ea2aa6d345496061cfa))
* port SharedKernel from a real production project ([d68caaf](https://github.com/k2gl/pragmatic-franken/commit/d68caafb1163347f8001ae2305ab7b1c21de33ac))
* **q1:** Mercure integration, Event Sourcing Lite, SDK generator ([adac6da](https://github.com/k2gl/pragmatic-franken/commit/adac6da371852876120366ef6daff024f12cbd8b))
* **quality:** raise PHPStan to level 10 ([654ce77](https://github.com/k2gl/pragmatic-franken/commit/654ce7724da8f3f9c56315dad7e89fc4a4046f8f))
* **scheduler:** recurring PurgeCompletedTasks via symfony/scheduler ([9637687](https://github.com/k2gl/pragmatic-franken/commit/96376876653bf50293678d0702165bbb9128c3a6))
* **supply-chain:** attest releases, verify before deploy (ADR-0014) ([2fd60c6](https://github.com/k2gl/pragmatic-franken/commit/2fd60c6c5e82efef6a6a32d11d6a18523ed4488b))
* Task reference slice — entity to tests, the full vertical ([23bb020](https://github.com/k2gl/pragmatic-franken/commit/23bb020f862dff80022ff742f62b02e2476b854a))


### Bug Fixes

* add composer install to php_dev stage ([39e3309](https://github.com/k2gl/pragmatic-franken/commit/39e330948048a73971e92757e332f87803cca054))
* add config/bundles.php for bundle registration ([6d0e21f](https://github.com/k2gl/pragmatic-franken/commit/6d0e21f88b77cefd9bdbd6694322bde841802c40))
* add continue-on-error to gitleaks step ([c78f161](https://github.com/k2gl/pragmatic-franken/commit/c78f16163d6459e9763f7d62e97a5d046a6d34d1))
* add dockerfile path to CI workflows ([c99fd7b](https://github.com/k2gl/pragmatic-franken/commit/c99fd7b7ecd2988f34aad7124be009c130f612fc))
* add doctrine/doctrine-bundle and update lock file ([544d69e](https://github.com/k2gl/pragmatic-franken/commit/544d69e60ab6b65b687209302d39aeafa7052432))
* add doctrine/doctrine-bundle to require ([30fdeb7](https://github.com/k2gl/pragmatic-franken/commit/30fdeb73a11d60279bce01e7e264f82cbfad8384))
* add missing bin/console file ([41b465d](https://github.com/k2gl/pragmatic-franken/commit/41b465d67e5f9b241196eac6b309f2885893f535))
* CI pipeline caching, composer install, and codebase issues ([96dbfb8](https://github.com/k2gl/pragmatic-franken/commit/96dbfb88453685c4d73436f056ab4701c741b9ae))
* CI steps should not fail on warnings ([770a91a](https://github.com/k2gl/pragmatic-franken/commit/770a91a711cd85a73af4bd104a386cd75f09e0ef))
* CI toolchain and code style ([70859f6](https://github.com/k2gl/pragmatic-franken/commit/70859f61ca3c449abda3b076014ba612e89d4584))
* **ci:** add composer.lock for mercure-bundle, fix PHPStan level 10 ([57cd414](https://github.com/k2gl/pragmatic-franken/commit/57cd414d808f1e7237282d0d56ab7afd85672c92))
* **ci:** add Mercure stub env vars to .env.test ([e95fc25](https://github.com/k2gl/pragmatic-franken/commit/e95fc25eb1ad1dde10a95e5dbd91e33864fd1431))
* **ci:** correct nelmio:apidoc:dump command name ([a6f382f](https://github.com/k2gl/pragmatic-franken/commit/a6f382fcb5fa7ee2d28af2e21189a8ce6425298b))
* **ci:** register MercureBundle, document env vars in .env.dist ([9d73d45](https://github.com/k2gl/pragmatic-franken/commit/9d73d451d031012c7727e9d8555ea4bc3a449b0f))
* **ci:** resolve three boot failures in CI pipeline ([8935d9c](https://github.com/k2gl/pragmatic-franken/commit/8935d9cd4fc81ad9f62499b150cd5276a3e405af))
* **ci:** set MERCURE_* env vars in CI workflow ([9009ff1](https://github.com/k2gl/pragmatic-franken/commit/9009ff1fa0dddc9a3acb44a81af89f8e64795682))
* correct dependabot commit-message syntax ([ecde94f](https://github.com/k2gl/pragmatic-franken/commit/ecde94fd856b2a129312d66a1c24b665ce36f737))
* correct dependabot commit-message syntax ([705eb66](https://github.com/k2gl/pragmatic-franken/commit/705eb661bb76bce12b770765b047facaf428c8a8))
* correct dependabot.yml syntax ([33f2135](https://github.com/k2gl/pragmatic-franken/commit/33f2135a0e33a57f43a8b6775b2d8f01f549e00c))
* correct phpunit path to vendor/bin/phpunit ([f10b748](https://github.com/k2gl/pragmatic-franken/commit/f10b748ea2bdae0d85f8c3ca1d87ee22d8c64e0a))
* disable all caching for dev image build ([495d604](https://github.com/k2gl/pragmatic-franken/commit/495d60487d2f5f6a2b8e1d6ce2bac4d962b9f71b))
* disable cache push for dev image to ensure fresh dependencies ([531891f](https://github.com/k2gl/pragmatic-franken/commit/531891fdaddb0c93a041b324df1756119acde4ed))
* disable Docker cache in OpenAPI workflow ([d5611bf](https://github.com/k2gl/pragmatic-franken/commit/d5611bfada792c232f96e0bff2053719b59162fe))
* **docker:** bootable prod image, real Caddyfile with Mercure hub ([6d9db9b](https://github.com/k2gl/pragmatic-franken/commit/6d9db9b95d0838d75cbecc3481240cf6cc828749))
* **docs:** make every doc claim match reality ([ae15fcd](https://github.com/k2gl/pragmatic-franken/commit/ae15fcdb5b75e3ae76d4607c87af0f74879d28f9))
* **doctrine:** remove auto_generate_proxy_classes, bump server_version to 17 ([5dbe13b](https://github.com/k2gl/pragmatic-franken/commit/5dbe13b03d5636a1381ae93004f1f793862c4120))
* ensure composer dependencies are installed in dev image ([481061c](https://github.com/k2gl/pragmatic-franken/commit/481061c7ec7b6d72e0a9a03a489551c9a049655f))
* **env:** single source of truth for app config ([675facb](https://github.com/k2gl/pragmatic-franken/commit/675facb9be8039d3f6852b26e2e75cf487e2edf5))
* exclude more paths from PHPStan analysis ([cf0e7bd](https://github.com/k2gl/pragmatic-franken/commit/cf0e7bd07973850d361dfe5702b9965a020f2a6b))
* exclude vendor from gitleaks scanning (false positives) ([8e16938](https://github.com/k2gl/pragmatic-franken/commit/8e16938093683dc78934fa1bbd9a4d4bb70ffcfb))
* handle missing OpenAPI spec in CI ([19ef3ec](https://github.com/k2gl/pragmatic-franken/commit/19ef3ec490b84e53c1e6297028e997c1799fc29a))
* improve CI workflow ([7ddf649](https://github.com/k2gl/pragmatic-franken/commit/7ddf64982301bfb45faa054a164d2d45867af9b6))
* include composer.lock in Docker context ([9ecbaf4](https://github.com/k2gl/pragmatic-franken/commit/9ecbaf498c1a2fe576d75ca61fe7c98a34067af0))
* **infra:** honour --env in bin/console and isolate the test database ([#32](https://github.com/k2gl/pragmatic-franken/issues/32)) ([653bb5c](https://github.com/k2gl/pragmatic-franken/commit/653bb5cbc148080cc5f3fb864b4a7ec9a3664851))
* **infra:** repair dev healthcheck, smoke, console env and tooling ([#31](https://github.com/k2gl/pragmatic-franken/issues/31)) ([f9604d8](https://github.com/k2gl/pragmatic-franken/commit/f9604d840fd1952f6222bd78c0f33015a258ab00))
* **init:** correct prune leftovers; tolerate empty scheduler in worker ([b04a48f](https://github.com/k2gl/pragmatic-franken/commit/b04a48f45ba82c19f945d6d175b682582ab156a1))
* make CI workflows more lenient for dependency updates ([3d28522](https://github.com/k2gl/pragmatic-franken/commit/3d28522e92cc3e1e9eff2692f06aeb430df3e080))
* PHPStan Level 9 compliance ([b879423](https://github.com/k2gl/pragmatic-franken/commit/b879423bf5ae7aeb5f1505eeb07957a988925cb2))
* **phpstan:** lower to level 7, drop non-existent path entries ([89ba797](https://github.com/k2gl/pragmatic-franken/commit/89ba7970f107ede4274282d44c761fd90c93390d))
* **phpstan:** mark non-existent excludePaths entries as optional ([95acf51](https://github.com/k2gl/pragmatic-franken/commit/95acf511515784edc5ffb6c3d3436988b5289d51))
* regenerate composer.lock with correct Symfony 7.2 dependencies ([ed66714](https://github.com/k2gl/pragmatic-franken/commit/ed667144f0f0f12fee81b3844916801c2ff1cc41))
* remove agents.local.md from git and update references ([5b9f40f](https://github.com/k2gl/pragmatic-franken/commit/5b9f40fcdc756a0f775e6a252f15be483a973722))
* remove invalid dependabot security group ([6269c29](https://github.com/k2gl/pragmatic-franken/commit/6269c29161bb34431fda4d6db1c6c01dd6d17ac0))
* resolve all PHPStan errors ([9831b06](https://github.com/k2gl/pragmatic-franken/commit/9831b065f018e291d2260a94f29559d5b867e15f))
* run composer inside Docker in openapi workflow ([360fab2](https://github.com/k2gl/pragmatic-franken/commit/360fab228ec61b0bf19f3dc253b334445b302410))
* **security:** remove ghost user provider and dead api firewall rules ([94b5157](https://github.com/k2gl/pragmatic-franken/commit/94b5157b2432afd0d84f79203f598cdb79c10e26))
* separate EXPOSE ports to avoid syntax errors ([080f2b3](https://github.com/k2gl/pragmatic-franken/commit/080f2b36b35ea9ee519c611765947b3232e5522a))
* standardize Features folder naming across all documentation ([27195b5](https://github.com/k2gl/pragmatic-franken/commit/27195b5216a6b9a71bbcedf431daef8188d84c0e))
* **style:** exclude var/ from Pint, auto-fix 6 source files ([af43dc5](https://github.com/k2gl/pragmatic-franken/commit/af43dc513a881e3beca7a4a059352c3d8398799c))
* **style:** stop tracking auto-generated config/reference.php ([f273e04](https://github.com/k2gl/pragmatic-franken/commit/f273e048b4cbea8b93aad6e76cbde8a1d0e420ab))
* **test:** drop coverage block from phpunit.xml ([5f81546](https://github.com/k2gl/pragmatic-franken/commit/5f815461b88202b7476f27ede22d1de88d3ddf18))
* **test:** make all 4 PHPUnit tests pass ([b91a8bd](https://github.com/k2gl/pragmatic-franken/commit/b91a8bdbc1ccf10ac8aaf4054fb532eb5a28c6de))
* **test:** route PaymentProcessed async, add in-memory transport for tests ([c0b13c6](https://github.com/k2gl/pragmatic-franken/commit/c0b13c6c4399a5dccfc88b60cc58efd97a96a931))
* **tests:** recreate test DB per run; refresh lock hash on init ([566b53f](https://github.com/k2gl/pragmatic-franken/commit/566b53f2778231d325f285f2dc7ace60badead84))
* **tests:** register DAMA extension in phpunit.xml, add composer.lock ([8406c39](https://github.com/k2gl/pragmatic-franken/commit/8406c390a9a5d93fb24c9965bf8cdc28494fc24a))
* **tests:** reset test DB via migrations so make test is re-runnable ([1f615f5](https://github.com/k2gl/pragmatic-franken/commit/1f615f53585ba231893c58330cca34d5ad86ad44))
* update phpstan config and CI workflow to not fail on warnings ([369213f](https://github.com/k2gl/pragmatic-franken/commit/369213fa0df35bec92f67ca0ceb3216bfcf409f7))
* use 'file' instead of 'dockerfile' param in CI ([6d93ef8](https://github.com/k2gl/pragmatic-franken/commit/6d93ef8703f68572cb7a6fe6dd3d2899db27bfaf))
* use gitleaks.toml to disable false positive rules ([5a4e524](https://github.com/k2gl/pragmatic-franken/commit/5a4e5247930db438e1693e381ff129cb20ae47d1))

## Changelog

Generated from Conventional Commits by release-please.
