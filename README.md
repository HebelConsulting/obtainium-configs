# Obtainium configurations

App configurations for [Obtainium](https://github.com/ImranR98/Obtainium).

## EcoFlow

- **Page:** https://hebelconsulting.github.io/obtainium-configs/#ecoflow — tap **Add to Obtainium**
- **App config:** [`ecoflow.json`](ecoflow.json)
- **Obtainium export profile:** [`ecoflow-obtainium.json`](ecoflow-obtainium.json) — import via **Settings → Import/Export → Obtainium Import**

The configuration tracks the APK offered on https://www.ecoflow.com/eu/app using Obtainium's **HTML** source (the `app-release.apk` link to EcoFlow's CDN). Package: `com.ecoflow`. The page gives no version for the APK, so Obtainium reads it from the APK itself (`6.19.3.30` at the time of writing), falling back to a partial-APK hash if that fails.

## SkyDemon

- **Page:** https://hebelconsulting.github.io/obtainium-configs/#skydemon — tap **Add to Obtainium**
- **App config:** [`skydemon.json`](skydemon.json)
- **Obtainium export profile:** [`skydemon-obtainium.json`](skydemon-obtainium.json) — import via **Settings → Import/Export → Obtainium Import**

The configuration tracks the newest APK offered on https://skydemon.aero/start/android using Obtainium's **HTML** source. Package: `aero.skydemon.skydemonandroid`.

The redirect fallback is https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/… for browsers that do not open the `obtainium://` scheme directly.
