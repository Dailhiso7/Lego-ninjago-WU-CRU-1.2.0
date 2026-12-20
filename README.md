# LEGO Ninjago: WU-CRU 1.2.0
[English](#english) | [Русский](#русский)

---

## English

Patched build of **LEGO Ninjago: WU-CRU (v1.2.0, `com.lego.ninjago.wucru`)** packaged as a **single APK file** with no manual OBB extraction required and crash fixes for modern Android versions (up to Android 13).

> **Download:** go to [**Releases**](https://github.com/Dailhiso7/Lego-ninjago-WU-CRU-1.2.0/releases/latest) and download `WU-CRU_1.2.0_Fixed.apk`.

### What's Changed

#### 1. Single APK without separate OBB
- All 2,293 cache files (`main.93.com.lego.ninjago.wucru.obb`) are embedded directly into `assets/bin/Data/` inside the APK, preserving original compression methods and alignment (`4B` for resources, `4096B` for `.so` libraries).
- OBB loading is disabled in `assets/bin/Data/settings.xml` (`useObb=False`), so the game no longer tries to access the restricted `/Android/obb/` directory on Android 11–13.

#### 2. Android 6–13 Compatibility (32-bit `armeabi-v7a`)
- **Bypassed broken Unity 5.3.4f1 permissions dialog:** patched `com.unity3d.player.n` and added `unityplayer.SkipPermissionsDialog=true` — fixes the `FragmentTransaction.commit()` crash and black screen on startup on Android 13.
- **Updated `AndroidManifest.xml`:**
  - explicitly set `android:exported="true"` for `UnityPlayerActivity` and `android:exported="false"` for LEGO SDK activities;
  - added `android:extractNativeLibs="true"`, `android:largeHeap="true"`, `android:usesCleartextTraffic="true"`, and `<uses-library android:name="org.apache.http.legacy" android:required="false" />`;
  - restricted `WRITE_EXTERNAL_STORAGE` to `maxSdkVersion="18"` and removed unused `com.android.vending.CHECK_LICENSE`;
  - preserved `targetSdkVersion="24"` to keep internal Unity 5.3 engine calls (`libunity.so` / FMOD) working properly on Android 13.
- **APK Signature v1 + v2 + v3:** re-signed and verified with `ApkVerifier` and `aapt2` (works on both Android 5 and Android 11–13).

#### 3. Random Crash Fixes
- **Use-After-Free in `com.unity3d.player.UnityWebRequest`:** fixed a Unity 5.3.4f1 bug where `UnknownHostException` (offline or unreachable LEGO servers) did not return after `unknownHostCallback()`, firing duplicate JNI callbacks and causing random `SIGSEGV` crashes. Added timeouts and full exception handling in `UnityWebRequest` and `WWW`.
- **Disabled dead Flurry telemetry (`net.cape.CapeFlurryAnalytics`):** removed background threads, requests to defunct `flurry.com` servers, `TelephonyManager.getDeviceId()` calls (which throw `SecurityException` on Android 10+), and its conflicting `UncaughtExceptionHandler`.
- **Offline fallback for defunct LEGO ID backend (`EndpointConfigurator`, `LegoCookieHandler`, `LEGOIDCommLayer`):** disabled requests to `account2.lego.com` and unsafe `CookieSyncManager`/`CookieManager` calls, and added `null` checks to all `LEGOIDCancel*` methods.
- **Protected `org.fmod.FMODAudioDevice` audio thread:** wrapped `AudioTrack` calls in safe exception handling with buffer size validation — prevents crashes on virtual audio driver glitches (Android 5 VMs) and audio output/Bluetooth switches on Android 12–13.
- **Fixed `DisplayListener` leak in `com.unity3d.player.k`:** properly stores the listener reference so `unregisterDisplayListener` works on exit.

### System Requirements

- **Android:** 5.0 – 13.0 (`minSdk 16`, targeted for Android 5–13).
- **CPU Architecture:** device must support **32-bit applications (`armeabi-v7a`)**. On Android 14+ or 64-bit-only SoCs (e.g., Pixel 7+ or newer Snapdragons without 32-bit kernel support), 32-bit APKs cannot run at the OS/hardware level.

### Installation

1. Download `WU-CRU_1.2.0_Fixed.apk` from [**Releases**](https://github.com/Dailhiso7/Lego-ninjago-WU-CRU-1.2.0/releases/latest).
2. Install the APK as a regular app.

---

## Русский

Пропатченная сборка игры **LEGO Ninjago: WU-CRU (v1.2.0, `com.lego.ninjago.wucru`)** для установки **одним APK-файлом** без ручной распаковки OBB-кэша и с исправлением вылетов на современных версиях Android (до Android 13 включительно).

> **Скачать:** перейдите в раздел [**Releases**](https://github.com/Dailhiso7/Lego-ninjago-WU-CRU-1.2.0/releases/latest) и скачайте файл `WU-CRU_1.2.0_Fixed.apk`.

### Что изменено

#### 1. Один APK без отдельного OBB
- Все 2 293 файла кэша (`main.93.com.lego.ninjago.wucru.obb`) вшиты напрямую в `assets/bin/Data/` внутри APK с сохранением исходного сжатия и выравнивания (`4B` для ресурсов, `4096B` для `.so`).
- В `assets/bin/Data/settings.xml` отключена загрузка OBB (`useObb=False`), поэтому игра больше не обращается к ограниченной в Android 11–13 папке `/Android/obb/`.

#### 2. Совместимость с Android 6–13 (32-bit `armeabi-v7a`)
- **Обход сломанного диалога разрешений Unity 5.3.4f1:** пропатчен `com.unity3d.player.n` и добавлен флаг `unityplayer.SkipPermissionsDialog=true` — устраняет краш `FragmentTransaction.commit()` и чёрный экран при старте на Android 13.
- **Обновлён `AndroidManifest.xml`:**
  - явно заданы `android:exported="true"` для `UnityPlayerActivity` и `android:exported="false"` для активностей LEGO SDK;
  - добавлены `android:extractNativeLibs="true"`, `android:largeHeap="true"`, `android:usesCleartextTraffic="true"` и `<uses-library android:name="org.apache.http.legacy" android:required="false" />`;
  - разрешение `WRITE_EXTERNAL_STORAGE` ограничено `maxSdkVersion="18"`, удалено неиспользуемое `com.android.vending.CHECK_LICENSE`;
  - сохранён `targetSdkVersion="24"` для корректной работы внутренних вызовов движка Unity 5.3 (`libunity.so` / FMOD) на Android 13.
- **Подпись APK v1 + v2 + v3:** переподписано с проверкой `ApkVerifier` и `aapt2` (работает как на Android 5, так и на Android 11–13).

#### 3. Исправление случайных вылетов
- **Use-After-Free в `com.unity3d.player.UnityWebRequest`:** исправлен баг Unity 5.3.4f1, из-за которого при `UnknownHostException` (офлайн или недоступные серверы LEGO) выполнение не завершалось после `unknownHostCallback()`, вызывая повторные JNI-колбэки и случайный `SIGSEGV`. Добавлены таймауты и обработка всех исключений в `UnityWebRequest` и `WWW`.
- **Отключена мёртвая телеметрия Flurry (`net.cape.CapeFlurryAnalytics`):** убраны фоновые потоки, запросы к неработающим серверам `flurry.com`, вызов `TelephonyManager.getDeviceId()` (вызывающий `SecurityException` на Android 10+) и конфликтный `UncaughtExceptionHandler`.
- **Офлайн-режим для мёртвого бэкенда LEGO ID (`EndpointConfigurator`, `LegoCookieHandler`, `LEGOIDCommLayer`):** отключены запросы к `account2.lego.com` и небезопасные вызовы `CookieSyncManager`/`CookieManager`, добавлены проверки на `null` во все методы `LEGOIDCancel*`.
- **Защита аудиопотока `org.fmod.FMODAudioDevice`:** вызовы `AudioTrack` обёрнуты в безопасную обработку исключений с проверкой размера буфера — предотвращает вылеты при сбоях виртуального аудиодрайвера в ВМ Android 5 и переключении аудиовыхода/Bluetooth на Android 12–13.
- **Утечка `DisplayListener` в `com.unity3d.player.k`:** исправлено сохранение ссылки на слушатель дисплея для корректной отписки при закрытии.

### Системные требования

- **Android:** 5.0 – 13.0 (`minSdk 16`, проверено для Android 5–13).
- **Архитектура CPU:** устройство должно поддерживать **32-битные приложения (`armeabi-v7a`)**. На устройствах с Android 14+ или 64-bit-only процессорами (например, Pixel 7+ / новые Snapdragon без 32-bit ядра) запуск 32-битных APK невозможен на уровне системы.

### Установка

1. Скачайте `WU-CRU_1.2.0_Fixed.apk` из раздела [**Releases**](https://github.com/Dailhiso7/Lego-ninjago-WU-CRU-1.2.0/releases/latest).
2. Установите APK как обычное приложение.
