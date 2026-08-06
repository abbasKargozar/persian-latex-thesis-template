# قالب پایان‌نامه لاتک گارنت (Garnet) - دانشگاه تهران

قالب **گارنت (Garnet)**، مجموعه‌ای جامع از ابزارها، بسته‌ها و دستورات اختصاصی برای نگارش پایان‌نامه و رساله دکتری بر اساس شیوه‌نامه دانشگاه تهران [نسخه آبان 1403]است. این پروژه به عنوان یک ابزار قدرتمند ماژولار برای مدیریت حروف‌چینی (Typesetting) و تدوین نهایی متن در LaTeX طراحی شده است.

[![DOI](https://zenodo.org/badge/1324334750.svg)](https://doi.org/10.5281/zenodo.21812519)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
[![GitHub issues](https://img.shields.io/github/issues/abbasKargozar/persian-latex-thesis-template)](https://github.com/abbasKargozar/persian-latex-thesis-template/issues)

## 🖼 پیش‌نمایش (Preview)
برای اطلاعات بیشتر می‌توانید **[فایل دمو](Guide/Demo.pdf)** پروژه را دانلود و مشاهده کنید.
<br>
<img src="Guide/Preview/Persiancover.png" alt="صفحه عنوان">
<img src="Guide/Preview/Tableofcontent.png" alt="فهرست مطالب">
<img src="Guide/Preview/Tableofnn.png" alt="فهرست علائم">
<img src="Guide/Preview/Persianref.png" alt="مراجع فارسی">


## ✨ ویژگی‌های کلیدی
*   **ساختار کاملاً ماژولار:** مدیریت آسان پروژه با پوشه‌های مجزا برای فصل‌ها (`Chapter`)، صفحات ابتدایی/انتهایی (`FirstPages`, `EndPages`)، جداول و تصاویر.
*   **ساده‌سازی کدهای پیچیده:** دارای دستورات اختصاصی و الگوهای آماده برای فرمول‌ها، رسم نمودار و کادرهای رنگی (پشتیبانی از `mdframed`).
*   **پشتیبانی جامع:** شامل مراجع استاندارد، واژه‌نامه، نمایه، پیوست‌ها و جلدهای فارسی و انگلیسی.
*   **جداول و لیست‌های پیشرفته:** هماهنگی کامل با `longtable` (برای جداول طولانی) و بسته‌های `enumitem` و `paralist` (برای لیست‌های نشانه‌دار، شماره‌دار و درون‌متنی).

## 🚀 شروع سریع (Quick Start)
1. **پیش‌نیازها:** توزیع **TeX Live** و ویرایشگر **TeXstudio** را نصب کنید (امکان استفاده در Overleaf نیز با مسیردهی دستی فونت‌ها وجود دارد).
2. **تنظیمات کامپایلر:** در ویرایشگر خود، کامپایلر پیش‌فرض را روی **XeLaTeX** و ابزار کتابنامه را روی **Biber** تنظیم کنید.
3. **تکمیل اطلاعات:** مشخصات خود را در پوشه‌های `FirstPages` (فارسی) و `EndPages` (انگلیسی) وارد کنید.
4. **نگارش:** متن فصل‌ها را در فایل‌های آماده‌ی پوشه `Chapter` بنویسید (توصیه می‌شود جداول و تصاویر را با `\input` فراخوانی کنید).
5. **کامپایل:** فایل اصلی را از پوشه `Main` باز کرده و برای دریافت خروجی نهایی به ترتیب زیر اجرا کنید:
   `XeLaTeX` → `Biber` → `XeLaTeX` → `XeLaTeX`

*(نکته: در TeXstudio می‌توانید این مراحل را طبق تنظیمات معرفی‌شده در Handbook اجرا کنید. کامپایل باید همیشه روی فایل اصلی در پوشه `Main` انجام شود).*

## 📚 مستندات و راهنما
برای آموزش گام‌به‌گام شخصی‌سازی، رسم جداول، وارد کردن تصاویر، فرمول‌نویسی و خطایابی، لطفاً **[فایل جامع HandBook.pdf](Guide/HandBook.pdf)** (راهنمای قالب گارنت) را مطالعه کنید.

## 🤝 مشارکت و لایسنس
این پروژه تحت مجوز **CC BY-NC 4.0** منتشر شده است. اگر پیشنهادی برای بهبود دارید یا باگی مشاهده کردید، خوشحال می‌شوم از طریق [ایجاد Issue](https://github.com/abbasKargozar/persian-latex-thesis-template/issues) آن را با من در میان بگذارید.

## 📖 Citation
If you use Garnet in your thesis or research project, please cite:
```bibtex
@misc{garnet_template,
  author       = {Kargozar, Abbas},
  title        = {Persian LaTeX Thesis Template (Garnet)},
  year         = {2024},
  doi          = {10.5281/zenodo.21812519},
  url          = {https://doi.org/10.5281/zenodo.21812519}
}```

---
*کلیدواژه‌ها: پایان‌نامه، پایان‌نامه فارسی، قالب پایان‌نامه، دانشگاه تهران، قالب گارنت، لاتک، LaTeX، Garnet، XePersian، Biber، Thesis Template*

