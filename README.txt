Aassttiinn Photo Studio / استودیو عکس آستین
===========================================

FA
--
این پوشه یک وب‌اپ کامل است و به هیچ حسابی (Claude یا هر جای دیگر) وصل نیست.
همه‌ی پردازش روی گوشی یا کامپیوتر خود کاربر انجام می‌شود و عکس‌ها به هیچ سروری فرستاده نمی‌شوند.

راه‌اندازی:
1. کل محتوای این پوشه را (بدون تغییر نام فایل‌ها و پوشه‌ها) روی یک هاست با HTTPS بگذارید؛
   مثلاً یک زیرشاخه از سایت خود شرکت، مثل https://example.ir/studio/
   (یا هاست‌های رایگان مثل GitHub Pages، Netlify، Cloudflare Pages).
2. آدرس را روی آیفون در Safari باز کنید: Share ← Add to Home Screen.

نکته‌ها:
- با باز کردن مستقیم index.html از روی فایل (بدون هاست) کار نمی‌کند؛ حتماً باید از طریق https باز شود.
- بار اول که «جدا کردن خودکار» زده می‌شود، حدود ۴۵ مگابایت مدل دانلود می‌شود.
- تنظیمات دسته‌ها روی همان دستگاه ذخیره می‌شود؛ برای انتقال به دستگاه دیگر از «تنظیمات ← پشتیبان» استفاده کنید.

EN
--
This folder is a complete web app and is not tied to any account (Claude or otherwise).
All processing runs on the user's own phone or computer; photos are never uploaded anywhere.

Setup:
1. Upload everything in this folder, unchanged, to any static host served over HTTPS,
   e.g. a sub-folder of your company site such as https://example.com/studio/
   (or a free host such as GitHub Pages, Netlify or Cloudflare Pages).
2. On iPhone, open the address in Safari, then Share → Add to Home Screen.

Notes:
- Opening index.html straight from disk will not work; it must be served over https (or localhost).
- The first "Auto cut-out" downloads the ~45 MB model once.
- Category settings are saved on each device; use Settings → Backup to move them.

Third-party components: ONNX Runtime Web (MIT); IS-Net background-removal weights as packaged by
@imgly/background-removal-data (AGPL-3.0). This app's full source is the files in this folder.
