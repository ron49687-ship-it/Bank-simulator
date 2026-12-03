# SmartBank Simulator – Android APK (Capacitor + GitHub Actions)

## ফাইল স্ট্রাকচার
```
smartbank-apk/
├─ src/index.html                 ← পুরো গেম (একটি ফাইল)
├─ input.css                      ← Tailwind ইনপুট
├─ scripts/build-web.js           ← অফলাইনের জন্য HTML প্রস্তুত করে
├─ capacitor.config.json          ← অ্যাপের আইডি/নাম
├─ package.json
├─ .gitignore
└─ .github/workflows/android-apk.yml  ← APK বানানোর অটোমেশন
```

## ধাপে ধাপে (ফোন থেকেও করা যায়)
1. GitHub-এ নতুন repository খুলুন (যেমন `smartbank-sim`) — Public বা Private দুটোই চলবে।
2. এই জিপের সব ফাইল (লুকানো `.github` ফোল্ডারসহ) repository-র root-এ আপলোড করুন।
   - কম্পিউটারে: `git init && git add . && git commit -m "init" && git branch -M main && git remote add origin <repo-url> && git push -u origin main`
3. GitHub-এ **Actions** ট্যাবে যান → "Build Android APK" → পুশ করার সাথে সাথে নিজে চলবে
   (না চললে **Run workflow** চাপুন)। সময় লাগবে ৫–১০ মিনিট।
4. কাজ শেষে ওই run-এর নিচে **Artifacts → smartbank-debug-apk** ডাউনলোড করুন (জিপ)। জিপ খুললে `app-debug.apk`।
5. ফোনে APK ইনস্টল করুন: ফাইল ম্যানেজার থেকে ওপেন → "অজানা উৎস থেকে ইনস্টল" অনুমতি দিন → Install।

## নোট
- গেম পুরোপুরি অফলাইনে চলে (Tailwind CSS বিল্ডের সময়ই তৈরি হয়)। ফন্ট সিস্টেম ফন্ট ব্যবহার করে।
- গেমের সেভ ডেটা ফোনের WebView localStorage-এ থাকে; অ্যাপ আনইনস্টল করলে মুছে যাবে।
- গেম আপডেট করতে শুধু `src/index.html` বদলে commit/push করুন — নতুন APK নিজে তৈরি হবে।
- এটি debug APK (নিজের ফোনে ব্যবহারের জন্য)। Play Store-এ দিতে চাইলে signed release build লাগবে।
- অ্যাপের নাম/আইডি বদলাতে `capacitor.config.json` এডিট করুন।
