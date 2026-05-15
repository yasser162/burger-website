# 🍔 BEEFE BURGER — موقع ويب احترافي

> موقع React + Tailwind CSS كامل لمطعم BEEFE BURGER

---

## 🚀 تشغيل المشروع

```bash
# 1. تثبيت المكتبات
npm install

# 2. تشغيل خادم التطوير
npm run dev

# 3. فتح المتصفح على
http://localhost:3000

# 4. بناء للإنتاج
npm run build
```

---

## 📁 هيكل المجلدات

```
beefe-burger/
├── index.html                  ← صفحة HTML الرئيسية
├── vite.config.js              ← إعدادات Vite
├── tailwind.config.js          ← ألوان وإعدادات Tailwind
├── postcss.config.js
├── package.json
└── src/
    ├── main.jsx                ← نقطة الدخول
    ├── App.jsx                 ← التجميع الرئيسي
    ├── index.css               ← الأنماط العامة
    ├── data/
    │   └── menuData.js         ← ★ بيانات القائمة (عدّلها!)
    ├── assets/
    │   └── images/             ← ★ ضع صورك هنا
    └── components/
        ├── Navbar.jsx          ← شريط التنقل
        ├── Hero.jsx            ← الصفحة الرئيسية
        ├── MenuSection.jsx     ← قائمة الطعام
        ├── AboutSection.jsx    ← عن المطعم
        ├── ReviewsSection.jsx  ← آراء الزبائن
        ├── ContactSection.jsx  ← التواصل والخريطة
        ├── Footer.jsx          ← ذيل الصفحة
        └── WhatsAppButton.jsx  ← زر واتساب ثابت
```

---

## 🖼️ أين تضع الصور؟

ضع جميع صور المطعم في: `src/assets/images/`

### صور مقترحة:
| الملف                    | الاستخدام                    |
|--------------------------|------------------------------|
| `hero-burger.jpg`        | الصورة الكبيرة في الـ Hero   |
| `restaurant.jpg`         | صورة المطعم في قسم "عنّا"    |
| `beef-burger.jpg`        | صورة Beef Burger             |
| `double-burger.jpg`      | صورة Double Burger           |
| `crispy-burger.jpg`      | صورة Crispy Burger           |
| `supreme-burger.jpg`     | صورة Supreme Burger          |
| `sandwich-mix.jpg`       | صورة Sandwich Mix            |
| `fries.jpg`              | صورة البطاطس                 |

### كيف تستخدم الصور في القائمة؟
افتح `src/data/menuData.js` وأضف حقل `image` لكل منتج:
```js
{
  id: 1,
  name: 'BEEF BURGER',
  image: '/src/assets/images/beef-burger.jpg', // ← أضف هذا
  // ...
}
```
ثم في `MenuSection.jsx`، استبدل قسم الـ emoji بـ:
```jsx
<img src={item.image} alt={item.name}
     className="w-full h-full object-cover" />
```

---

## ✏️ التخصيص السريع

### تغيير معلومات التواصل
افتح `src/components/ContactSection.jsx` وعدّل:
```js
const CONTACT_INFO = {
  phone:    '0553072888',        // ← رقمك
  address:  'عنوانك هنا',
  mapQuery: 'اسم+مطعمك+المدينة', // ← للخريطة
};
```

### تغيير رقم واتساب
ابحث عن `213553072888` في كل الملفات واستبدله برقمك.

### تعديل القائمة
افتح `src/data/menuData.js` — كل الأسعار والأصناف هناك.

### تغيير الألوان
افتح `tailwind.config.js`:
```js
colors: {
  teal: { DEFAULT: '#0D9488', ... },  // ← اللون الرئيسي
  gold: { DEFAULT: '#D97706', ... },  // ← اللون الذهبي
}
```

---

## 🌐 النشر (Deployment)

### Vercel (مجاني وسريع):
```bash
npm install -g vercel
vercel --prod
```

### Netlify:
```bash
npm run build
# ارفع مجلد dist/ على netlify.com
```

---

## 🎨 الهوية البصرية
- **اللون الرئيسي:** Teal `#0D9488`
- **اللون الذهبي:** Gold `#D97706`
- **الخلفية:** Charcoal `#1C1917`
- **الخط:** Cairo (عربي)

---

*صُنع بـ ❤️ للجزائر — BEEFE BURGER*
