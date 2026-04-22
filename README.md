# راوي — Rawi

منصة عربية لكتابة ونشر الروايات بمساعدة الذكاء الاصطناعي.
مبنية بـ HTML + CSS + JavaScript فقط (بدون أي إطار عمل) للواجهة، وسيرفر Express صغير لخدمات الذكاء الاصطناعي.

## المميزات

- 📚 إدارة كاملة للروايات (إنشاء، تحرير، نشر، تصدير PDF)
- ✨ توليد فصل كامل (~٢٠٠٠ كلمة) بالذكاء الاصطناعي (Gemini)
- 🎨 توليد أغلفة وأفاتارات بالذكاء الاصطناعي من وصف نصي
- 💡 توليد أفكار للفصول والشخصيات
- 🛡 مشرف ذكي يحظر المحتوى الإباحي تلقائياً
- 👥 نظام متابعة (متابِعون / يتابع) مرئي للجميع
- 🔒 قفل التعديل — فقط صاحب الرواية يقدر يعدّل عليها
- 🌗 وضع ليلي / فاتح
- 🌍 RTL كامل ودعم العربية

## التشغيل المحلي

```bash
# 1. ثبّت الاعتماديات
pnpm install

# 2. أنشئ ملف .env
cp .env.example .env
# ثم افتح .env وضع مفتاح Gemini حقّك

# 3. ابنِ المشروع
pnpm --filter @workspace/rawi run build
pnpm --filter @workspace/api-server run build

# 4. شغّل السيرفر (يقدّم الواجهة + API على نفس البورت)
PORT=8080 node artifacts/api-server/dist/index.mjs
```

افتح بعدها: http://localhost:8080

## النشر على Render.com (مجاني)

1. ارفع المشروع إلى GitHub.
2. ادخل [render.com](https://render.com) وسجّل بحسابك في GitHub.
3. اضغط **New → Web Service** واختر مستودعك.
4. عبّئ الإعدادات:
   - **Build Command:**
     ```
     npm install -g pnpm && pnpm install && pnpm --filter @workspace/rawi run build && pnpm --filter @workspace/api-server run build
     ```
   - **Start Command:**
     ```
     node artifacts/api-server/dist/index.mjs
     ```
   - **Instance Type:** Free
5. أضف متغير بيئة:
   - **Key:** `GEMINI_API_KEY`
   - **Value:** مفتاحك من [Google AI Studio](https://aistudio.google.com/apikey)
6. اضغط **Create Web Service** وانتظر ٥ دقائق.

سيعطيك Render رابطاً مثل: `https://rawi.onrender.com`

## احصل على مفتاح Gemini مجاناً

1. ادخل: https://aistudio.google.com/apikey
2. سجّل دخولك بحساب Google.
3. اضغط **Create API Key**.
4. انسخ المفتاح وضعه في `GEMINI_API_KEY`.

## التقنيات

- **الواجهة:** HTML + CSS + JavaScript عادي (Vanilla)
- **السيرفر:** Express + TypeScript
- **الذكاء الاصطناعي:** Google Gemini (نص + صور)
- **التخزين:** localStorage (محلي بالمتصفح)
