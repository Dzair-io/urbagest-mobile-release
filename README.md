# Urbagest for Android

Official Android releases of the citizen app of **مؤسسة التسيير والتأثيث الحضري لبلدية سطيف** (EPIC Urbagest, Sétif). This repository only hosts the APK files.

<div dir="rtl">

## التحميل والتثبيت

1. افتح صفحة [الإصدارات](https://github.com/Dzair-io/urbagest-mobile-release/releases) من هاتفك وحمّل ملف `app-release.apk` من أحدث إصدار.
2. افتح الملف من إشعار التنزيل أو من مجلد «التنزيلات».
3. إذا طلب الهاتف ذلك، فعّل خيار «السماح من هذا المصدر».
4. اضغط «تثبيت»، ثم افتح التطبيق وأنشئ حسابك.

للتحديث، ثبّت الإصدار الجديد فوق القديم دون حذف التطبيق.

</div>

## What the app does

- Report an urban problem in Sétif with up to 3 photos and its location on the map.
- Follow each report's status until it is resolved, then rate the work.
- Use it in Arabic, French or English.

## Install

1. On your phone, open [Releases](https://github.com/Dzair-io/urbagest-mobile-release/releases) and download `app-release.apk` from the newest one.
2. Open the file, and allow installs from this source if Android asks.
3. To update, install the new version over the old one. Don't uninstall first.

Requires Android 7.0 or later. Install steps are also on [urbagestsetif.com/app](https://www.urbagestsetif.com/app).

## Versions

| Version | Date | Changes |
|---|---|---|
| [1.1.2](https://github.com/Dzair-io/urbagest-mobile-release/releases/tag/1.1.2) | 2026-12-31 | Says how long to wait when the complaint limit is reached. |
| [1.1.1](https://github.com/Dzair-io/urbagest-mobile-release/releases/tag/1.1.1) | 2026-12-31 | Maps now use OpenStreetMap, in light and dark themes. News button is easier to find on the home screen. |
| [1.1.0](https://github.com/Dzair-io/urbagest-mobile-release/releases/tag/1.1.0) | 2026-12-30 | News feed (announcements, activities, events, videos). Complaint types update without an app update. |
| [1.0.0](https://github.com/Dzair-io/urbagest-mobile-release/releases/tag/1.0.0) | 2026-10-19 | First release. |

## Check your download

Each release asset shows its SHA-256 on the Releases page. Compare it with your file:

```sh
shasum -a 256 app-release.apk
```

Only install the app from this repository or from [urbagestsetif.com](https://www.urbagestsetif.com). The application ID is `dz.setif.urbagest`.
