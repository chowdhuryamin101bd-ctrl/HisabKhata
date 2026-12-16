হিসাব খাতা Android প্রজেক্ট

এই ZIP-এ আপনার HTML অ্যাপকে Android WebView অ্যাপ হিসেবে চালানোর Android Studio প্রজেক্ট রাখা হয়েছে।

APK বানানোর নিয়ম:
১) কম্পিউটারে Android Studio ইনস্টল করুন।
২) Android Studio থেকে Open নির্বাচন করে এই ZIP Extract করা ফোল্ডার HisabKhataAndroid খুলুন।
৩) Gradle Sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন। প্রয়োজনে Android SDK 35 ইনস্টল করুন।
৪) Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
৫) APK তৈরি হলে Android Studio-তে 'locate' চাপুন। সাধারণত ফাইলটি থাকবে:
   app/build/outputs/apk/debug/app-debug.apk

গুরুত্বপূর্ণ:
- এই ZIP একটি Android Studio প্রজেক্ট; এটি নিজে APK ফাইল নয়।
- APK তৈরি করতে Android Studio/Gradle build পরিবেশ প্রয়োজন।
- অ্যাপের তথ্য WebView-এর লোকাল স্টোরেজে থাকে। অ্যাপের ডেটা মুছে ফেললে বা অ্যাপ আনইনস্টল করলে ডেটা হারাতে পারে। Settings-এর Backup থেকে নিয়মিত ব্যাকআপ রাখুন।
- WhatsApp/Messenger/SMS লিংক খুলতে সংশ্লিষ্ট অ্যাপ বা উপযুক্ত অ্যাপ থাকতে হবে।
- PDF/ছবি রিপোর্ট Android-এর Downloads ফোল্ডারে সেভ করার জন্য Android bridge যোগ করা হয়েছে।
