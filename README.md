# 🤖 نظام الشات بوت الذكي للإدارات

نظام شات بوت متكامل مع لوحة تحكم Admin احترافية لإدارة المحادثات والسيناريوهات.

![Chatbot Admin System](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=flat-square&logo=tailwind-css)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)

## ✨ المميزات

### 🏢 إدارة الأقسام
- إضافة وتعديل وحذف الإدارات
- تخصيص أيقونة ولون لكل إدارة
- ربط السيناريوهات بالإدارات

### 📋 بناء السيناريوهات
- **ترقيم واضح** - كل سؤال له رقم تسلسلي
- **أنواع متعددة للأسئلة**:
  - أزرار اختيار
  - إدخال نص حر
  - رفع ملف/مرفق
- **تدفق منطقي** - السؤال يُطرح مرة واحدة ثم الانتقال للتالي
- **إجراء نهائي (Action)** في نهاية السيناريو

### 🔧 الإجراءات النهائية
- **ذكاء اصطناعي** - Gemini API
- **Webhook** - Make/Zapier
- **مرفقات** - طلب رفع ملف

### ⚙️ الإعدادات
- بيانات الشركة (الاسم + اللوجو)
- Gemini API Key
- رابط Webhook الافتراضي
- تخصيص المظهر واللون

### 📬 الشكاوى
- نظام استقبال الشكاوى
- ربط مع Webhook

### 👁️ معاينة الشات
- محاكاة حقيقية للشات بوت
- تجربة التدفق كاملاً قبل النشر

## 🚀 التشغيل

### متطلبات التشغيل
- Node.js 18+
- npm أو yarn

### التثبيت

```bash
# استنساخ المشروع
git clone https://github.com/YOUR_USERNAME/chatbot-admin-system.git

# الدخول للمجلد
cd chatbot-admin-system

# تثبيت الاعتماديات
npm install

# تشغيل السيرفر
npm run dev
```

افتح [http://localhost:3000](http://localhost:3000) في المتصفح.

## 📦 النشر على Vercel

1. ارفع المشروع على GitHub
2. اذهب إلى [vercel.com](https://vercel.com)
3. اضغط "New Project"
4. اختر المشروع من GitHub
5. اضغط "Deploy"

أو استخدم الزر:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/chatbot-admin-system)

## 🏗️ هيكل المشروع

```
chatbot-admin-system/
├── src/
│   └── app/
│       ├── globals.css      # الأنماط العامة
│       ├── layout.js        # Layout الرئيسي
│       └── page.js          # الصفحة الرئيسية
├── public/                  # الملفات الثابتة
├── package.json
├── tailwind.config.js
├── next.config.js
└── README.md
```

## 📝 الاستخدام

### إنشاء إدارة جديدة
1. اذهب إلى "الإدارات"
2. اضغط "إضافة إدارة"
3. أدخل اسم الإدارة واختر الأيقونة واللون

### إنشاء سيناريو
1. اذهب إلى "السيناريوهات"
2. اختر الإدارة
3. اضغط "سيناريو جديد"
4. أضف الأسئلة والخيارات
5. حدد الإجراء النهائي (AI / Webhook / مرفق)

### إعداد Gemini API
1. احصل على API Key من [Google AI Studio](https://makersuite.google.com/app/apikey)
2. اذهب إلى "الإعدادات" > "API Keys"
3. أدخل المفتاح وفعّل الذكاء الاصطناعي

### إعداد Webhook
1. أنشئ سيناريو في [Make.com](https://make.com) أو [Zapier](https://zapier.com)
2. انسخ رابط Webhook
3. أضفه في الإعدادات أو في السيناريو مباشرة

## 🔒 الأمان

- البيانات تُحفظ في localStorage (للتجربة)
- للإنتاج: استخدم قاعدة بيانات حقيقية
- احمِ API Keys في متغيرات البيئة

## 📄 الترخيص

MIT License

## 🤝 المساهمة

نرحب بمساهماتكم! افتح Issue أو Pull Request.

---

صُنع بـ ❤️ للمجتمع العربي
