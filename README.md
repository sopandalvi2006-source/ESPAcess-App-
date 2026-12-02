[README.md](https://github.com/user-attachments/files/35726699/README.md)
ESPAcess

Universal Android APK for accessing ESP8266 / ESP32 local web portals (`http://192.168.4.1`).

 Features
- **Direct ESP Access**: Opens `http://192.168.4.1` on launch with JavaScript, DOM storage, file upload (for OTA updates), and pull-to-refresh enabled.
- **Smart Wi-Fi Binding**: Automatically routes app traffic over the connected Wi-Fi network so `192.168.4.1` works even when mobile data is active.
- **Cleartext HTTP Enabled**: Preconfigured `network_security_config.xml` and `usesCleartextTraffic="true"` for local `192.168.4.1` HTTP servers on Android 6–15.
- **In-App Settings**:
  - Owner & Developer profile displaying **Ayush Dalvi**
  - Configurable target URL/IP (with one-tap reset to `192.168.4.1`)
  - Wi-Fi binding toggle, Cool / Battery Saver mode, JavaScript toggle, pinch-to-zoom, keep-screen-on, and desktop site mode
- **Thermal & Battery Optimization**:
  - Pauses WebView rendering and JavaScript timers (`onPause` / `pauseTimers`) when backgrounded or screen-off, and waives renderer priority when not visible
  - Cool / Battery Saver mode caps runaway `requestAnimationFrame` (~20 FPS) and sub-250ms `setInterval` polling loops
  - R8 code shrinking and resource shrinking enabled for a smaller, lower-RAM APK
- **Universal APK**: Pure Java (`minSdk 23`, `targetSdk 34`, no native ABI restrictions) compatible across `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`.

 Output APK
- `ESPAcess-universal.apk` (signed release APK)
