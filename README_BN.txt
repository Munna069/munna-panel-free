MUNNA PANEL — Android source project

এই ZIP-এ Android Studio project source আছে; সরাসরি install করার APK নেই। এই execution environment-এ Android SDK/Gradle build tools নেই, তাই APK compile হয়েছে বলে দাবি করা হচ্ছে না।

ফিচার:
- Password gate: Munna (local demo gate; production security নয়)
- Shizuku connection check ও permission request
- Android system folder picker (user-granted folder access)
- Free Fire MAX package detection
- Basic device/app memory and storage information
- Aim-practice guidance

নিরাপত্তা:
এই অ্যাপ Free Fire MAX-এর game data modify করে না, cheat inject করে না, Auto Headshot/ESP/Location hack দেয় না। Shizuku permission কেবল status/connection demonstration-এর জন্য; কোনো privileged shell command চালানো হয় না।

Build:
1. Android Studio-তে project folder open করুন।
2. Android SDK Platform 35 এবং JDK 17 install করুন।
3. Gradle sync সম্পন্ন হতে দিন (internet প্রয়োজন, dependencies download হবে)।
4. Build > Build Bundle(s) / APK(s) > Build APK(s)।
5. Debug APK: app/build/outputs/apk/debug/app-debug.apk

Package ID: com.devmoX.munNapanEl (lowercase normalized by Gradle to com.devmoX.munnapanel)
Minimum Android: 6.0; target SDK: 33 (Android 13-compatible)
