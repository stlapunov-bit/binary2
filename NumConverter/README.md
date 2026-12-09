# Системы счисления — Android-проект

Приложение — это WebView, который открывает ваш converter-2.html (app/src/main/assets/index.html).
Весь функционал (конвертер систем счисления, IP/маска-калькулятор) работает без изменений и офлайн.

## Как получить APK
**Вариант A — Android Studio:** File → Open → папка проекта → Build → Build APK(s).
APK: app/build/outputs/apk/debug/app-debug.apk

**Вариант B — без установки ничего:** залейте папку в новый репозиторий GitHub →
вкладка Actions → Build APK → скачайте артефакт NumConverter-apk.

Чтобы изменить логику — правьте app/src/main/assets/index.html и пересоберите.
