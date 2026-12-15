# 💰 پولینو | Poolino

**مدیریت هوشمند امور مالی، ساده‌تر از همیشه.**

![Version](https://img.shields.io/badge/Version-1.1.0-10b981?style=for-the-badge)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Web](https://img.shields.io/badge/Web-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![Offline](https://img.shields.io/badge/Offline-First-10b981?style=for-the-badge)

---

## 📖 درباره پولینو

پولینو یک اپلیکیشن فارسی، مدرن و کاربردی برای مدیریت امور مالی شخصی است که با استفاده از Flutter و زبان Dart توسعه داده شده است.

با پولینو می‌توانید درآمدها و هزینه‌های خود را مدیریت کنید، برای مخارج ماهانه بودجه تعیین کنید، حساب‌های مالی خود را کنترل کنید و با استفاده از گزارش‌ها و نمودارهای تحلیلی، تصمیم‌های مالی بهتری بگیرید.

پولینو با رویکرد Offline-First طراحی شده و برای مدیریت اطلاعات مالی به سرور خارجی وابسته نیست.

## ✨ امکانات

### 💳 مدیریت تراکنش‌ها

- ثبت درآمد و هزینه
- ویرایش و حذف تراکنش‌ها
- ثبت توضیحات برای هر تراکنش
- جست‌وجو و فیلتر پیشرفته
- دسته‌بندی درآمدها و هزینه‌ها
- ثبت تراکنش‌های تکرارشونده

### 🏦 مدیریت حساب‌های مالی

- ایجاد چندین حساب بانکی و کیف پول
- تعیین موجودی اولیه
- مدیریت موجودی حساب‌ها
- مشاهده مجموع دارایی‌ها
- مدیریت تراکنش‌های هر حساب

### 🎯 بودجه‌بندی

- تعیین بودجه ماهانه
- نمایش میزان مصرف بودجه
- محاسبه بودجه باقی‌مانده
- نمایش وضعیت عبور از سقف بودجه

### 📊 گزارش‌ها و تحلیل مالی

- نمودارهای دایره‌ای و ستونی
- گزارش درآمد و هزینه
- تحلیل هزینه‌ها بر اساس دسته‌بندی
- گزارش‌های ۷، ۳۰ و ۹۰ روزه
- محاسبه درآمد خالص
- بررسی الگوی مخارج

### 📅 تقویم فارسی

- پشتیبانی از تقویم شمسی
- انتخاب تاریخ شمسی تراکنش‌ها
- محاسبات مالی ماهانه بر اساس تقویم شمسی
- رابط کاربری فارسی و راست‌چین

### 💾 مدیریت اطلاعات

- ذخیره‌سازی محلی با SQLite
- پشتیبان‌گیری با فرمت JSON
- بازیابی اطلاعات
- خروجی Excel با فرمت XLSX
- خروجی CSV
- مهاجرت دیتابیس نسخه قبلی

### 🎨 طراحی و تجربه کاربری

- طراحی مدرن مبتنی بر Material Design 3
- تم روشن و تاریک
- پشتیبانی از تم سیستم
- رابط کاربری فارسی
- طراحی مناسب موبایل و وب

---

## 🛠 تکنولوژی‌های مورد استفاده

| Technology | Usage |
|---|---|
| Flutter | Cross-platform development |
| Dart | Programming language |
| SQLite | Local database |
| Shared Preferences | Application settings |
| FL Chart | Financial charts |
| Shamsi Date | Persian calendar |
| Persian DateTime Picker | Persian date picker |
| Excel | Spreadsheet export |
| File Picker | Backup file selection |
| File Saver | File export |
| Material Design 3 | UI / UX |
| Codemagic | CI/CD & Android builds |
| GitHub | Version control |

## 📱 پلتفرم‌های پشتیبانی‌شده

| Platform | Status |
|---|---|
| Android | ✅ Supported |
| Web | 🌐 Supported |
| iOS | ⏳ Planned |
| Windows | ⏳ Planned |

---

## 🚀 راه‌اندازی پروژه

### پیش‌نیازها

- Flutter SDK
- Dart SDK
- Android Studio یا VS Code
- Git

### نصب وابستگی‌ها

```bash
flutter pub get
```

### اجرای پروژه روی اندروید

```bash
flutter run
```

### اجرای نسخه وب

```bash
flutter run -d chrome
```

### ساخت نسخه Release اندروید

```bash
flutter build apk --release --split-per-abi
```

### ساخت نسخه وب

```bash
flutter build web --release
```

### تولید آیکون برنامه

```bash
dart run flutter_launcher_icons
```

---

## 📂 ساختار اصلی پروژه

```text
expensetracker/
├── android/
├── assets/
│   └── icon/
│       └── app_icon.png
├── lib/
│   └── main.dart
├── web/
├── pubspec.yaml
├── codemagic.yaml
└── README.md
```

## 📦 دانلود برنامه

برای دریافت نسخه‌های منتشرشده پولینو، به بخش **Releases** همین Repository مراجعه کنید.

نسخه‌های اندروید برای معماری‌های زیر قابل ساخت هستند:

- ARM64-v8a
- ARMv7
- x86_64

## 🔐 حریم خصوصی

اطلاعات مالی کاربران در فضای ذخیره‌سازی محلی برنامه نگهداری می‌شود.

- عدم نیاز به ایجاد حساب کاربری
- عدم نیاز به سرور برای عملیات اصلی مالی
- امکان پشتیبان‌گیری از اطلاعات توسط کاربر
- امکان مدیریت و حذف اطلاعات توسط کاربر

فایل‌های پشتیبان حاوی اطلاعات مالی هستند و باید در محل امن نگهداری شوند.

---

## 📝 تاریخچه نسخه‌ها

### Version 1.1.0

- بازطراحی رابط کاربری
- اضافه شدن مدیریت درآمد
- مدیریت حساب‌های مالی و کیف پول
- بودجه‌بندی ماهانه
- تقویم شمسی
- دسته‌بندی‌های قابل ویرایش
- گزارش‌های پیشرفته
- پشتیبان‌گیری و بازیابی
- خروجی Excel و CSV
- تراکنش‌های تکرارشونده
- ارتقای ساختار دیتابیس
- بهبود سازگاری کتابخانه‌ها

### Version 1.0.0

- انتشار نسخه اولیه
- ثبت و مدیریت هزینه‌ها
- دسته‌بندی هزینه‌ها
- گزارش‌های مالی اولیه
- ذخیره‌سازی محلی
- تم روشن و تاریک

---

## 🗺 نقشه راه توسعه

- [x] مدیریت هزینه‌ها
- [x] مدیریت درآمدها
- [x] تقویم شمسی
- [x] مدیریت حساب‌های مالی
- [x] بودجه‌بندی ماهانه
- [x] گزارش‌های تحلیلی
- [x] پشتیبان‌گیری و بازیابی
- [x] خروجی Excel و CSV
- [x] تراکنش‌های تکرارشونده
- [ ] قفل برنامه با رمز عبور
- [ ] احراز هویت با اثر انگشت
- [ ] اعلان و یادآوری ثبت هزینه
- [ ] همگام‌سازی اختیاری اطلاعات
- [ ] ویجت صفحه اصلی اندروید
- [ ] نسخه iOS
- [ ] نسخه Windows

## 🐛 گزارش مشکلات

در صورت مشاهده خطا یا داشتن پیشنهاد برای بهبود برنامه، از بخش Issues در GitHub استفاده کنید.

## 👨‍💻 توسعه‌دهنده

**Poolino Development**

Developed with Flutter & Dart.

---

**Poolino — Manage your money, build your future.**

💚 پولینو؛ امروز بهتر مدیریت کن، فردا بهتر زندگی کن.
