# Google Play Store Listing & Data Safety Guide

## App Identity
- **App Name (Bengali / Default):** ব্যক্তিগত রিপোর্ট
- **App Name (English):** Daily Report
- **Category:** Productivity
- **Tags:** Islamic Productivity, Daily Journal, Muhasabah, Habit Tracker, Bengali PDF Report
- **Target API:** Android 16 (API Level 36) | **Min SDK:** Android 8.0 (API 26)

## Short Description (Bengali — max 80 chars)
দৈনিক ইসলামী আমল, কার্যক্রম ও মাসিক বাংলা PDF রিপোর্ট তৈরির অফলাইন অ্যাপ।

## Short Description (English — max 80 chars)
Offline Islamic daily activity tracker with Bengali A4 monthly PDF reports.

## Full Description (Bengali)
**ব্যক্তিগত রিপোর্ট** একটি সম্পূর্ণ অফলাইন, নিরাপদ ও আধুনিক ইসলামী ব্যক্তিগত উন্নয়ন ও দৈনিক কার্যক্রম ট্র্যাকিং অ্যাপ।

প্রধান সুবিধাসমূহ:
• **দৈনিক আমল ও কার্যক্রম এন্ট্রি:** কুরআন তিলাওয়াত (আয়াত ও সূরা), হাদিস (সংখ্যা ও বিষয়), ইসলামী সাহিত্য (পৃষ্ঠা ও বই), জামাতে নামাজ (০–৫ ওয়াক্ত), যোগাযোগ, দাওয়াত, সভা/বৈঠক, সময়দান (ঘণ্টা), সমাজসেবা ও আত্মবিচার (হ্যাঁ/না)।
• **স্মার্ট ড্যাশবোর্ড ও গড় বিশ্লেষণ:** মাসিক মোট অগ্রগতি, মাসিক ক্যালেন্ডার দিন গড়, রিপোর্টকৃত দিনের গড় এবং সাম্প্রতিক ৩০ দিনের চলমান গড়।
• **A4 বাংলা PDF রিপোর্ট:** ১ম পৃষ্ঠায় সারসংক্ষেপ, ২য় পৃষ্ঠা থেকে দৈনিক বিস্তারিত টেবিল এবং শেষ পৃষ্ঠায় চার্ট ও মাসিক মূল্যায়ন।
• **হোয়াটসঅ্যাপ ও প্রিন্ট শেয়ারিং:** এক ট্যাপে PDF ডাউনলোড, প্রিন্ট এবং WhatsApp-এ শেয়ার।
• **সম্পূর্ণ গোপনীয়তা:** কোনো লগইন বা ইন্টারনেট ছাড়াই আপনার সব তথ্য শুধুমাত্র আপনার ফোনেই সংরক্ষিত থাকে। JSON ব্যাকআপ ও পুনরুদ্ধার সুবিধা।

## Google Play Data Safety Declaration Checklist
1. **Does your app collect or share any of the required user data types?** → **No** (All data stays locally on the user's device; the app has no backend server and does not request `INTERNET` permission).
2. **Is all user data encrypted in transit?** → Not applicable (no data transmitted off-device).
3. **Do you provide a way for users to request data deletion?** → Yes, users can delete individual records, clear a month, or wipe all app data inside **Settings**.
4. **Required Play Console Graphics:**
   - App Icon: `512 x 512 px` PNG (generated asset included in web workspace)
   - Feature Graphic: `1024 x 500 px` PNG/JPG (generated asset included in web workspace)
   - Phone Screenshots: At least 2–4 screenshots (Dashboard, Daily Entry, History Calendar, PDF Preview)
