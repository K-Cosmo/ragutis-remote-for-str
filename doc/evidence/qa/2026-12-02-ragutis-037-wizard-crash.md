# 0.3.7 wizard startup crash — 2026-12-02

## Observed baseline

Owner-provided crash log `ragutis-a56-crash.txt` shows two identical fatal main-thread crashes at 18:27:39 and 18:27:45 on 2026-12-02. Owner reports Galaxy A56, Android 17 / One UI 9.0. Relevant sanitized frames:

```text
Caused by: java.lang.NullPointerException: Attempt to invoke virtual method
'android.view.WindowInsetsController com.android.internal.policy.DecorView.getWindowInsetsController()' on a null object reference
at com.android.internal.policy.PhoneWindow.getInsetsController(PhoneWindow.java:4536)
at app.strremote.android.BoseSetupProbeActivity.buildUi(BoseSetupProbeActivity.kt:858)
at app.strremote.android.BoseSetupProbeActivity.onCreate(BoseSetupProbeActivity.kt:222)
```

Published application source `2bcdf023e67eb6f06a7d37f9add3a233711938c7`: getter precedes setContentView at 878. No raw log committed. Null receiver is inside framework getter; permissions are not implicated by this trace.

## Correction and evidence boundaries

Candidate based on main `e25044881d36c86d819cdcf2a0118e9652f8a1e6`: move unchanged bar styling block after existing root listener and setContentView; version 0.3.7/code18. No other Kotlin, resources, manifest, dependency or storage changes intended. See [issue #29](https://github.com/K-Cosmo/ragutis-remote-for-str/issues/29). Follow [Tests](../../TESTS.md) H01–H05 and [Release gates](../../RELEASE_GATES.md). Device verification and exact-head CI pending at creation. No release authorization or full hardware compatibility claim.

## Target-device debug QA — 2026-12-02

Owner confirmed the hotfix works on the Galaxy A56 and marked all nine UI checklist cases PASS: H01.1 wizard opens, H01.2 system bars, H02.1 cancel/reopen, H02.2 model choice, H02.3 forward/back, H02.4 return to Devices, H04.1 discovery, H04.2 room assignment and STR control, H04.3 regular Play install retained. 9 PASS / 0 FAIL / 0 N/A. Candidate instructed for build: `d3e753b045ae13a747bfc0b96479ae90087c942e`, playDebug 0.3.7/code18; separate local build/hash/installed-version transcript not supplied. Owner-provided `ragutis-a56-v0.3.7.txt` (14,214 bytes, 57 lines) contains only the original two production-package fatal events at 18:27:39 and 18:27:45, no fatal event for `app.strremote.android.poc`. This supports the scoped functional report, not independent log capture completeness or proof of exact installed binary. No raw log committed. H03 Pixel/legacy and H05 full provisioning/negative-path disposition remain open; no merge or publication approval implied.
