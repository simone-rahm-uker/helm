# Changelog

## [1.0.0](https://github.com/simone-rahm-uker/helm/compare/flame-hub-1.7.0...flame-hub-1.0.0) (2026-12-18)


### ⚠ BREAKING CHANGES

* **hub:** `authup.server.route.enabled` now defaults to `global.flameHub.gatewayApi.enabled` instead of `false`. Set it to a plain `true` or `false` to route authup independently of the global switch.
* **hub:** authup values moved. `authup.publicURL` is now derived and was removed; `authup.ingress` -> `authup.server.ingress` (with `className` -> `ingressClassName`); `authup.provisioning` -> `authup.server.provisioning`; `authup.theme` -> `authup.server.theme` (`paths` -> `existingConfigMapItems`); `authup.gatewayApi` and `authup.publicHttps` -> `global.flameHub.authup.*`; `authup.auth.adminPassword` and `authup.auth.clientSecret` -> `auth.authupAdminPassword` and `auth.authupClientSecret`; `authup.database` -> `authup.externalDatabase`; `authup.image` is no longer pinned here (the chart appVersion tracks the authup release).
* **flame-hub:** migrate harbor from bitnami to goharbor chart

### Features

* add database configuration for messenger ([cb0037a](https://github.com/simone-rahm-uker/helm/commit/cb0037a6c13f2b9a79d58143e48ea758a5b7c0f7))
* **authup:** Add image configuration for authup service in values.yaml and deployment template ([89aaa6c](https://github.com/simone-rahm-uker/helm/commit/89aaa6cb10c0bcb2957b2772d55c6a1307c44092))
* **authup:** pass TRUSTED_ORIGINS to server-core, defaulting to t… ([#143](https://github.com/simone-rahm-uker/helm/issues/143)) ([c95e160](https://github.com/simone-rahm-uker/helm/commit/c95e160b291bf7768f10c3fae04c2cc799b12025))
* **authup:** provision permissions, roles and registry client via authup provisioning ([#152](https://github.com/simone-rahm-uker/helm/issues/152)) ([d7fd514](https://github.com/simone-rahm-uker/helm/commit/d7fd514e0e875558da53f2fb690e3bd69c58893f))
* bump hub to v0.15.0 ([#188](https://github.com/simone-rahm-uker/helm/issues/188)) ([3004060](https://github.com/simone-rahm-uker/helm/commit/30040609aa1e28658e2e4e9dccb9a442f719ef37))
* bump hub to v0.15.0 ([#188](https://github.com/simone-rahm-uker/helm/issues/188)) ([a97264f](https://github.com/simone-rahm-uker/helm/commit/a97264fdc7f64ee3e3e4794c2e1db2ffeb2e35f2))
* external gateway option ([#129](https://github.com/simone-rahm-uker/helm/issues/129)) ([c6ae564](https://github.com/simone-rahm-uker/helm/commit/c6ae5647fc3942238e22ab47771d628a18eb972b))
* **flame-hub:** bump hub to 0.24.0 ([a189ee6](https://github.com/simone-rahm-uker/helm/commit/a189ee6515fb367b2d3508ecf14940beadfe273d))
* **flame-hub:** bump hub to 0.24.0 ([99aa12f](https://github.com/simone-rahm-uker/helm/commit/99aa12f5369f247f8cb87ba0dce332b0914b61e8))
* **flame-hub:** bump hub to 0.24.1 ([96d68a7](https://github.com/simone-rahm-uker/helm/commit/96d68a7565a4b2aa0621455a283648fb5227e4b7))
* **flame-hub:** bump hub to 0.24.1 ([040cf56](https://github.com/simone-rahm-uker/helm/commit/040cf564cf5df84b3abb9e88f740baf6898230bb))
* **flame-hub:** bump hub to 0.24.2 ([765d4b0](https://github.com/simone-rahm-uker/helm/commit/765d4b05c604f3efccb0fb6b5df3eebb9c752c79))
* **flame-hub:** bump hub to 0.24.3 and authup chart to 0.5.10 (beta.80) ([399f5a5](https://github.com/simone-rahm-uker/helm/commit/399f5a5e62c57a5b9e8892b73aa504dcbc20eb0f))
* **flame-hub:** enable the authup admin console ([3df5d48](https://github.com/simone-rahm-uker/helm/commit/3df5d4823bf541a4a755a1e56c9d0a4c5ac62b95))
* **flame-hub:** migrate harbor from bitnami to goharbor chart ([2cfc29f](https://github.com/simone-rahm-uker/helm/commit/2cfc29f5f050de1425d12457478d041fea1a0406))
* **flame-hub:** prepare postgres service and secret config for the upcoming migration to goharbor ([660b4bf](https://github.com/simone-rahm-uker/helm/commit/660b4bf9391b4f62731a270999b838d9e4450bd1))
* **flame-hub:** probe server-core-worker on /livez and /readyz ([e06e78f](https://github.com/simone-rahm-uker/helm/commit/e06e78fe041cccc82ffafebb8f1076ddf7153d3d))
* **flame-hub:** replace bitnami postgresql subchart with self-hosted postgres ([7ecdbb7](https://github.com/simone-rahm-uker/helm/commit/7ecdbb7ace6ed78c08bf8802f5605f6b758175aa))
* **flame-hub:** track authup chart 0.5.0 (beta.68) and hub 0.17.0 ([c7e73ea](https://github.com/simone-rahm-uker/helm/commit/c7e73eae09be1c465e7473d68d047d1acee74a8c))
* **flame-hub:** track authup chart 0.5.0 (beta.68) and hub 0.17.0 ([76641c4](https://github.com/simone-rahm-uker/helm/commit/76641c4af3b29e37552ee3be3a13caa852d0f2f7))
* **flame-hub:** track authup chart 0.5.9 (beta.79) ([24b8983](https://github.com/simone-rahm-uker/helm/commit/24b8983b95f6b348351e52d57b6f6e45d367b861))
* **flame-hub:** track authup chart 0.5.9 (beta.79) ([629cc70](https://github.com/simone-rahm-uker/helm/commit/629cc703673833f377b9578a53361c5cc5627c75))
* **flame-hub:** track hub 0.19.1 and authup chart 0.5.3 (beta.71) ([#207](https://github.com/simone-rahm-uker/helm/issues/207)) ([71d5269](https://github.com/simone-rahm-uker/helm/commit/71d526977fb01903c323262ebfad4cc7a054ad31))
* **flame-hub:** track hub 0.19.2 and authup chart 0.5.4 (beta.72) ([313f870](https://github.com/simone-rahm-uker/helm/commit/313f870bf4946ce8e7e13ce8a15139c5d17da9de))
* **flame-hub:** track hub 0.20.0 and authup chart 0.5.6 (beta.76) ([efb7d70](https://github.com/simone-rahm-uker/helm/commit/efb7d70a27a41f8ed8cebe9dba04b5ff09adec95)), closes [#225](https://github.com/simone-rahm-uker/helm/issues/225)
* **flame-node:** route analysis auth through the global Authup instance ([fa7eaa8](https://github.com/simone-rahm-uker/helm/commit/fa7eaa87251553f08197a3de8820ff16ff2fd1b1))
* **flame-node:** route analysis auth through the global Authup instance ([fa7eaa8](https://github.com/simone-rahm-uker/helm/commit/fa7eaa87251553f08197a3de8820ff16ff2fd1b1))
* **gateway:** add certificateRefNamespace support for TLS configuration ([38f67cb](https://github.com/simone-rahm-uker/helm/commit/38f67cb66fd750f1e3fe4b71f39b0af40b9f1b28))
* harden chart dependency image versions ([9832584](https://github.com/simone-rahm-uker/helm/commit/98325849ca719c5724647601fb9b58e807369ffc))
* hub 0.24.2, node storage service 1.5.0 and authup admin console ([543fc56](https://github.com/simone-rahm-uker/helm/commit/543fc5665cd5cd8fe8ebd4322f933bf4373c74f9))
* hub: example values file, improved values comments, better readme ([#114](https://github.com/simone-rahm-uker/helm/issues/114)) ([7b9a729](https://github.com/simone-rahm-uker/helm/commit/7b9a7297810c8d07f47726a5b4a31dfbc3d70617))
* **hub:** add PUBLIC_URL environment variable to server core deployment ([d6c3183](https://github.com/simone-rahm-uker/helm/commit/d6c3183f8353d216278e7a1570af2b836af24232))
* **hub:** bump hub to v0.21.3 ([006208c](https://github.com/simone-rahm-uker/helm/commit/006208c4771b14822778546610cbcd595bfa778f))
* **hub:** gateway: move authup snippetsfilter to proxysettingspolicy… ([#249](https://github.com/simone-rahm-uker/helm/issues/249)) ([5f0ed45](https://github.com/simone-rahm-uker/helm/commit/5f0ed45c37c3b15aaa6a7e9c0b35d086dc155ea7))
* **hub:** Ingress controller independent ingress resources & merge root and hub sub path ingress ([#105](https://github.com/simone-rahm-uker/helm/issues/105)) ([588eeac](https://github.com/simone-rahm-uker/helm/commit/588eeac02099286305d2b2833d487191c9aa4df4))
* **hub:** make replica count configurable for client UI ([#134](https://github.com/simone-rahm-uker/helm/issues/134)) ([0e049a3](https://github.com/simone-rahm-uker/helm/commit/0e049a38bc68b5731ae0fd9c033ca9c531251319))
* **hub:** replace Bitnami grafana subchart with upstream grafana/grafana chart ([#179](https://github.com/simone-rahm-uker/helm/issues/179)) ([07cf2c6](https://github.com/simone-rahm-uker/helm/commit/07cf2c6b1f3e2e157bba1a38239065f791e70859))
* **hub:** replace redis subchart with self-managed Redis ([#169](https://github.com/simone-rahm-uker/helm/issues/169)) ([32b57cb](https://github.com/simone-rahm-uker/helm/commit/32b57cb78089397c69e8bd5ec1e643989eba5e7e))
* **hub:** replace the vendored authup chart with upstream authup/helm ([#176](https://github.com/simone-rahm-uker/helm/issues/176)) ([00ab8bb](https://github.com/simone-rahm-uker/helm/commit/00ab8bbdf5f7d53591d86acb058baa65ceaad2e9))
* **hub:** separate harbor secret from main chart secret, generate random harbor "secretKey" in addition to password ([751a1c7](https://github.com/simone-rahm-uker/helm/commit/751a1c7a9a8f084735eefe407600e4395fe64a38))
* **hub:** Support Gateway API and provide gateway template with necessary nginx parameters ([#118](https://github.com/simone-rahm-uker/helm/issues/118)) ([9954b2a](https://github.com/simone-rahm-uker/helm/commit/9954b2a9cb794135cd21cd84ee63f3d51ce72cef))
* **hub:** switch to self managed rabbitmq statefulset ([#171](https://github.com/simone-rahm-uker/helm/issues/171)) ([f4fcab4](https://github.com/simone-rahm-uker/helm/commit/f4fcab46ca36441cdf5319d9303e7d7a69b4402e))
* **hub:** theme the authup consoles with the hub design ([fd85d42](https://github.com/simone-rahm-uker/helm/commit/fd85d42f5dffc5bd6534a967e273683124d37de4))
* **hub:** theme the authup consoles with the hub design ([701af3d](https://github.com/simone-rahm-uker/helm/commit/701af3d57ee1e6f9ac8dcbaa6c5cf9d9ae737b81))
* **hub:** track authup 0.3.0 and drive its route from the global switch ([1dbfdc8](https://github.com/simone-rahm-uker/helm/commit/1dbfdc8d7797a21943e2a8bca87a3f4e969a1315)), closes [#175](https://github.com/simone-rahm-uker/helm/issues/175) [#181](https://github.com/simone-rahm-uker/helm/issues/181)
* **hub:** track authup chart 0.4.0 (beta.64) ([33654fa](https://github.com/simone-rahm-uker/helm/commit/33654fa93e4837672c9414ff592863247cff7a1b))
* **hub:** track authup chart 0.4.0 (beta.64) ([d01cdc5](https://github.com/simone-rahm-uker/helm/commit/d01cdc5693b8ab1fc63bdb179c1b0de60cca2f19))
* **hub:** tune startup and readiness probes of flame hub services ([#144](https://github.com/simone-rahm-uker/helm/issues/144)) ([42e565a](https://github.com/simone-rahm-uker/helm/commit/42e565a357591ed1ccc4f83fde2ce028b3aeead1))
* **hub:** use kubernetes secrets to store credentials ([#107](https://github.com/simone-rahm-uker/helm/issues/107)) ([d88ef7a](https://github.com/simone-rahm-uker/helm/commit/d88ef7abe8b60c6d210b18ea40b989b55f9a7bb8))
* **hub:** use single postgresql instance ([#112](https://github.com/simone-rahm-uker/helm/issues/112)) ([a352c79](https://github.com/simone-rahm-uker/helm/commit/a352c7973222e0932a858e752d6bcaf81843ef27))
* integrate Harbor ([#86](https://github.com/simone-rahm-uker/helm/issues/86)) ([dd1ac29](https://github.com/simone-rahm-uker/helm/commit/dd1ac2939e91dd0e80209a9fd854b97c1c6978d8))
* mege develop in master ([8bf6d63](https://github.com/simone-rahm-uker/helm/commit/8bf6d634933407d76bb3d8f68c8223f248510735))
* mege develop in master ([8bf6d63](https://github.com/simone-rahm-uker/helm/commit/8bf6d634933407d76bb3d8f68c8223f248510735))
* replace loki with victorialogs ([#89](https://github.com/simone-rahm-uker/helm/issues/89)) ([ff37fb6](https://github.com/simone-rahm-uker/helm/commit/ff37fb64181e8ced3f93385b07473fa1fe024fbf))
* replace mysql vs postgresql ([#109](https://github.com/simone-rahm-uker/helm/issues/109)) ([26a74b4](https://github.com/simone-rahm-uker/helm/commit/26a74b4bf1a17f207a567cb5264e7431fdac11a5))
* replace robot with client authentication/authroization ([#111](https://github.com/simone-rahm-uker/helm/issues/111)) ([29b2f5a](https://github.com/simone-rahm-uker/helm/commit/29b2f5a6924167df910d6205c212444d605bd88f))
* restrict access to victoria logs within the cluster ([#208](https://github.com/simone-rahm-uker/helm/issues/208)) ([abe0208](https://github.com/simone-rahm-uker/helm/commit/abe020817bce0b8a18b4db6ea22c89ca8eeb0098))
* storage replication with mayastor ([#100](https://github.com/simone-rahm-uker/helm/issues/100)) ([b2fa83d](https://github.com/simone-rahm-uker/helm/commit/b2fa83d0bc25fb213945efc5d5f6fcfd7291ccd9))
* use postres user from secret for consistency ([454174b](https://github.com/simone-rahm-uker/helm/commit/454174bc37b3acfd0123032f888a83e0148b123e))
* version bump to v1.2.0 ([4d753a4](https://github.com/simone-rahm-uker/helm/commit/4d753a465d30c1c408745629e29416df1cf6b3c3))


### Bug Fixes

* adjust server-{messenger,storage} entrypoint command ([12b9277](https://github.com/simone-rahm-uker/helm/commit/12b927776fca53a807aa400733b1f00c188cfc58))
* adjust startup timeouts to prevent crashes with slow storage bac… ([0ea80ef](https://github.com/simone-rahm-uker/helm/commit/0ea80efe9489dfea7db59a5a85b4490b71728528))
* adjust startup timeouts to prevent crashes with slow storage backends ([4458554](https://github.com/simone-rahm-uker/helm/commit/44585540f10a073017b59fa3a788040365d90429))
* check if harbor.host is not empty ([26a4967](https://github.com/simone-rahm-uker/helm/commit/26a49678c0c8aac9914142ac4d2747f083170f75))
* **flame-hub:** bump hub to 0.21.0 and stop passing COOKIE_PREFIX to the backends ([#236](https://github.com/simone-rahm-uker/helm/issues/236)) ([8903282](https://github.com/simone-rahm-uker/helm/commit/890328207d7a5d71b2d418f687674095f1fe1408))
* **flame-hub:** bump the hub image to 0.21.1 ([#237](https://github.com/simone-rahm-uker/helm/issues/237)) ([cd18462](https://github.com/simone-rahm-uker/helm/commit/cd18462ea31fc30fb37a60820f9a42eb730933f0))
* **flame-hub:** disable RBAC and service account token for static Hub targets ([#243](https://github.com/simone-rahm-uker/helm/issues/243)) ([152746d](https://github.com/simone-rahm-uker/helm/commit/152746db3a301248a4924c276c638c7df45e4448))
* **flame-hub:** give authup a refresh-token grace period ([3d1b896](https://github.com/simone-rahm-uker/helm/commit/3d1b896d64a732c1bb32918bbf2b76afc3a0df05))
* **flame-hub:** keep Grafana and Seaweed PVCs on helm uninstall ([#234](https://github.com/simone-rahm-uker/helm/issues/234)) ([21265a6](https://github.com/simone-rahm-uker/helm/commit/21265a66cc3dd7d484bede82d89d3adc95a1f63a))
* **flame-hub:** keep rabbitmq and grafana working across reschedules ([#211](https://github.com/simone-rahm-uker/helm/issues/211)) ([3ed6c15](https://github.com/simone-rahm-uker/helm/commit/3ed6c150d35ac592b7e2c55a0a87b86c32798d3b))
* **flame-hub:** leave operator Harbor secrets alone and follow registry username ([a7dd651](https://github.com/simone-rahm-uker/helm/commit/a7dd6517b390ea12a83009d0966008311797f2de))
* **flame-hub:** namespace session cookies so a widened cookieDomain doesn't collide with authup ([e56c23c](https://github.com/simone-rahm-uker/helm/commit/e56c23c593a1993c052d3e6937f1f57b4b734b88))
* **flame-hub:** namespace session cookies so a widened cookieDomain doesn't collide with authup ([aa46df5](https://github.com/simone-rahm-uker/helm/commit/aa46df50827f385075e993cf8bc6e4350e40fb93))
* **flame-hub:** set pinned hub images to pullPolicy: IfNotPresent; pin images that were set to "latest" until now ([#233](https://github.com/simone-rahm-uker/helm/issues/233)) ([6ca74a7](https://github.com/simone-rahm-uker/helm/commit/6ca74a7e5fb1e025daf3b6d88beb3e55234e9106))
* **flame-hub:** stop Harbor from restarting on every render ([bd6da1c](https://github.com/simone-rahm-uker/helm/commit/bd6da1cbcb7d5b3673d74a4f7de53f356da525cb))
* further increase buffer size ([5097fa6](https://github.com/simone-rahm-uker/helm/commit/5097fa6b7ec6aafd76b2ddb6862ae347b76ab9e4))
* grafana-loki memcached image repository & tag ([f570494](https://github.com/simone-rahm-uker/helm/commit/f5704943464005d72a4a0e02c6047746a1ea3ae4))
* Hub chart dependency authup bumped to 0.0.11 ([2409053](https://github.com/simone-rahm-uker/helm/commit/2409053d81e36ac75583790f74bd9093b1d3db7a))
* hub template syntax error ([f05d0ae](https://github.com/simone-rahm-uker/helm/commit/f05d0aea98ca716731acd40c609a99730cc2ebe6))
* **hub:** appropriate pod update strategy for harbor RWO PVCs ([37da737](https://github.com/simone-rahm-uker/helm/commit/37da737907690e2e5f2d34bcead720013c15c8db))
* **hub:** bump to v0.21.3 ([311e451](https://github.com/simone-rahm-uker/helm/commit/311e451e7bce6b9d36c145defbd3cf8c3aed5869))
* **hub:** derive authup server name from the subchart's fullname helper ([8b78d62](https://github.com/simone-rahm-uker/helm/commit/8b78d627456f20fa305ff48c5d5161a54f4d3aba))
* **hub:** fail the render when the authup trusted origin cannot be derived ([861a027](https://github.com/simone-rahm-uker/helm/commit/861a027bcf996c60aeaa5f8c06a5e1a9a1183870)), closes [#177](https://github.com/simone-rahm-uker/helm/issues/177)
* **hub:** implement the rabbit's suggestions: helper improvement, README clarity ([#168](https://github.com/simone-rahm-uker/helm/issues/168)) ([ac082b3](https://github.com/simone-rahm-uker/helm/commit/ac082b3d22bf74ec6f60114ff4d98eec571210cd))
* **hub:** increase seaweedFS maxVolumes number and volumeSizeLimitMB to 2G ([#155](https://github.com/simone-rahm-uker/helm/issues/155)) ([e79895e](https://github.com/simone-rahm-uker/helm/commit/e79895eed4406f4e3648a55c3b063af91fa4ab86))
* **hub:** load grafana VL plugin through extra env instead of chart value plugins. ([#132](https://github.com/simone-rahm-uker/helm/issues/132)) ([7ad228a](https://github.com/simone-rahm-uker/helm/commit/7ad228a0f0fb3985160382bfed55bf27d0f314e6))
* **hub:** move hub v0.21.2 ([1cc1f7d](https://github.com/simone-rahm-uker/helm/commit/1cc1f7dba0bc084bfc37a73f0f309018fa2d4b7f))
* **hub:** name real values keys in the gateway hostname error ([bbffb7b](https://github.com/simone-rahm-uker/helm/commit/bbffb7b96a7c2c03b3e3f7726cef3645ab4c3691))
* **hub:** Persist Docker Images and Master Images Repo for Hub Core W… ([#122](https://github.com/simone-rahm-uker/helm/issues/122)) ([d1d2bed](https://github.com/simone-rahm-uker/helm/commit/d1d2beda60e103a82e682bb739567d8c081ecd69))
* **hub:** pin init-containers busybox version to not require image pull on each init-container ([c5c23f6](https://github.com/simone-rahm-uker/helm/commit/c5c23f668c67ebfdb59225fd974e73b36ac39b51))
* **hub:** pvc mount path for master-images repo, pvc resource policy keep ([26863a5](https://github.com/simone-rahm-uker/helm/commit/26863a598db0f85075c89644525d515c3f16accd))
* **hub:** reduce write events on new seaweed buckets ([dbe113b](https://github.com/simone-rahm-uker/helm/commit/dbe113bad9d6f85658a681ff6a4f350dc01b3b89))
* **hub:** remove orphan line of code in harbor secret ([884c3da](https://github.com/simone-rahm-uker/helm/commit/884c3dadf931ebd642ac4d44dfed637cbfff1183))
* increase authup ingress buffer size ([b4ca107](https://github.com/simone-rahm-uker/helm/commit/b4ca10771e69e41091188f583fc54329dac674e3))
* increase ingress buffer size; fixes 502 Error when requesting token from auth service ([#92](https://github.com/simone-rahm-uker/helm/issues/92)) ([bd9dada](https://github.com/simone-rahm-uker/helm/commit/bd9dada672e82680cb9c97b6fb629e7b7bfc12b9))
* only specify dnd insecure-registry if host is defined ([4fdf09e](https://github.com/simone-rahm-uker/helm/commit/4fdf09e8dc4cc57460753d63ba4f2c1f2392263d))
* postgres instances conflicting ([e56308b](https://github.com/simone-rahm-uker/helm/commit/e56308b6efb5c8f1d8efc023dfc48b23ca2969ff))
* postgres statefulset use username from BYO secret ([f77daf2](https://github.com/simone-rahm-uker/helm/commit/f77daf294d1b2798916993aaad388d6bbddbbed4))
* remove dead comments in values (that were meant for harbor secrets but are not necessary) ([655c4a6](https://github.com/simone-rahm-uker/helm/commit/655c4a6a5a643195c3017d3ab4e95e3bf60ba84d))
* remove upgrade transition mechanism in PG secret. The secret must be pre-created anyway in all instances that have harbor (because of habor pre-upgrade hooks) ([7f28a98](https://github.com/simone-rahm-uker/helm/commit/7f28a98188a7a18e889cedec09dcedb718e982ee))
* set alloy image repository & tag ([8f6bb0e](https://github.com/simone-rahm-uker/helm/commit/8f6bb0efb19c27376f05f3d954723386054b92a7))
* set memcachedchunks repository of grafana-loki ([9a7a124](https://github.com/simone-rahm-uker/helm/commit/9a7a1245d68f70ece6b9822709ed2bba93dcee10))


### Miscellaneous Chores

* prepare 1.0.0 ([db4a32c](https://github.com/simone-rahm-uker/helm/commit/db4a32c7cb430bed91fa2fa8011274933e997014))

## [1.7.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.6.1...flame-hub-1.7.0) (2026-12-17)


### Features

* **flame-hub:** bump hub to 0.24.2 ([765d4b0](https://github.com/PrivateAIM/helm/commit/765d4b05c604f3efccb0fb6b5df3eebb9c752c79))
* **flame-hub:** bump hub to 0.24.3 and authup chart to 0.5.10 (beta.80) ([399f5a5](https://github.com/PrivateAIM/helm/commit/399f5a5e62c57a5b9e8892b73aa504dcbc20eb0f))
* **flame-hub:** enable the authup admin console ([3df5d48](https://github.com/PrivateAIM/helm/commit/3df5d4823bf541a4a755a1e56c9d0a4c5ac62b95))
* hub 0.24.2, node storage service 1.5.0 and authup admin console ([543fc56](https://github.com/PrivateAIM/helm/commit/543fc5665cd5cd8fe8ebd4322f933bf4373c74f9))
* **hub:** gateway: move authup snippetsfilter to proxysettingspolicy… ([#249](https://github.com/PrivateAIM/helm/issues/249)) ([5f0ed45](https://github.com/PrivateAIM/helm/commit/5f0ed45c37c3b15aaa6a7e9c0b35d086dc155ea7))


### Bug Fixes

* **flame-hub:** disable RBAC and service account token for static Hub targets ([#243](https://github.com/PrivateAIM/helm/issues/243)) ([152746d](https://github.com/PrivateAIM/helm/commit/152746db3a301248a4924c276c638c7df45e4448))
* **hub:** derive authup server name from the subchart's fullname helper ([8b78d62](https://github.com/PrivateAIM/helm/commit/8b78d627456f20fa305ff48c5d5161a54f4d3aba))

## [1.6.1](https://github.com/PrivateAIM/helm/compare/flame-hub-1.6.0...flame-hub-1.6.1) (2026-12-16)


### Miscellaneous Chores

* **flame-hub:** Synchronize global versions

## [1.6.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.5.1...flame-hub-1.6.0) (2026-12-16)


### Features

* **flame-hub:** bump hub to 0.24.0 ([a189ee6](https://github.com/PrivateAIM/helm/commit/a189ee6515fb367b2d3508ecf14940beadfe273d))
* **flame-hub:** bump hub to 0.24.1 ([96d68a7](https://github.com/PrivateAIM/helm/commit/96d68a7565a4b2aa0621455a283648fb5227e4b7))
* **flame-hub:** track authup chart 0.5.9 (beta.79) ([24b8983](https://github.com/PrivateAIM/helm/commit/24b8983b95f6b348351e52d57b6f6e45d367b861))

## [1.5.1](https://github.com/PrivateAIM/helm/compare/flame-hub-1.5.0...flame-hub-1.5.1) (2026-12-16)


### Miscellaneous Chores

* **flame-hub:** Synchronize global versions

## [1.5.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.4.2...flame-hub-1.5.0) (2026-12-04)


### Features

* **hub:** bump hub to v0.21.3 ([006208c](https://github.com/PrivateAIM/helm/commit/006208c4771b14822778546610cbcd595bfa778f))


### Bug Fixes

* **flame-hub:** bump hub to 0.21.0 and stop passing COOKIE_PREFIX to the backends ([#236](https://github.com/PrivateAIM/helm/issues/236)) ([8903282](https://github.com/PrivateAIM/helm/commit/890328207d7a5d71b2d418f687674095f1fe1408))
* **flame-hub:** bump the hub image to 0.21.1 ([#237](https://github.com/PrivateAIM/helm/issues/237)) ([cd18462](https://github.com/PrivateAIM/helm/commit/cd18462ea31fc30fb37a60820f9a42eb730933f0))
* **flame-hub:** give authup a refresh-token grace period ([3d1b896](https://github.com/PrivateAIM/helm/commit/3d1b896d64a732c1bb32918bbf2b76afc3a0df05))
* **hub:** bump to v0.21.3 ([311e451](https://github.com/PrivateAIM/helm/commit/311e451e7bce6b9d36c145defbd3cf8c3aed5869))
* **hub:** move hub v0.21.2 ([1cc1f7d](https://github.com/PrivateAIM/helm/commit/1cc1f7dba0bc084bfc37a73f0f309018fa2d4b7f))

## [1.4.2](https://github.com/PrivateAIM/helm/compare/flame-hub-1.4.1...flame-hub-1.4.2) (2026-12-01)


### Bug Fixes

* **flame-hub:** keep Grafana and Seaweed PVCs on helm uninstall ([#234](https://github.com/PrivateAIM/helm/issues/234)) ([21265a6](https://github.com/PrivateAIM/helm/commit/21265a66cc3dd7d484bede82d89d3adc95a1f63a))
* **flame-hub:** set pinned hub images to pullPolicy: IfNotPresent; pin images that were set to "latest" until now ([#233](https://github.com/PrivateAIM/helm/issues/233)) ([6ca74a7](https://github.com/PrivateAIM/helm/commit/6ca74a7e5fb1e025daf3b6d88beb3e55234e9106))

## [1.4.1](https://github.com/PrivateAIM/helm/compare/flame-hub-1.4.0...flame-hub-1.4.1) (2026-11-19)


### Miscellaneous Chores

* **flame-hub:** Synchronize global versions

## [1.4.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.3.0...flame-hub-1.4.0) (2026-11-19)


### Miscellaneous Chores

* **flame-hub:** Synchronize global versions

## [1.3.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.2.0...flame-hub-1.3.0) (2026-11-13)


### Features

* **flame-node:** route analysis auth through the global Authup instance ([fa7eaa8](https://github.com/PrivateAIM/helm/commit/fa7eaa87251553f08197a3de8820ff16ff2fd1b1))
* **flame-node:** route analysis auth through the global Authup instance ([fa7eaa8](https://github.com/PrivateAIM/helm/commit/fa7eaa87251553f08197a3de8820ff16ff2fd1b1))

## [1.2.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.1.0...flame-hub-1.2.0) (2026-10-30)


### Features

* **flame-hub:** track hub 0.19.1 and authup chart 0.5.3 (beta.71) ([#207](https://github.com/PrivateAIM/helm/issues/207)) ([71d5269](https://github.com/PrivateAIM/helm/commit/71d526977fb01903c323262ebfad4cc7a054ad31))
* **flame-hub:** track hub 0.19.2 and authup chart 0.5.4 (beta.72) ([313f870](https://github.com/PrivateAIM/helm/commit/313f870bf4946ce8e7e13ce8a15139c5d17da9de))
* restrict access to victoria logs within the cluster ([#208](https://github.com/PrivateAIM/helm/issues/208)) ([abe0208](https://github.com/PrivateAIM/helm/commit/abe020817bce0b8a18b4db6ea22c89ca8eeb0098))
* version bump to v1.2.0 ([4d753a4](https://github.com/PrivateAIM/helm/commit/4d753a465d30c1c408745629e29416df1cf6b3c3))


### Bug Fixes

* **flame-hub:** keep rabbitmq and grafana working across reschedules ([#211](https://github.com/PrivateAIM/helm/issues/211)) ([3ed6c15](https://github.com/PrivateAIM/helm/commit/3ed6c150d35ac592b7e2c55a0a87b86c32798d3b))

## [1.1.0](https://github.com/PrivateAIM/helm/compare/flame-hub-1.0.0...flame-hub-1.1.0) (2026-10-14)


### Features

* bump hub to v0.15.0 ([#188](https://github.com/PrivateAIM/helm/issues/188)) ([3004060](https://github.com/PrivateAIM/helm/commit/30040609aa1e28658e2e4e9dccb9a442f719ef37))
* **flame-hub:** track authup chart 0.5.0 (beta.68) and hub 0.17.0 ([c7e73ea](https://github.com/PrivateAIM/helm/commit/c7e73eae09be1c465e7473d68d047d1acee74a8c))
* **hub:** track authup chart 0.4.0 (beta.64) ([33654fa](https://github.com/PrivateAIM/helm/commit/33654fa93e4837672c9414ff592863247cff7a1b))


### Bug Fixes

* **flame-hub:** namespace session cookies so a widened cookieDomain doesn't collide with authup ([e56c23c](https://github.com/PrivateAIM/helm/commit/e56c23c593a1993c052d3e6937f1f57b4b734b88))

## [1.0.0](https://github.com/PrivateAIM/helm/compare/flame-hub-0.2.1...flame-hub-1.0.0) (2026-09-03)


### Features

* **hub:** replace Bitnami grafana subchart with upstream grafana/grafana chart ([#179](https://github.com/PrivateAIM/helm/issues/179)) ([07cf2c6](https://github.com/PrivateAIM/helm/commit/07cf2c6b1f3e2e157bba1a38239065f791e70859))
* mege develop in master ([8bf6d63](https://github.com/PrivateAIM/helm/commit/8bf6d634933407d76bb3d8f68c8223f248510735))
* mege develop in master ([8bf6d63](https://github.com/PrivateAIM/helm/commit/8bf6d634933407d76bb3d8f68c8223f248510735))

## [0.2.1](https://github.com/PrivateAIM/helm/compare/flame-hub-0.2.0...flame-hub-0.2.1) (2026-08-19)


### Features

* **hub:** theme the authup consoles with the hub design ([fd85d42](https://github.com/PrivateAIM/helm/commit/fd85d42f5dffc5bd6534a967e273683124d37de4))

## [0.2.0](https://github.com/PrivateAIM/helm/compare/flame-hub-0.1.0...flame-hub-0.2.0) (2026-08-11)


### ⚠ BREAKING CHANGES

* **flame-hub:** migrate harbor from bitnami to goharbor chart

### Features

* add database configuration for messenger ([cb0037a](https://github.com/PrivateAIM/helm/commit/cb0037a6c13f2b9a79d58143e48ea758a5b7c0f7))
* **authup:** pass TRUSTED_ORIGINS to server-core, defaulting to t… ([#143](https://github.com/PrivateAIM/helm/issues/143)) ([c95e160](https://github.com/PrivateAIM/helm/commit/c95e160b291bf7768f10c3fae04c2cc799b12025))
* **authup:** provision permissions, roles and registry client via authup provisioning ([#152](https://github.com/PrivateAIM/helm/issues/152)) ([d7fd514](https://github.com/PrivateAIM/helm/commit/d7fd514e0e875558da53f2fb690e3bd69c58893f))
* **flame-hub:** migrate harbor from bitnami to goharbor chart ([2cfc29f](https://github.com/PrivateAIM/helm/commit/2cfc29f5f050de1425d12457478d041fea1a0406))
* **flame-hub:** prepare postgres service and secret config for the upcoming migration to goharbor ([660b4bf](https://github.com/PrivateAIM/helm/commit/660b4bf9391b4f62731a270999b838d9e4450bd1))
* **flame-hub:** replace bitnami postgresql subchart with self-hosted postgres ([7ecdbb7](https://github.com/PrivateAIM/helm/commit/7ecdbb7ace6ed78c08bf8802f5605f6b758175aa))
* **hub:** separate harbor secret from main chart secret, generate random harbor "secretKey" in addition to password ([751a1c7](https://github.com/PrivateAIM/helm/commit/751a1c7a9a8f084735eefe407600e4395fe64a38))
* **hub:** tune startup and readiness probes of flame hub services ([#144](https://github.com/PrivateAIM/helm/issues/144)) ([42e565a](https://github.com/PrivateAIM/helm/commit/42e565a357591ed1ccc4f83fde2ce028b3aeead1))
* use postres user from secret for consistency ([454174b](https://github.com/PrivateAIM/helm/commit/454174bc37b3acfd0123032f888a83e0148b123e))


### Bug Fixes

* **hub:** implement the rabbit's suggestions: helper improvement, README clarity ([#168](https://github.com/PrivateAIM/helm/issues/168)) ([ac082b3](https://github.com/PrivateAIM/helm/commit/ac082b3d22bf74ec6f60114ff4d98eec571210cd))
* **hub:** increase seaweedFS maxVolumes number and volumeSizeLimitMB to 2G ([#155](https://github.com/PrivateAIM/helm/issues/155)) ([e79895e](https://github.com/PrivateAIM/helm/commit/e79895eed4406f4e3648a55c3b063af91fa4ab86))
* **hub:** reduce write events on new seaweed buckets ([dbe113b](https://github.com/PrivateAIM/helm/commit/dbe113bad9d6f85658a681ff6a4f350dc01b3b89))
* **hub:** remove orphan line of code in harbor secret ([884c3da](https://github.com/PrivateAIM/helm/commit/884c3dadf931ebd642ac4d44dfed637cbfff1183))
* postgres statefulset use username from BYO secret ([f77daf2](https://github.com/PrivateAIM/helm/commit/f77daf294d1b2798916993aaad388d6bbddbbed4))
* remove upgrade transition mechanism in PG secret. The secret must be pre-created anyway in all instances that have harbor (because of habor pre-upgrade hooks) ([7f28a98](https://github.com/PrivateAIM/helm/commit/7f28a98188a7a18e889cedec09dcedb718e982ee))

## [0.1.0](https://github.com/PrivateAIM/helm/compare/flame-hub-0.0.11...flame-hub-0.1.0) (2026-06-01)


### Features

* **authup:** Add image configuration for authup service in values.yaml and deployment template ([89aaa6c](https://github.com/PrivateAIM/helm/commit/89aaa6cb10c0bcb2957b2772d55c6a1307c44092))
* external gateway option ([#129](https://github.com/PrivateAIM/helm/issues/129)) ([c6ae564](https://github.com/PrivateAIM/helm/commit/c6ae5647fc3942238e22ab47771d628a18eb972b))
* **gateway:** add certificateRefNamespace support for TLS configuration ([38f67cb](https://github.com/PrivateAIM/helm/commit/38f67cb66fd750f1e3fe4b71f39b0af40b9f1b28))
* **hub:** add PUBLIC_URL environment variable to server core deployment ([d6c3183](https://github.com/PrivateAIM/helm/commit/d6c3183f8353d216278e7a1570af2b836af24232))
* **hub:** make replica count configurable for client UI ([#134](https://github.com/PrivateAIM/helm/issues/134)) ([0e049a3](https://github.com/PrivateAIM/helm/commit/0e049a38bc68b5731ae0fd9c033ca9c531251319))
* **hub:** Support Gateway API and provide gateway template with necessary nginx parameters ([#118](https://github.com/PrivateAIM/helm/issues/118)) ([9954b2a](https://github.com/PrivateAIM/helm/commit/9954b2a9cb794135cd21cd84ee63f3d51ce72cef))


### Bug Fixes

* Hub chart dependency authup bumped to 0.0.11 ([2409053](https://github.com/PrivateAIM/helm/commit/2409053d81e36ac75583790f74bd9093b1d3db7a))
* **hub:** appropriate pod update strategy for harbor RWO PVCs ([37da737](https://github.com/PrivateAIM/helm/commit/37da737907690e2e5f2d34bcead720013c15c8db))
* **hub:** load grafana VL plugin through extra env instead of chart value plugins. ([#132](https://github.com/PrivateAIM/helm/issues/132)) ([7ad228a](https://github.com/PrivateAIM/helm/commit/7ad228a0f0fb3985160382bfed55bf27d0f314e6))
* **hub:** Persist Docker Images and Master Images Repo for Hub Core W… ([#122](https://github.com/PrivateAIM/helm/issues/122)) ([d1d2bed](https://github.com/PrivateAIM/helm/commit/d1d2beda60e103a82e682bb739567d8c081ecd69))
* **hub:** pvc mount path for master-images repo, pvc resource policy keep ([26863a5](https://github.com/PrivateAIM/helm/commit/26863a598db0f85075c89644525d515c3f16accd))

## [0.0.11](https://github.com/PrivateAIM/helm/compare/flame-hub-0.0.10...flame-hub-0.0.11) (2026-03-25)


### Features

* hub: example values file, improved values comments, better readme ([#114](https://github.com/PrivateAIM/helm/issues/114)) ([7b9a729](https://github.com/PrivateAIM/helm/commit/7b9a7297810c8d07f47726a5b4a31dfbc3d70617))
* **hub:** Ingress controller independent ingress resources & merge root and hub sub path ingress ([#105](https://github.com/PrivateAIM/helm/issues/105)) ([588eeac](https://github.com/PrivateAIM/helm/commit/588eeac02099286305d2b2833d487191c9aa4df4))
* **hub:** use kubernetes secrets to store credentials ([#107](https://github.com/PrivateAIM/helm/issues/107)) ([d88ef7a](https://github.com/PrivateAIM/helm/commit/d88ef7abe8b60c6d210b18ea40b989b55f9a7bb8))
* **hub:** use single postgresql instance ([#112](https://github.com/PrivateAIM/helm/issues/112)) ([a352c79](https://github.com/PrivateAIM/helm/commit/a352c7973222e0932a858e752d6bcaf81843ef27))
* integrate Harbor ([#86](https://github.com/PrivateAIM/helm/issues/86)) ([dd1ac29](https://github.com/PrivateAIM/helm/commit/dd1ac2939e91dd0e80209a9fd854b97c1c6978d8))
* replace loki with victorialogs ([#89](https://github.com/PrivateAIM/helm/issues/89)) ([ff37fb6](https://github.com/PrivateAIM/helm/commit/ff37fb64181e8ced3f93385b07473fa1fe024fbf))
* replace mysql vs postgresql ([#109](https://github.com/PrivateAIM/helm/issues/109)) ([26a74b4](https://github.com/PrivateAIM/helm/commit/26a74b4bf1a17f207a567cb5264e7431fdac11a5))
* replace robot with client authentication/authroization ([#111](https://github.com/PrivateAIM/helm/issues/111)) ([29b2f5a](https://github.com/PrivateAIM/helm/commit/29b2f5a6924167df910d6205c212444d605bd88f))


### Bug Fixes

* adjust server-{messenger,storage} entrypoint command ([12b9277](https://github.com/PrivateAIM/helm/commit/12b927776fca53a807aa400733b1f00c188cfc58))
* adjust startup timeouts to prevent crashes with slow storage bac… ([0ea80ef](https://github.com/PrivateAIM/helm/commit/0ea80efe9489dfea7db59a5a85b4490b71728528))
* adjust startup timeouts to prevent crashes with slow storage backends ([4458554](https://github.com/PrivateAIM/helm/commit/44585540f10a073017b59fa3a788040365d90429))
* check if harbor.host is not empty ([26a4967](https://github.com/PrivateAIM/helm/commit/26a49678c0c8aac9914142ac4d2747f083170f75))
* further increase buffer size ([5097fa6](https://github.com/PrivateAIM/helm/commit/5097fa6b7ec6aafd76b2ddb6862ae347b76ab9e4))
* hub template syntax error ([f05d0ae](https://github.com/PrivateAIM/helm/commit/f05d0aea98ca716731acd40c609a99730cc2ebe6))
* increase authup ingress buffer size ([b4ca107](https://github.com/PrivateAIM/helm/commit/b4ca10771e69e41091188f583fc54329dac674e3))
* increase ingress buffer size; fixes 502 Error when requesting token from auth service ([#92](https://github.com/PrivateAIM/helm/issues/92)) ([bd9dada](https://github.com/PrivateAIM/helm/commit/bd9dada672e82680cb9c97b6fb629e7b7bfc12b9))
* only specify dnd insecure-registry if host is defined ([4fdf09e](https://github.com/PrivateAIM/helm/commit/4fdf09e8dc4cc57460753d63ba4f2c1f2392263d))
* postgres instances conflicting ([e56308b](https://github.com/PrivateAIM/helm/commit/e56308b6efb5c8f1d8efc023dfc48b23ca2969ff))
* remove dead comments in values (that were meant for harbor secrets but are not necessary) ([655c4a6](https://github.com/PrivateAIM/helm/commit/655c4a6a5a643195c3017d3ab4e95e3bf60ba84d))

## [0.0.10](https://github.com/PrivateAIM/helm/compare/flame-hub-0.0.9...flame-hub-0.0.10) (2025-11-21)


### Miscellaneous Chores

* **flame-hub:** Synchronize global versions

## [0.0.9](https://github.com/PrivateAIM/helm/compare/flame-hub-0.0.8...flame-hub-0.0.9) (2025-10-16)


### Miscellaneous Chores

* **flame-hub:** Synchronize global versions
