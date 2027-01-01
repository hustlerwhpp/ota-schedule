# WHPP Schedule — Android-приложение (OTA)

Android-обёртка (WebView) вокруг веб-приложения «Расписание занятий — WHPP» с собственной системой OTA-обновлений. Веб-версия живёт в репозитории rasp и на rasp.whpp.site.

## Как устроено
- app/src/main/java/site/whpp/schedule/MainActivity.kt — WebView + OTA: приложение читает update.json из этого репозитория, скачивает новый APK и устанавливает его через FileProvider
- app/src/main/assets/www/ — офлайн-копия веб-интерфейса (index.html, script.js, style.css)
- .github/workflows/build.yml — сборка APK через GitHub Actions
- update.json — манифест OTA-обновлений (актуально: versionCode 13, versionName 5.0, APK в Releases)

## Важно
app/release.jks — ключ подписи — закоммичен прямо в репозитории. Рекомендуется перенести его в GitHub Secrets и исключить из истории.
