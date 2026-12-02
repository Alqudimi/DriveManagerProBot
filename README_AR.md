<div dir="rtl">

# DriveManagerProBot

[![CI](https://github.com/Alqudimi/DriveManagerProBot/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/DriveManagerProBot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/DriveManagerProBot/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/DriveManagerProBot?style=social)](https://github.com/Alqudimi/DriveManagerProBot/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/DriveManagerProBot)](https://github.com/Alqudimi/DriveManagerProBot/issues)

**بوت تيليجرام عربي لإدارة Google Drive Mount في Google Colab**

Arabic Telegram bot for managing Google Drive mounts in Google Colab

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

بوت Telegram عربي يدير ملفات Google Drive عبر واجهة Telegram — الوصول عبر Google Drive Mount داخل Colab بدون Google API Key أو Service Account.

**DriveManagerProBot** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **bots** وهو من نوع **bot**.

**التقنيات المستخدمة:** Python 3.10–3.13 · aiogram · Google Colab · Google Drive

## الميزات الرئيسية

- إدارة ملفات Google Drive عبر تيليجرام بالعربية
- يعمل عبر Drive Mount داخل Colab — بلا مفتاح API أو حساب خدمة
- حزمة بايثون قابلة للتثبيت مع اختبارات ومهام
- سكربتات ودفاتر Colab للتهيئة

## كيف يعمل

The bot runs beside a Colab runtime where Drive is mounted; Telegram commands map to filesystem operations on the mount, keeping auth inside your own Colab session.

## البدء السريع

### المتطلبات

- طرفية لينكس/ماك (bash)
- أدوات coreutils الأساسية

### التثبيت

```bash
pip install -e .
```

### الاستخدام

```bash
python -m drive_telegram_manager
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `src/` | Bot core (aiogram) |
| `tasks/` | Background tasks |
| `notebooks/` | Colab setup |
| `tests/` | Test suite |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
