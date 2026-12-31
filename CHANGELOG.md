# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [0.1.54] - 2026-12-31

### Security
- Bumped msgpack from 1.8.7 to 1.8.8 (GHSA-2h8x-wf8h-5gp6, GHSA-9jqc-mfr7-47f3, GHSA-vqmj-5m9p-qq9h).

## [0.1.53] - 2026-12-30

### Changed
- Bumped tailwindcss-rails from 4.7.0 to 4.7.1
- Bumped yard from 0.9.47 to 0.9.49
- Bumped puma from 8.2.0 to 8.2.1
- Bumped image_processing from 2.3.1 to 2.3.4
- Bumped sqlite3 from 2.10.2 to 2.12.0
- Bumped debug from 1.13.2 to 1.13.3
- Bumped nokogiri from 1.19.8 to 1.20.0
- Bumped thruster from 0.1.29 to 0.1.30

## [0.1.52] - 2026-12-28

### Security
- Bumped nokogiri from 1.19.7 to 1.19.8 (GHSA-6hw9-9f4r-6qjx, GHSA-gqcm-cgjr-rj43, GHSA-m2m9-x8hc-cr69).

## [0.1.51] - 2026-12-24

### Security
- Bumped bootsnap from 1.27.0 to 1.27.1 (GHSA-g89x-j74c-fw84).
- Bumped kamal from 2.12.0 to 2.13.0 (GHSA-4php-9m4f-pxp7: it boots kamal-proxy 0.10.5). If you deploy with Kamal, run `kamal proxy reboot` afterwards; upgrading the gem alone does not replace a running proxy.
- Bumped psych from 5.3.1 to 5.5.5 (GHSA-cc8r-2g8f-7gh9, GHSA-g66p-mmhj-j648, GHSA-jq8v-72r3-49jr). The Gemfile now requires `psych >= 5.5.4` directly, because rdoc 8 no longer depends on it.
- Bumped rdoc from 7.2.0 to 8.2.0 (GHSA-r7hm-9qmr-qfh4; adds rbs 4.3.0 as a dependency).
- Bumped rubyzip from 3.7.0 to 3.9.0 (GHSA-52ff-mjh2-chm5, GHSA-8r6w-687c-6m4x, GHSA-fmhr-2h97-2qjq).

### Changed
- Bumped thruster from 0.1.28 to 0.1.29
- Bumped debug from 1.11.2 to 1.13.2

## [0.1.50] - 2026-12-19

### Security
- Bumped action_text-trix from 2.1.18 to 2.1.21 (GHSA-9r93-g3mq-3hqw, GHSA-gvfx-pgvh-w672).

## [0.1.49] - 2026-12-18

### Security
- Bumped crass from 1.0.8 to 1.0.10 (GHSA-cpc4-vxpc-8mf7, GHSA-r354-rvfx-wqvc).

## [0.1.48] - 2026-12-16

### Changed
- Bumped yard from 0.9.46 to 0.9.47
- Bumped bootsnap from 1.26.2 to 1.27.0
- Bumped puma from 8.1.4 to 8.2.0
- Bumped debug from 1.11.1 to 1.11.2
- Bumped hyperliquid from 2.0.1 to 2.0.2 (adds httpx as a runtime dependency)
- Bumped selenium-webdriver from 4.54.0 to 4.55.0

## [0.1.47] - 2026-12-09

### Changed
- Bumped image_processing from 2.2.2 to 2.3.1
- Bumped webmock from 4.0.0 to 4.4.1 (adds diff-lcs 2.1.0 as a test dependency)

## [0.1.46] - 2026-12-07

### Changed
- Bumped webmock from 3.42.0 to 4.0.0 (test-only; the suite uses none of its breaking patterns)

## [0.1.45] - 2026-12-05

### Security
- Bumped websocket-driver from 0.9.1 to 0.9.2 (CVE-2026-144293, CVE-2026-144294).

## [0.1.44] - 2026-12-03

### Changed
- Bumped webmock from 3.41.0 to 3.42.0
- Bumped puma from 8.1.2 to 8.1.4
- Bumped yard from 0.9.45 to 0.9.46

## [0.1.43] - 2026-12-02

### Security
- Bumped addressable from 2.9.2 to 2.10.0 (CVE-2026-141524, CVE-2026-141525, CVE-2026-141526, CVE-2026-141527, CVE-2026-141528, CVE-2026-141529, CVE-2026-141530, CVE-2026-141531, CVE-2026-141532, CVE-2026-141535, CVE-2026-141536, CVE-2026-141537, CVE-2026-141538, CVE-2026-141539).

## [0.1.42] - 2026-11-30

### Security
- Bumped websocket-driver from 0.8.2 to 0.9.1 (GHSA-pf93-24xc-xgxc).

## [0.1.41] - 2026-11-26

### Changed
- Bumped selenium-webdriver from 4.52.0 to 4.54.0
- Bumped image_processing from 2.2.0 to 2.2.2
- Bumped bootsnap from 1.26.1 to 1.26.2
- Bumped thruster from 0.1.27 to 0.1.28
- Bumped rack from 3.2.8 to 3.2.9
- Bumped webmock from 3.34.0 to 3.41.0
- Bumped brakeman from 8.1.0 to 8.1.1

## [0.1.40] - 2026-11-26

### Security
- Bumped Ruby from 3.4.12 to 3.4.13 (`.ruby-version` and the Dockerfile's `RUBY_VERSION`) for Ruby2Shell (CVE-2026-132825, a heap overflow in string case conversion reachable without authentication in default Rails apps) and the six regexp/string flaws fixed with it. Docker Compose deployments get it on the next rebuild: `docker compose -f docker-compose.prod.yml up -d --build`.
- Bumped net-ssh from 7.3.8 to 7.3.10 (GHSA-hjwv-j52r-xcg7: revoked `known_hosts` keys accepted; GHSA-qcf4-j55x-72hv: HTTPS proxy skipped TLS verification). It is used only by the Kamal deploy tooling.
- Bumped httpx from 1.7.2 to 1.9.2 (CVE-2026-129784), with http-2 from 1.1.2 to 1.3.0.

## [0.1.39] - 2026-11-18

### Changed
- Bumped puma from 8.0.2 to 8.1.2

## [0.1.38] - 2026-11-13

### Changed
- Bumped msgpack from 1.8.3 to 1.8.7

## [0.1.37] - 2026-11-12

### Security
- Bumped Ruby from 3.4.8 to 3.4.12 (`.ruby-version` and the Dockerfile's `RUBY_VERSION`). This picks up the bundled zlib fix for CVE-2026-27820 (Ruby 3.4.9) and the Regexp compilation fixes behind GitLab's CVE-2026-89078, CVE-2026-93577, CVE-2026-97229 and CVE-2026-110264 (Ruby 3.4.12). Docker Compose deployments get it on the next rebuild: `docker compose -f docker-compose.prod.yml up -d --build`.

## [0.1.36] - 2026-11-11

### Changed
- Bumped solid_queue from 1.7.0 to 1.7.2

## [0.1.35] - 2026-11-04

### Changed
- Bumped bootsnap from 1.26.0 to 1.26.1
- Bumped hyperliquid from 2.0.0 to 2.0.1
- Bumped selenium-webdriver from 4.51.0 to 4.52.0
- Bumped tailwindcss-rails from 4.6.0 to 4.7.0

### Security
- Bumped rails from 8.1.4 to 8.1.4.1 (GHSA-5957-c7qm-m469, GHSA-2586-8ghr-69fj, GHSA-2gff-2mmg-m73p, GHSA-gmj8-hvj3-49mw, GHSA-r9jg-fmfx-2gv6, GHSA-rwvh-fw6r-pwvp, GHSA-wm3x-v3qw-4jh3, GHSA-x6mj-8jx9-qhqv, GHSA-2p2f-4rq4-gjwc, GHSA-68p9-83h6-5wpj, GHSA-rq8q-p985-fjq7, GHSA-v6rj-xm57-3p59, GHSA-3f4q-8x5m-76v8, GHSA-3w93-6hmw-whh4, GHSA-4v2w-w6g6-f8f8, GHSA-f3w6-w445-fwh9, GHSA-hfr4-8rjc-97m2, GHSA-p2pm-g2h6-7j5j, GHSA-v924-7rp8-4mxh, GHSA-2w9f-fxwj-w2qf, GHSA-8474-xrp6-wh69)

## [0.1.34] - 2026-11-04

### Changed
- Bumped crass from 1.0.7 to 1.0.8

### Security
- Bumped addressable from 2.9.0 to 2.9.2 (GHSA-4w5q-wg7v-w6gp, GHSA-539f-xcgw-2gjg, GHSA-8gmh-2hhj-2hv9, GHSA-9crm-g4mf-wc5j, GHSA-9f42-57jx-vpp3, GHSA-j82w-28jv-3pmj, GHSA-qq38-m9mg-xjj5)
- Bumped loofah from 2.25.2 to 2.25.3 (GHSA-345x-3rq2-jfrm, GHSA-h6v6-rg66-fqj4, GHSA-jcff-cj73-4w4f, GHSA-m3x9-938q-5767, GHSA-mf2j-8f84-cc9q, GHSA-p9wj-w8xq-vjx6)
- Bumped nokogiri from 1.19.4 to 1.19.7 (GHSA-3w22-6jfg-527w, GHSA-4p39-36wj-23h4, GHSA-v995-44v6-5fqm)
- Bumped net-ssh from 7.3.1 to 7.3.8 (GHSA-3x7f-q7wf-fp73, GHSA-ggxh-cfwq-5xqc, GHSA-pfqh-p9vh-wx4p, GHSA-qpg5-fx6p-8cq3, GHSA-r75w-7fhp-84w8, GHSA-rpq3-v334-f5pm, GHSA-vxj5-fg65-x765)
- Bumped rack from 3.2.7 to 3.2.8 (GHSA-2j8w-xcrc-x985, GHSA-5v64-555j-wjxm, GHSA-p8x9-v4hv-2w4g, GHSA-wvg4-6p58-3gh3)
- Bumped rails-html-sanitizer from 1.7.1 to 1.7.2 (GHSA-cpgf-5mjf-73p7, GHSA-h7wh-q2qr-458c)
- Bumped sqlite3 from 2.10.1 to 2.10.2 (GHSA-4fqr-96q8-xrfx)

## [0.1.33] - 2026-10-21

### Changed
- Bumped sqlite3 from 2.9.6 to 2.10.1

## [0.1.32] - 2026-10-15

### Changed
- Bumped selenium-webdriver from 4.50.0 to 4.51.0
- Bumped thruster from 0.1.26 to 0.1.27
- Bumped webmock from 3.26.4 to 3.34.0

## [0.1.31] - 2026-10-12

### Changed
- Bumped hyperliquid from 1.9.2 to 2.0.0 (supersedes Dependabot #94). The app uses none of the APIs that 2.0.0 removed or changed (`Info#aligned_quote_token_info`, `Exchange#activate_outcome_deployer`, WebSocket `subscribe`).
- The SDK now raises `ArgumentError` for a `HYPERLIQUID_PRIVATE_KEY` that isn't 64 hex characters (with an optional `0x` prefix). Every key that worked before still works.

### Fixed
- Subaccount listing called an SDK method (`Info#user_subaccounts`) whose request the Hyperliquid API rejects with HTTP 422, and it crashed when the wallet had no subaccounts because the API returns `null`. It now uses `Info#sub_accounts2` and treats `null` as no subaccounts.
- Creating a subaccount stored `nil` as the hedge's account, because the new address is in the response's `response.data`, not a top-level `subAccountUser`. `create_subaccount` now returns the address and raises if the exchange rejects the request or returns no valid address.

## [0.1.30] - 2026-10-07

### Changed
- Bumped brakeman from 8.0.6 to 8.1.0
- Bumped eth from 0.5.17 to 0.5.18
- Bumped hyperliquid from 1.9.0 to 1.9.2
- Bumped image_processing from 2.1.0 to 2.2.0
- Bumped selenium-webdriver from 4.49.0 to 4.50.0

## [0.1.29] - 2026-09-30

### Changed
- Bumped rails from 8.1.3.1 to 8.1.4
- Bumped solid_cable from 4.0.2 to 4.1.0

## [0.1.28] - 2026-09-23

### Security
- Moved the `rbsecp256k1` fork ([carter2099/rbsecp256k1](https://github.com/carter2099/rbsecp256k1)) from 6.0.0 to 6.1.0, which compiles the bundled libsecp256k1 from v0.8.0 instead of v0.2.0 (2022). That picks up upstream's constant-time fixes for Clang >= 14 and GCC >= 13 (v0.3.1/v0.3.2) and the more robust stack clearing of secrets (v0.6.0, v0.7.1). `eth` signing and recovery are unchanged; verified against the EIP-712 `Mail` test vector.

## [0.1.27] - 2026-09-23

### Changed
- Bumped bootsnap from 1.25.0 to 1.26.0
- Bumped hyperliquid from 1.8.0 to 1.9.0
- Bumped image_processing from 2.0.3 to 2.1.0
- Bumped mission_control-jobs from 1.2.0 to 1.3.1
- Bumped selenium-webdriver from 4.48.0 to 4.49.0

## [0.1.26] - 2026-09-23

### Security
- Moved rubyzip from 2.4.1 to 3.7.0 to fix a path traversal in `Zip::Entry#extract` ([CVE-2026-85396 / GHSA-47m2-wp7j-p9vc](https://github.com/advisories/GHSA-47m2-wp7j-p9vc)). The `eth` gem requires `rbsecp256k1`, whose last release (6.0.0, 2023) pins rubyzip to 2.x, so `rbsecp256k1` is now installed from the fork [carter2099/rbsecp256k1](https://github.com/carter2099/rbsecp256k1), which changes only that constraint. rubyzip was only used while compiling `rbsecp256k1` and by the test-only selenium-webdriver.

## [0.1.25] - 2026-09-02

### Changed
- Bumped selenium-webdriver from 4.47.0 to 4.48.0
- Bumped thruster from 0.1.25 to 0.1.26
- Bumped mission_control-jobs from 1.1.0 to 1.2.0
- Bumped webmock from 3.26.3 to 3.26.4

## [0.1.24] - 2026-08-26

### Changed
- Bumped webmock from 3.26.2 to 3.26.3
- Bumped solid_queue from 1.6.0 to 1.7.0

## [0.1.23] - 2026-08-19

### Changed
- Bumped brakeman from 8.0.5 to 8.0.6
- Bumped rack from 3.2.6 to 3.2.7
- Bumped selenium-webdriver from 4.46.0 to 4.47.0
- Bumped thruster from 0.1.23 to 0.1.25

### Security
- Bumped mail from 2.9.0 to 2.9.1 to address email address spoofing via malformed RFC 2047 encoded-words ([GHSA-mvxr-6m87-mv2q](https://github.com/mikel/mail/security/advisories/GHSA-mvxr-6m87-mv2q))

## [0.1.22] - 2026-08-14

### Changed
- Bumped bootsnap from 1.24.6 to 1.25.0
- Bumped image_processing from 2.0.2 to 2.0.3

### Security
- Bumped sqlite3 from 2.9.5 to 2.9.6 to address use-after-free in SQLite aggregate arguments in heap-allocated argument array ([GHSA-mwm8-39rw-8826](https://github.com/sparklemotion/sqlite3-ruby/security/advisories/GHSA-mwm8-39rw-8826))

## [0.1.21] - 2026-08-05

### Changed
- Bumped rails from 8.1.3 to 8.1.3.1
- Bumped solid_queue from 1.4.0 to 1.6.0

### Security
- Bumped json from 2.19.3 to 2.21.2 to address heap buffer overflow when streaming to an IO ([CVE-2026-54696](https://nvd.nist.gov/vuln/detail/CVE-2026-54696), [GHSA-x2f5-4prf-w687](https://github.com/ruby/json/security/advisories/GHSA-x2f5-4prf-w687))
- Bumped loofah from 2.25.1 to 2.25.2 to address javascript: URI bypass via numeric character references without semicolons ([GHSA-5qhf-9phg-95m2](https://github.com/flavorjones/loofah/security/advisories/GHSA-5qhf-9phg-95m2)), javascript: URI bypass via named whitespace character references ([GHSA-8whx-365g-h9vv](https://github.com/flavorjones/loofah/security/advisories/GHSA-8whx-365g-h9vv)), and SVG href attribute bypassing local-reference restriction ([GHSA-9wjq-cp2p-hrgf](https://github.com/flavorjones/loofah/security/advisories/GHSA-9wjq-cp2p-hrgf))
- Bumped rails-html-sanitizer from 1.7.0 to 1.7.1 to address possible XSS with certain configurations ([GHSA-cj75-f6xr-r4g7](https://github.com/rails/rails-html-sanitizer/security/advisories/GHSA-cj75-f6xr-r4g7))
- Bumped websocket-driver from 0.8.0 to 0.8.2 to address memory exhaustion via protocol length headers ([CVE-2026-54463](https://www.cve.org/CVERecord/SearchResults?query=CVE-2026-54463), [GHSA-ghhp-3qvg-889p](https://github.com/faye/websocket-driver-ruby/security/advisories/GHSA-ghhp-3qvg-889p)), resource limit bypass via message compression ([CVE-2026-54464](https://www.cve.org/CVERecord/SearchResults?query=CVE-2026-54464), [GHSA-33ph-fccm-39pj](https://github.com/faye/websocket-driver-ruby/security/advisories/GHSA-33ph-fccm-39pj)), memory exhaustion in HTTP header parser ([CVE-2026-54465](https://www.cve.org/CVERecord/SearchResults?query=CVE-2026-54465), [GHSA-8j3g-f24p-4mpw](https://github.com/faye/websocket-driver-ruby/security/advisories/GHSA-8j3g-f24p-4mpw)), and DoS via malformed Host header ([CVE-2026-61666](https://www.cve.org/CVERecord?id=CVE-2026-61666), [GHSA-2x63-gw47-w4mm](https://github.com/faye/websocket-driver-ruby/security/advisories/GHSA-2x63-gw47-w4mm))

## [0.1.20] - 2026-07-28

### Changed
- Bumped yard from 0.9.44 to 0.9.45
- Bumped selenium-webdriver from 4.45.0 to 4.46.0
- Bumped solid_cable from 4.0.0 to 4.0.2
- Bumped thruster from 0.1.22 to 0.1.23

## [0.1.19] - 2026-07-01

### Changed
- Bumped thruster from 0.1.21 to 0.1.22

### Security
- Bumped crass from 1.0.6 to 1.0.7 to address deeply nested CSS blocks and functions triggering SystemStackError or excessive memory usage ([GHSA-6jxj-px6v-747w](https://github.com/rgrove/crass/security/advisories/GHSA-6jxj-px6v-747w)), large numeric exponents causing CPU and memory denial of service ([GHSA-6wmf-3r64-vcwv](https://github.com/rgrove/crass/security/advisories/GHSA-6wmf-3r64-vcwv)), non-ASCII characters causing superlinear CPU consumption ([GHSA-8vfg-2r28-hvhj](https://github.com/rgrove/crass/security/advisories/GHSA-8vfg-2r28-hvhj)), and adjacent CSS comments triggering SystemStackError ([GHSA-wwpr-jff3-395c](https://github.com/rgrove/crass/security/advisories/GHSA-wwpr-jff3-395c))
- Bumped msgpack from 1.8.0 to 1.8.3 to address use-after-free in MessagePack::Buffer#clear enabling cross-buffer disclosure ([CVE-2026-54522](https://www.cve.org/CVERecord/SearchResults?query=CVE-2026-54522), [GHSA-4mrv-5p47-p938](https://github.com/msgpack/msgpack-ruby/security/advisories/GHSA-4mrv-5p47-p938))

## [0.1.18] - 2026-06-24

### Changed
- Bumped kamal from 2.11.0 to 2.12.0
- Bumped nokogiri from 1.19.3 to 1.19.4

### Security
- Bumped concurrent-ruby from 1.3.6 to 1.3.7 to address AtomicReference#update livelock with Float::NAN ([CVE-2026-54904](https://nvd.nist.gov/vuln/detail/CVE-2026-54904), GHSA-h8w8-99g7-qmvj), ReentrantReadWriteLock read-count overflow ([CVE-2026-54905](https://nvd.nist.gov/vuln/detail/CVE-2026-54905), GHSA-wv3x-4vxv-whpp), and ReadWriteLock wrong-thread write release ([CVE-2026-54906](https://nvd.nist.gov/vuln/detail/CVE-2026-54906), GHSA-6wx8-w4f5-wwcr)
- Bumped faraday from 2.14.2 to 2.14.3 to address uncontrolled recursion in NestedParamsEncoder allowing stack exhaustion DoS ([CVE-2026-54297](https://nvd.nist.gov/vuln/detail/CVE-2026-54297), GHSA-98m9-hrrm-r99r)

## [0.1.17] - 2026-06-17

### Changed
- Bumped brakeman, selenium-webdriver, hyperliquid, and tailwindcss-rails dependencies

### Security
- Bumped net-imap to 0.6.4.1 to address command injection via non-synchronizing literal ([CVE-2026-47240](https://nvd.nist.gov/vuln/detail/CVE-2026-47240), GHSA-8p34-64r3-mwg8), denial of service via incomplete validation ([CVE-2026-47241](https://nvd.nist.gov/vuln/detail/CVE-2026-47241), GHSA-c4fp-cxrr-mj66), and command injection via ID command argument ([CVE-2026-47242](https://nvd.nist.gov/vuln/detail/CVE-2026-47242), GHSA-46q3-7gv7-qmgg)

## [0.1.16] - 2026-06-10

### Changed
- Bumped sqlite3 dependency

## [0.1.15] - 2026-06-04

### Changed
- Bumped bootsnap and image_processing dependencies

### Security
- Bumped erb to 6.0.4 to address @_init deserialization guard bypass ([CVE-2026-41316](https://nvd.nist.gov/vuln/detail/CVE-2026-41316), GHSA-q339-8rmv-2mhv)

## [0.1.14] - 2026-05-27

### Changed
- Bumped image_processing to 2.0.1 (major version)

## [0.1.13] - 2026-05-27

### Changed
- Bumped yard dependency

## [0.1.12] - 2026-05-27

### Changed
- Bumped bootsnap, puma, hyperliquid, solid_cable, and jbuilder dependencies

### Security
- Bumped faraday to 2.14.2 to address incomplete fix for protocol-relative URI host scoping bypass ([CVE-2026-33637](https://nvd.nist.gov/vuln/detail/CVE-2026-33637), GHSA-5rv5-xj5j-3484)

## [0.1.11] - 2026-05-20

### Changed
- Bumped jbuilder and thruster dependencies

### Security
- Bumped net-imap to 0.6.4 to address DoS in SCRAM-* authentication ([GHSA-87pf-fpwv-p7m7](https://github.com/ruby/net-imap/security/advisories/GHSA-87pf-fpwv-p7m7)), command injection via raw arguments ([GHSA-hm49-wcqc-g2xg](https://github.com/ruby/net-imap/security/advisories/GHSA-hm49-wcqc-g2xg)), command injection via unvalidated Symbol inputs ([GHSA-75xq-5h9v-w6px](https://github.com/ruby/net-imap/security/advisories/GHSA-75xq-5h9v-w6px)), and related advisories ([GHSA-q2mw-fvj9-vvcw](https://github.com/ruby/net-imap/security/advisories/GHSA-q2mw-fvj9-vvcw), [GHSA-vcgp-9326-pqcp](https://github.com/ruby/net-imap/security/advisories/GHSA-vcgp-9326-pqcp))

## [0.1.10] - 2026-05-13

### Security
- Bumped addressable to 2.9.0 to address ReDoS in Addressable templates ([GHSA-h27x-rffw-24p4](https://github.com/sporkmonger/addressable/security/advisories/GHSA-h27x-rffw-24p4))
- Bumped rack-session to 2.1.2 to address session forgery via decrypt failure fallback ([GHSA-33qg-7wpp-89cq](https://github.com/rack/rack-session/security/advisories/GHSA-33qg-7wpp-89cq))

## [0.1.9] - 2026-05-13

### Changed
- Bumped hyperliquid, bootsnap, and selenium-webdriver dependencies

## [0.1.8] - 2026-05-06

### Changed
- Bumped hyperliquid, bootsnap, and sqlite3 dependencies

## [0.1.7] - 2026-04-29

### Changed
- Bumped puma, bootsnap, hyperliquid, and nokogiri dependencies

## [0.1.6] - 2026-04-23

### Changed
- Bumped rack, selenium-webdriver, puma (7→8), sqlite3, propshaft, and yard dependencies

### Security
- Updated action_text-trix to 2.1.18 to address XSS via JSON deserialization bypass in drag-and-drop ([GHSA-53p3-c7vp-4mcc](https://github.com/basecamp/trix/security/advisories/GHSA-53p3-c7vp-4mcc))

## [0.1.5] - 2026-03-25

### Changed
- Bumped thruster, solid_queue, nokogiri, rails, and bcrypt dependencies

## [0.1.4] - 2026-03-18

### Changed
- Bumped kamal, thruster, webmock, sqlite3, eth, brakeman, solid_queue, selenium-webdriver, web-console, trix, and actions/upload-artifact dependencies

## [0.1.3] - 2026-02-24

### Changed
- Pinned nokogiri >= 1.19.1 and rack >= 3.2.5 for security patches
- Updated actions/checkout from v5 to v6 in CI workflow

## [0.1.2] - 2026-02-24

### Added
- Production Docker Compose setup (`docker-compose.prod.yml`)
- Auto-trigger `HedgeSyncJob` on hedge creation for immediate sync

### Fixed
- Nil price crash on position show page during first-time setup (before prices sync)
- Asset precompilation with `SECRET_KEY_BASE_DUMMY` bypassing env var validation
- Recurring job schedule not loading in development environment

### Changed
- Dockerfile now includes `libsecp256k1-dev` and related build dependencies
- Enabled `assume_ssl` in production for SSL-terminating reverse proxy

## [0.1.1] - 2026-02-22

### Added
- Development job logs now broadcast to stdout via foreman

### Fixed
- Consistent dollar formatting with correct negative sign placement

### Changed
- Job queue (failed/pending/in_progress) now sorts most-recent-first

## [0.1.0] - 2026-02-21

### Added
- Fee tracking for hedge positions
- Hyperliquid subaccount architecture for same-asset short isolation
- Positions detail UI improvements
- Hedge UI improvements

### Fixed
- Pool PnL tracking
- Foreman env configuration
- Linting errors

### Changed
- CI improvements
- Hedge sync and rebalance improvements
- Removed inline sync-now from rebalance prompt

## [0.0.1] - 2026-02-21

- Initial release
