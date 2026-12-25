SUBORNA AI - সম্পূর্ণ প্রজেক্ট

APK বানানোর সবচেয়ে সহজ উপায়:
1. GitHub-এ একটি নতুন private repository বানাও।
2. এই জিপ খুলে ভেতরের সব ফাইল ও ফোল্ডার repository-তে আপলোড করো।
   (.github ফোল্ডারটি অবশ্যই যেন থাকে।)
3. repository-র Actions ট্যাবে যাও। "Build SUBORNA APK" চলবে।
4. সফল হলে নিচের Artifacts থেকে suborna-debug-apk ডাউনলোড করো।
5. ফোনে APK ইনস্টল করতে "অজানা উৎস থেকে ইনস্টল" অনুমতি দাও।

Termux-এ নিজে বিল্ড করতে চাইলে:
- local.properties ফাইলে sdk.dir=... লেখো।
- gradle wrapper --gradle-version 8.9 চালাও।
- ./gradlew assembleDebug চালাও।

এই কোড কোনো Android ডিভাইসে বিল্ড বা পরীক্ষা করা হয়নি।
বিল্ড error হলে পুরো error মেসেজ নিয়ে সহায়তা নাও।
