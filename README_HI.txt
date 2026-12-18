FF HOLOGRAM 3D — Android Studio project

क्या है:
- Character + Gun का original, stylized 3D hologram demo
- Drag से rotate, mouse wheel से zoom
- Character / Gun / Both modes
- Aim Practice: tap glowing targets and track your demo score
- 80% Headshot Goal is a decorative demo label only; it does not change Free Fire accuracy
- Neon cyan-purple look और full-screen landscape UI

महत्वपूर्ण:
यह Free Fire का official app नहीं है। इसमें Free Fire के copyrighted character/gun models शामिल नहीं हैं; यह एक original sci-fi demo model है।
यह visual app है — Free Fire game के अंदर कोई cheat, skin unlock, aim assist या game modification नहीं करता।

APK बनाने का तरीका:
1. ZIP extract करें।
2. Android Studio में extracted FF_HOLOGRAM_3D folder खोलें।
3. Android Studio को Gradle sync पूरा करने दें।
4. JDK 17 और Android SDK Platform 35 उपलब्ध रखें।
5. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
6. APK app/build/outputs/apk/debug/app-debug.apk में मिलेगा।

चलाने के लिए:
- App को पहली बार खोलते समय इंटरनेट चालू रखें, क्योंकि Three.js library CDN से लोड होती है।
- फोन में WebGL सपोर्ट होना चाहिए।

Cloud APK build (recommended for Android phones):
The Android Gradle Plugin's Android build tools are not reliably runnable directly in standard ARM64 Termux. This project includes a GitHub Actions workflow at .github/workflows/android.yml.
1. Upload the extracted project folder contents to a new GitHub repository (include the hidden .github folder).
2. Open the repository's Actions tab.
3. Select "Build FF HOLOGRAM 3D APK" and press "Run workflow" (or push to main).
4. Open the completed workflow run and download the artifact named FF-HOLOGRAM-3D-debug-apk.
This builds the APK on GitHub's Linux runner; Termux can be used to extract and manage the project.
