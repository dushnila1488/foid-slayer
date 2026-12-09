# Dino Runner — проект для сборки и перекомпиляции в APK

Игра полностью автономна (работает без интернета, все звуки и графика встроены в `www/index.html`).

## Структура
- `www/index.html` — код игры (меняйте его при доработке игры).
- `capacitor.config.json` — ID приложения (`com.example.dinorunner`) и название (`Dino Runner`).
- `package.json` — зависимости Capacitor и скрипты сборки.
- `.github/workflows/build-apk.yml` — автоматическая сборка APK в облаке через GitHub Actions (без установки Android Studio на ПК).

## Способ 1: Сборка на компьютере (Node.js + Android Studio / SDK)
1. Установите зависимости и создайте Android-проект (выполняется один раз):
   ```bash
   npm install
   npx cap add android
   ```
2. Соберите APK:
   - Через терминал (Linux / macOS):
     ```bash
     npm run apk:debug
     ```
   - Или откройте папку `android` в **Android Studio** (`npx cap open android`) и нажмите **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
   - Готовый файл появится в `android/app/build/outputs/apk/debug/app-debug.apk`.

## Как рекомпилировать APK после изменений в игре
1. Отредактируйте `www/index.html` (или замените его новой версией).
2. Синхронизируйте изменения и пересоберите APK:
   ```bash
   npx cap sync android
   cd android && ./gradlew assembleDebug
   ```
   (На Windows используйте `gradlew.bat assembleDebug`).

## Способ 2: Сборка APK в облаке без Android Studio (GitHub Actions)
1. Загрузите содержимое этой папки в репозиторий на GitHub.
2. Откройте вкладку **Actions -> Build Android APK -> Run workflow**.
3. Скачайте готовый `app-debug.apk` из раздела **Artifacts**.
