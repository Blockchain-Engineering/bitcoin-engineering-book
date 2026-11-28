# مهندسی بیت‌کوین

**از مبانی پروتکل تا پیاده‌سازی و توسعه**

جلد اول از مجموعهٔ «مهندسی بلاکچین»؛ یک مرجع فنی فارسی، آزاد و متن‌باز برای شناخت عمیق بیت‌کوین.

> وضعیت: در حال توسعه — ساختار اولیه و فهرست کتاب آماده شده‌اند؛ صفحه‌های درس هنوز محتوای نهایی ندارند.

## مطالعه

- فهرست کامل: [`src/SUMMARY.md`](src/SUMMARY.md)
- معماری و سیاست تحریریه: [`BOOK_ARCHITECTURE.md`](BOOK_ARCHITECTURE.md)
- راهنمای مشارکت: [`CONTRIBUTING.md`](CONTRIBUTING.md)

## ساخت محلی

نیازمند [mdBook](https://rust-lang.github.io/mdBook/):

```bash
mdbook --version
mdbook build
mdbook serve --open
```

خروجی در پوشهٔ `book/` ساخته می‌شود.

## انتشار در GitHub Pages

Workflow در `.github/workflows/deploy.yml` قرار دارد. در مخزن GitHub، از مسیر **Settings → Pages → Build and deployment → Source** گزینهٔ **GitHub Actions** را انتخاب کنید. پس از Push به شاخهٔ `main`، Workflow کتاب را می‌سازد و منتشر می‌کند.

## مجوزها

- متن آموزشی، توضیحات و آثار آموزشی غیرکدی: CC BY 4.0 — [`LICENSE`](LICENSE)
- فایل‌های کد و قطعه‌کدهای نمونه: MIT — [`LICENSE-CODE`](LICENSE-CODE)
- محتوای اشخاص ثالث تابع مجوز و شرایط اصلی خودش است.

## مشارکت

پیش از ارسال تغییرات، [`CONTRIBUTING.md`](CONTRIBUTING.md) و [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) را بخوانید.
