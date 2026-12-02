# QA evidence

Store build logs, lint reports/summaries, relevant Logcat excerpts and concise real-device test records here. Evidence files must identify the source version/build and test date. Do not fabricate or backfill missing evidence.

## 0.3.7 P0 hotfix investigation

- [2026-12-02 wizard startup crash](2026-12-02-ragutis-037-wizard-crash.md) — sanitized crash evidence, published source diagnosis and scoped Galaxy A56 debug QA 9/9 PASS; remaining regression/CI gates open.

## Current 0.3.6 distribution evidence

- [2026-11-26 Play AAB and delivery](2026-11-26-ragutis-036-play-delivery.md) — local signed artifact checks PASS, automatic closed-test update and general functional acceptance reported; installed identity evidence open.
- [2026-11-25 public GitHub release](2026-11-25-ragutis-036-public-release-acceptance.md) — scoped public update PASS; owner subsequently confirmed snapshot saved.

## Historical 0.3.5 Play preparation

- [2026-11-03 signed AAB attached to first Play Console internal test release editor](2026-11-03-play-console-internal-release-editor.md) — uploaded and parsed as 0.3.5/code16, no rollout shown.

- [2026-11-03 signed Play AAB 0.3.5 — owner-reported PASS](2026-11-03-play-aab-upload-signing-qa.md) — local upload signature and SHA-256 verified, not uploaded.

- [2026-11-03 actual unsigned Play AAB bundletool manifest inspection — owner-reported PASS](2026-11-03-play-aab-bundletool-manifest-qa.md) — identity, version, SDK, nine permissions, activities, AAB SHA-256 and packed location maxSdk/networkConfig ALL PASS.

- [2026-11-03 unsigned Play AAB basic ZIP structure — owner-reported 4/4 PASS](2026-11-03-play-aab-zip-structure-qa.md) — packaged protobuf manifest and file SHA-256 subsequently PASS, see manifest QA.

- [2026-11-03 githubRelease/playRelease merged-manifest comparison — owner-reported PASS](2026-11-03-merged-release-manifest-qa.md) — packages, permissions, cleartext/backup and activities PASS; signed AAB subsequently PASS, Data safety still open.

- [2026-11-03 Play certificate enrollment — both owner-reported live PASS](2026-11-03-play-signing-acceptance.md) — PLAY-001 closed; AAB/release/upgrade QA remains OPEN.

- [2026-11-03 Ragutis 0.3.5 GitHub/Play flavor QA — both owner-reported PASS](2026-11-03-ragutis-0.3.5-flavor-device-qa.md) — exact source and CI, expected channel behavior/content/links, with signed and Play-delivered cases still OPEN.

- [2026-11-03 Ragutis 0.3.5/code16 owner-reported 6/6 debug-device QA PASS](2026-11-03-ragutis-0.3.5-debug-device-qa.md) — exact tested source, bilingual privacy links, native navigation, STR/regression and isolation from public 0.3.4. Production-signed candidate, Play upgrade and policy gates remain open.

## Current signed build and public release evidence

- [2026-11-03 Ragutis 0.3.4 signed build and 6/6 device smoke PASS](2026-11-03-ragutis-0.3.4-local-signed-build.md) — original-signer/source/SHA-256 and six-case QA reported by owner; **public GitHub v0.3.4 released, tag/asset digest independently verified**; future positive update notification untested.

## Current signed release evidence

- [2026-11-01 Ragutis 0.3.3 local signed APK + owner-reported 7/7 device smoke PASS](2026-11-01-ragutis-0.3.3-signed-qa.md) — **public GitHub v0.3.3 stable release; public tag/assets/digest verified after distinct owner approval**.
