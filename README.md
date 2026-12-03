# ব্যক্তিগত রিপোর্ট (Daily Report) — Native Android Project

একটি পূর্ণাঙ্গ অফলাইন, গোপনীয়তা-সুরক্ষিত **Kotlin + Jetpack Compose + Material 3 + Room + Android PdfDocument** অ্যান্ড্রয়েড অ্যাপ্লিকেশন।

## প্রধান বৈশিষ্ট্য
- **সম্পূর্ণ অফলাইন ও ব্যক্তিগত**: কোনো লগইন বা ইন্টারনেট সংযোগ ছাড়াই Room ডেটাবেস ও DataStore-এ সব তথ্য ডিভাইসে সংরক্ষিত থাকে।
- **দৈনিক কার্যক্রম এন্ট্রি (A–J)**: কুরআন তিলাওয়াত, হাদিস, ইসলামী সাহিত্য, জামাতে নামাজ (০–৫), যোগাযোগ, দাওয়াত, সভা/বৈঠক, সময়দান (দশমিক ঘণ্টা), সমাজসেবা ও আত্মবিচার (হ্যাঁ/না)।
- **গড় ও ৩০ দিনের বিশ্লেষণ**: মাসিক ক্যালেন্ডার দিন গড়, রিপোর্টকৃত দিনের গড় এবং সাম্প্রতিক ৩০ ক্যালেন্ডার দিনের চলমান গড়।
- **A4 বাংলা Unicode PDF রিপোর্ট**: Android `PdfDocument` + `StaticLayout` ব্যবহার করে ১ম পৃষ্ঠায় সারসংক্ষেপ, ২য় পৃষ্ঠা থেকে ১১ কলামের পুনরাবৃত্তি হেডারসহ দৈনিক টেবিল এবং শেষ পৃষ্ঠায় চার্ট ও মূল্যায়ন।
- **WhatsApp ও Sharesheet শেয়ারিং**: `FileProvider` ও `FLAG_GRANT_READ_URI_PERMISSION` সহ সরাসরি PDF ফাইল এবং সংক্ষিপ্ত টেক্সট সারাংশ শেয়ার।
- **JSON ব্যাকআপ ও পুনরুদ্ধার**: সম্পূর্ণ প্রোফাইল, মাসিক রিপোর্ট ও দৈনিক তথ্যের নিরাপদ ব্যাকআপ।

## Android Studio-তে চালু করার ধাপ
1. প্রজেক্ট ZIP ফাইলটি এক্সট্র্যাক্ট করে **Android Studio (Ladybug বা পরবর্তী)**-তে `Open` করুন।
2. (ঐচ্ছিক কিন্তু সুপারিশকৃত) PDF ও UI-তে নির্দিষ্ট ফন্ট এমবেড করতে Google Fonts থেকে `NotoSansBengali-Regular.ttf` এবং `NotoSansBengali-Bold.ttf` ডাউনলোড করে `app/src/main/assets/fonts/` ফোল্ডারে রাখুন (ফোল্ডারে না থাকলেও Android 8+ এর বিল্ট-ইন NotoSansBengali ফন্ট স্বয়ংক্রিয়ভাবে কাজ করবে)।
3. `app/build.gradle.kts`-এ `namespace` এবং `applicationId` আপনার নিজস্ব ডোমেইন অনুযায়ী আপডেট করুন।
4. **Build > Make Project** চালিয়ে সিঙ্ক ও বিল্ড যাচাই করুন।

## Google Play Store রিলিজ (.aab) তৈরি
1. Android Studio থেকে **Build > Generate Signed Bundle / APK > Android App Bundle** নির্বাচন করুন অথবা নতুন Keystore তৈরি করুন।
2. `keystore.properties.example` ফাইলটি কপি করে `keystore.properties` নাম দিন এবং আপনার কী-স্টোরের তথ্য বসান (কখনো `.jks` বা `keystore.properties` গিটে কমিট করবেন না)।
3. কমান্ড লাইন থেকে রিলিজ বান্ডেল তৈরি করতে:
   ```bash
   ./gradlew bundleRelease
   ```
   আউটপুট ফাইল: `app/build/outputs/bundle/release/app-release.aab`
