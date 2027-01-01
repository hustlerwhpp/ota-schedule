# WHPP Schedule (Android)

Приложение «Расписание занятий — WHPP»: Android-обёртка (WebView) над веб-версией расписания, с поддержкой OTA-обновлений.

- Веб-версия: https://rasp.whpp.site
- Стек: Kotlin, Gradle, WebView; веб-контент лежит в app/src/main/assets/www
- OTA: update.json, сборка через GitHub Actions (.github/workflows/build.yml)
- Примечание: в репозитории лежит файл app/release.jks (подписной ключ) — его стоит убрать из репозитория и хранить локально или в секретах CI.
