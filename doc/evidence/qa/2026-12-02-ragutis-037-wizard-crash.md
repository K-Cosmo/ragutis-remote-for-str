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
