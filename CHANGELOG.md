# Changelog

## [1.4.3](https://github.com/Charg/technitium-kube-operator/compare/v1.4.2...v1.4.3) (2026-12-20)


### Bug Fixes

* **deps:** lock file maintenance ([#152](https://github.com/Charg/technitium-kube-operator/issues/152)) ([ea68582](https://github.com/Charg/technitium-kube-operator/commit/ea685829c041c769bb732e519d20e075d79a8857))
* **deps:** update kubernetes packages ([#161](https://github.com/Charg/technitium-kube-operator/issues/161)) ([dfd44d5](https://github.com/Charg/technitium-kube-operator/commit/dfd44d584e57e06038c04ba42c8d1ee92bc71048))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.35.0 ([#149](https://github.com/Charg/technitium-kube-operator/issues/149)) ([0196f0d](https://github.com/Charg/technitium-kube-operator/commit/0196f0d6b747a4465236e413cedde74615c43ac0))

## [1.4.2](https://github.com/Charg/technitium-kube-operator/compare/v1.4.1...v1.4.2) (2026-11-09)


### Bug Fixes

* **deps:** lock file maintenance ([#137](https://github.com/Charg/technitium-kube-operator/issues/137)) ([3a5754d](https://github.com/Charg/technitium-kube-operator/commit/3a5754de2d8ba644bbb4b7cbe733e7b2ecf68078))
* **deps:** update kubernetes packages to v0.37.2 ([#145](https://github.com/Charg/technitium-kube-operator/issues/145)) ([73d152e](https://github.com/Charg/technitium-kube-operator/commit/73d152ec56d783a3d12ba88d771844775d40498a))

## [1.4.1](https://github.com/Charg/technitium-kube-operator/compare/v1.4.0...v1.4.1) (2026-10-24)


### Bug Fixes

* **technitium:** keep credentials out of API request URLs ([#138](https://github.com/Charg/technitium-kube-operator/issues/138)) ([5a9fb68](https://github.com/Charg/technitium-kube-operator/commit/5a9fb68f965145d2c654944b0e0dfe2b7fd38683))

## [1.4.0](https://github.com/Charg/technitium-kube-operator/compare/v1.3.0...v1.4.0) (2026-10-16)


### Features

* **api:** show the record domain in kubectl get records ([#118](https://github.com/Charg/technitium-kube-operator/issues/118)) ([85984d5](https://github.com/Charg/technitium-kube-operator/commit/85984d5f0c01a09537852e84ead50600b6cf8145))
* **cluster:** cluster-aware Technitium upgrade rollout ([#133](https://github.com/Charg/technitium-kube-operator/issues/133)) ([705ddc1](https://github.com/Charg/technitium-kube-operator/commit/705ddc170768e7dc402b502955dbed296c103b80))
* **cluster:** readiness probe backed by the Technitium health check ([#131](https://github.com/Charg/technitium-kube-operator/issues/131)) ([c174bed](https://github.com/Charg/technitium-kube-operator/commit/c174bed92d90cca723bacce5139105694769b8c7))
* **cluster:** report the running Technitium version per node ([#130](https://github.com/Charg/technitium-kube-operator/issues/130)) ([4daeb33](https://github.com/Charg/technitium-kube-operator/commit/4daeb33aed06e86cf4f6e6681b909849a9e5d31a))
* default Technitium image to 15.6.1 ([#129](https://github.com/Charg/technitium-kube-operator/issues/129)) ([b0b9653](https://github.com/Charg/technitium-kube-operator/commit/b0b965395c536e73f6cf6be85d2e471d8ca3e5ef))


### Bug Fixes

* **cluster:** refresh a node's IP after its pod is rescheduled ([#132](https://github.com/Charg/technitium-kube-operator/issues/132)) ([3f1e480](https://github.com/Charg/technitium-kube-operator/commit/3f1e4800bd0b673e1e39d7d3d72a85b46c822bc7))

## [1.3.0](https://github.com/Charg/technitium-kube-operator/compare/v1.2.0...v1.3.0) (2026-10-15)


### Features

* **chart:** add optional RBAC for the ExternalDNS webhook sidecar ([#113](https://github.com/Charg/technitium-kube-operator/issues/113)) ([0ae2687](https://github.com/Charg/technitium-kube-operator/commit/0ae2687b3260b3ba2e1f87aed10a78c72e86ad0c))
* **external-dns:** add webhook provider backed by Record CRs ([#114](https://github.com/Charg/technitium-kube-operator/issues/114)) ([0ffe2b1](https://github.com/Charg/technitium-kube-operator/commit/0ffe2b112eddd00a3aed69fdc585a40b2a732d8a))

## [1.2.0](https://github.com/Charg/technitium-kube-operator/compare/v1.1.0...v1.2.0) (2026-10-15)


### Features

* **metrics:** add a Grafana dashboard for the Technitium and operator metrics ([3ee2aee](https://github.com/Charg/technitium-kube-operator/commit/3ee2aee146e7775aa6ea28b21de41d1f28781040))


### Bug Fixes

* **deps:** lock file maintenance ([#107](https://github.com/Charg/technitium-kube-operator/issues/107)) ([9b940cc](https://github.com/Charg/technitium-kube-operator/commit/9b940cc4afd519925d420c65bff67f7084906de6))
* **deps:** update go dependencies (non-major) ([#106](https://github.com/Charg/technitium-kube-operator/issues/106)) ([01f45e6](https://github.com/Charg/technitium-kube-operator/commit/01f45e685d16c9509c8206d9069afd0e2f071084))
* match records on name, type and data ([#112](https://github.com/Charg/technitium-kube-operator/issues/112)) ([3531eca](https://github.com/Charg/technitium-kube-operator/commit/3531eca8b27f7d8fbe2263146a3fc189cd7b4f03))
* **metrics:** make the Grafana dashboard survive operator rollouts and read cleaner ([65ad9b6](https://github.com/Charg/technitium-kube-operator/commit/65ad9b6c3f5553addf48352e6566a904a8d0c424))

## [1.1.0](https://github.com/Charg/technitium-kube-operator/compare/v1.0.3...v1.1.0) (2026-10-14)


### Features

* **cluster:** add an optional Service that targets only the Primary ([#108](https://github.com/Charg/technitium-kube-operator/issues/108)) ([a200513](https://github.com/Charg/technitium-kube-operator/commit/a2005138e945a8e6a129387df3aad911f35c5280))

## [1.0.3](https://github.com/Charg/technitium-kube-operator/compare/v1.0.2...v1.0.3) (2026-10-08)


### Bug Fixes

* **cluster:** give each replica its own server domain and keep foreign Service annotations ([#102](https://github.com/Charg/technitium-kube-operator/issues/102)) ([945caa5](https://github.com/Charg/technitium-kube-operator/commit/945caa59e541a655dc5c6571888191d28888a1b1))

## [1.0.2](https://github.com/Charg/technitium-kube-operator/compare/v1.0.1...v1.0.2) (2026-10-08)


### Bug Fixes

* **release:** log in to GHCR for cosign in the chart job ([#100](https://github.com/Charg/technitium-kube-operator/issues/100)) ([5cc65f9](https://github.com/Charg/technitium-kube-operator/commit/5cc65f955593c130575f51942151dce1411bc1bf))

## [1.0.1](https://github.com/Charg/technitium-kube-operator/compare/v1.0.0...v1.0.1) (2026-10-08)


### Bug Fixes

* **release:** sign chart with Helm 4 digest and speed up image build ([#98](https://github.com/Charg/technitium-kube-operator/issues/98)) ([f9952ee](https://github.com/Charg/technitium-kube-operator/commit/f9952eefd3aed5c0a6ecc69775293e0e5a1351dd))

## [1.0.0](https://github.com/Charg/technitium-kube-operator/compare/v0.1.0...v1.0.0) (2026-10-08)


### ⚠ BREAKING CHANGES

* target Zones at a managed instance via serverRef ([#48](https://github.com/Charg/technitium-kube-operator/issues/48))

### Features

* **api:** add TechnitiumCluster CRD scaffolding ([#41](https://github.com/Charg/technitium-kube-operator/issues/41)) ([#45](https://github.com/Charg/technitium-kube-operator/issues/45)) ([2b2de35](https://github.com/Charg/technitium-kube-operator/commit/2b2de3501581b38f96961a341cdfd3d700464e0d))
* **blocklist:** manage block lists and allow/block overrides via serverRef ([#64](https://github.com/Charg/technitium-kube-operator/issues/64)) ([4ba8c92](https://github.com/Charg/technitium-kube-operator/commit/4ba8c9211f7980c668b0130b1221af305288adc2))
* **ci:** added provenance to images/chart ([6a22657](https://github.com/Charg/technitium-kube-operator/commit/6a22657f1a0f86e124544259416bedeb5ff6b3c8))
* **ci:** added release-please ([9c3f014](https://github.com/Charg/technitium-kube-operator/commit/9c3f014a45a889fb0cdbfcf6d0c6492c64a31c7a))
* **ci:** added renovate config ([8fd36b0](https://github.com/Charg/technitium-kube-operator/commit/8fd36b0d6bf4ddacd75680c52935a4f3738b179c))
* **ci:** init envrc ([2c40bf6](https://github.com/Charg/technitium-kube-operator/commit/2c40bf60681368d93d734b39b3fd5722b64c505c))
* **cluster:** add scheduling controls to TechnitiumClusterSpec ([#88](https://github.com/Charg/technitium-kube-operator/issues/88)) ([b119ba2](https://github.com/Charg/technitium-kube-operator/commit/b119ba28c56cfc085b4473dcc392757ea83f5176))
* **cluster:** add Service traffic policy, API exposure and per-replica Services ([#97](https://github.com/Charg/technitium-kube-operator/issues/97)) ([97e47f5](https://github.com/Charg/technitium-kube-operator/commit/97e47f5120bfb4fa4a6de95d09647914496e5f57))
* **cluster:** finalizer teardown and PVC retention policy ([#57](https://github.com/Charg/technitium-kube-operator/issues/57)) ([6182c2f](https://github.com/Charg/technitium-kube-operator/commit/6182c2faa364dc4fb0ff5d3e217986db84c6c0dc))
* **cluster:** manage a PodDisruptionBudget for multi-replica clusters ([#95](https://github.com/Charg/technitium-kube-operator/issues/95)) ([dc56655](https://github.com/Charg/technitium-kube-operator/commit/dc566555c70dd97539c94cd8e9b974df6b5df02b))
* **cluster:** orchestrate cluster init/join across provisioned pods ([#56](https://github.com/Charg/technitium-kube-operator/issues/56)) ([17197b1](https://github.com/Charg/technitium-kube-operator/commit/17197b1415c25ff9dda07f78156be8b258dc0d10))
* **cluster:** per-node addressing and cluster status scaffolding ([#54](https://github.com/Charg/technitium-kube-operator/issues/54)) ([d40e2c5](https://github.com/Charg/technitium-kube-operator/commit/d40e2c5a67f7431edb11bc25295f4760002f71d6))
* **cluster:** provision spec.replicas independent instances ([#55](https://github.com/Charg/technitium-kube-operator/issues/55)) ([a98e849](https://github.com/Charg/technitium-kube-operator/commit/a98e849f67469f651ee0d103ce1d374f3f01ce69))
* **config:** wire manager connection to Technitium server ([#25](https://github.com/Charg/technitium-kube-operator/issues/25)) ([51215b3](https://github.com/Charg/technitium-kube-operator/commit/51215b3f8bc095f6612ccff2c3bd66896955f4ac))
* **controller:** finalizer-based zone deletion with orphan option ([#33](https://github.com/Charg/technitium-kube-operator/issues/33)) ([dab6972](https://github.com/Charg/technitium-kube-operator/commit/dab6972b683ee95447cbc481935f1ba6eee6670d))
* **controller:** first-boot bootstrap and Ready gating ([#43](https://github.com/Charg/technitium-kube-operator/issues/43)) ([#47](https://github.com/Charg/technitium-kube-operator/issues/47)) ([38ac9c6](https://github.com/Charg/technitium-kube-operator/commit/38ac9c6fa1a367417be71751b1998332689afaa8))
* **controller:** implement Zone create/update reconciliation ([#28](https://github.com/Charg/technitium-kube-operator/issues/28)) ([44d7ed0](https://github.com/Charg/technitium-kube-operator/commit/44d7ed0c6e94b9ead5728d37c1f070c276c340db))
* **controller:** provision TechnitiumCluster workload ([#42](https://github.com/Charg/technitium-kube-operator/issues/42)) ([#46](https://github.com/Charg/technitium-kube-operator/issues/46)) ([0a74463](https://github.com/Charg/technitium-kube-operator/commit/0a7446323b7871b15c9378d65d1a449781d06b29))
* **controller:** report Ready/Progressing/Degraded conditions and printer columns ([#31](https://github.com/Charg/technitium-kube-operator/issues/31)) ([7caecaa](https://github.com/Charg/technitium-kube-operator/commit/7caecaa45cd94dc1a95e939b802c3797a317e6e4))
* **dhcp:** manage DHCP scopes and reservations per serverRef ([#73](https://github.com/Charg/technitium-kube-operator/issues/73)) ([421d236](https://github.com/Charg/technitium-kube-operator/commit/421d23639a943336b83078b1b7031cd0aa6349f9)), closes [#68](https://github.com/Charg/technitium-kube-operator/issues/68)
* **dnsapp:** install and configure DNS apps per serverRef ([#72](https://github.com/Charg/technitium-kube-operator/issues/72)) ([e89c685](https://github.com/Charg/technitium-kube-operator/commit/e89c6856752884db426e5ea753037d890bb846b3)), closes [#67](https://github.com/Charg/technitium-kube-operator/issues/67)
* **dnssec:** sign and unsign zones per serverRef ([#70](https://github.com/Charg/technitium-kube-operator/issues/70)) ([4ad1762](https://github.com/Charg/technitium-kube-operator/commit/4ad17626c3284115a17ee108e7dd2b83e95815a3)), closes [#65](https://github.com/Charg/technitium-kube-operator/issues/65)
* init helm chart ([3baf18d](https://github.com/Charg/technitium-kube-operator/commit/3baf18da225d35f23a7f4f682f3355e31e6a4422))
* **metrics:** export Technitium DNS traffic metrics ([#96](https://github.com/Charg/technitium-kube-operator/issues/96)) ([45f0e61](https://github.com/Charg/technitium-kube-operator/commit/45f0e61d92ea09867b32d68c522e610da87d0766))
* **record:** manage DNS records via serverRef ([#58](https://github.com/Charg/technitium-kube-operator/issues/58)) ([7db1760](https://github.com/Charg/technitium-kube-operator/commit/7db1760d62ff1588f6e3a750556d6eb86d394f65))
* **settings:** manage server settings via serverRef ([#63](https://github.com/Charg/technitium-kube-operator/issues/63)) ([c39a644](https://github.com/Charg/technitium-kube-operator/commit/c39a644923ef374594d1ee7d85ef950002403ea4))
* target Zones at a managed instance via serverRef ([#48](https://github.com/Charg/technitium-kube-operator/issues/48)) ([5df7ef7](https://github.com/Charg/technitium-kube-operator/commit/5df7ef7c8ed31344fc8327779d9fadd938e839fa))
* **technitium:** add Technitium DNS Server API client ([#17](https://github.com/Charg/technitium-kube-operator/issues/17)) ([49d9ef4](https://github.com/Charg/technitium-kube-operator/commit/49d9ef40810c7fa59c523aceff8e8988524aad85))
* **webhook:** validate Zone spec and default type via admission webhook ([#34](https://github.com/Charg/technitium-kube-operator/issues/34)) ([110442a](https://github.com/Charg/technitium-kube-operator/commit/110442a0e5c79bcc09986ba741b8d744461e6491))
* **zone:** define Zone CRD API types ([#15](https://github.com/Charg/technitium-kube-operator/issues/15)) ([49080ba](https://github.com/Charg/technitium-kube-operator/commit/49080bad41b8ea4c5ee0b1a423c6adf5a135bbc0))
* **zone:** forwarder DNSSEC validation and proxy support ([#71](https://github.com/Charg/technitium-kube-operator/issues/71)) ([d1eb66d](https://github.com/Charg/technitium-kube-operator/commit/d1eb66dcbe28e31ea46c4dc2f8f583d54acd106f)), closes [#66](https://github.com/Charg/technitium-kube-operator/issues/66)
* **zone:** join zones to the cluster catalog on multi-replica clusters ([#89](https://github.com/Charg/technitium-kube-operator/issues/89)) ([9ecdac1](https://github.com/Charg/technitium-kube-operator/commit/9ecdac1ebe0f2a9b32f28470f4146de286b2db5b))


### Bug Fixes

* **chart:** correct repo and image names, and stale replicas docs ([#87](https://github.com/Charg/technitium-kube-operator/issues/87)) ([74da0ed](https://github.com/Charg/technitium-kube-operator/commit/74da0ed1b226b208c9281fb44401a448112b37b5))
* **chart:** generate CRDs, RBAC and webhooks from config/ ([#80](https://github.com/Charg/technitium-kube-operator/issues/80)) ([8d20104](https://github.com/Charg/technitium-kube-operator/commit/8d201042ed39577ca194899dbbca15d4c1e7cec0))
* **ci:** use just instead of make ([5953f48](https://github.com/Charg/technitium-kube-operator/commit/5953f489525f3c7abe856290fb9c3315e347998d))
* **cluster:** gate readiness on the DNS port ([#94](https://github.com/Charg/technitium-kube-operator/issues/94)) ([97a7ac7](https://github.com/Charg/technitium-kube-operator/commit/97a7ac7f2130ed72fea2003affb979015c3546f7))
* **cluster:** gate Ready on primary-reported convergence ([#60](https://github.com/Charg/technitium-kube-operator/issues/60)) ([4972d85](https://github.com/Charg/technitium-kube-operator/commit/4972d85e688bf801c58cfbdaad1314f737233c2f))
* **cluster:** reject adminSecretRef outside the operator namespace ([#90](https://github.com/Charg/technitium-kube-operator/issues/90)) ([37a1d38](https://github.com/Charg/technitium-kube-operator/commit/37a1d38498ee3f61cd5995f60b0ff2636e88854b))
* **cluster:** retain generated admin Secret with retained PVCs ([#91](https://github.com/Charg/technitium-kube-operator/issues/91)) ([bc2d990](https://github.com/Charg/technitium-kube-operator/commit/bc2d99064fc9105814b70242d6b27209b9ab1fbe))
* **deps:** lock file maintenance ([#78](https://github.com/Charg/technitium-kube-operator/issues/78)) ([0ba8d3c](https://github.com/Charg/technitium-kube-operator/commit/0ba8d3cb07eb5413c50300a268ec539b7135b638))
* **deps:** update go dependencies (non-major) ([#36](https://github.com/Charg/technitium-kube-operator/issues/36)) ([d95843e](https://github.com/Charg/technitium-kube-operator/commit/d95843e675678e89717d4bbe471217c08e38bced))
* **deps:** update go dependencies (non-major) ([#74](https://github.com/Charg/technitium-kube-operator/issues/74)) ([58b4289](https://github.com/Charg/technitium-kube-operator/commit/58b428906d616552288932da7443450dd0dff045))
* send serverRef writes to the cluster's Primary ([#85](https://github.com/Charg/technitium-kube-operator/issues/85)) ([cfa62f8](https://github.com/Charg/technitium-kube-operator/commit/cfa62f840e68f3941d3b38f7f6a2853752fd5270))
