# محاضر مغانم — منصة توثيق اجتماعات مجموعة مغانم الطبية

منصة ويب مؤسسية عربية (RTL) لإدارة وتوثيق الاجتماعات ومحاضرها، مع سير اعتماد متعدد المراحل، وتصدير PDF رسمي A4، ووكلاء ذكاء اصطناعي مدمجين يعملون محلياً.

## 🔗 الرابط المباشر
https://maghanim-minutes.netlify.app

## 🔐 بيانات الدخول
- **اسم المستخدم:** `admin`
- **كلمة المرور:** `admin`

## التقنيات
- React 19 + TypeScript + Vite 7 + Tailwind CSS 3.4 + shadcn/ui
- framer-motion · Recharts · cmdk · sonner · date-fns · @dnd-kit
- حفظ محلي: localStorage (مشفر) — بدون خادم خلفي
- تصدير PDF: عبر طباعة المتصفح (Print CSS بقالب A4 RTL رسمي)
- خطوط: Cairo / Tajawal / Amiri / IBM Plex Mono

## التشغيل محلياً
```bash
npm install
npm run dev      # وضع التطوير
npm run build    # بناء الإنتاج
npm run preview  # معاينة بناء الإنتاج
```

## النشر على Netlify (تلقائي)
المستودع مربوط بـ Netlify — كل تعديل على فرع `main` يُنشر تلقائياً.
