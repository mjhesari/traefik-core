# Traefik Core — myserver branch

پراکسی مشترک برای `jvddr.ir` و `jamejaamshop.ir` در مخزن `myserver`.
برنامه‌ها در Compose ریشهٔ مخزن اجرا می‌شوند و labelهای مسیریابی همان‌جا قرار دارند.

## اجرا در myserver

از ریشهٔ checkout:

```bash
cp .env.example .env
# ACME_EMAIL را در .env وارد کنید.
./deploy-kit/bin/deploy-kit proxy config
./deploy-kit/bin/deploy-kit proxy up
./deploy-kit/bin/deploy-kit deploy myserver --build
```

برای اجرای مستقیم Compose از داخل این پوشه، فایل محیطی مشترک را صریح بدهید:

```bash
docker compose --env-file ../.env config -q
docker compose --env-file ../.env up -d
docker compose --env-file ../.env down
```

## تنظیمات این شاخه

- پروژهٔ Compose: `myserver-proxy`؛ نام کانتینر: `myserver-traefik`.
- ایمیج پیش‌فرض از `ghcr.io/traefik/traefik` دریافت می‌شود. `TRAEFIK_IMAGE_REPOSITORY` منبع را مشخص می‌کند و `TRAEFIK_VERSION` نسخه را؛ برای Docker Hub منبع را روی `docker.io/library/traefik` بگذارید.
- شبکهٔ مشترک: `myserver-proxy`؛ Traefik آن را می‌سازد و برنامه‌ها به‌صورت external مصرف می‌کنند.
- فقط کانتینرهای دارای `traefik.enable=true` در پروژهٔ Compose با نام `myserver` کشف می‌شوند.
- پورت‌های میزبان از `HTTP_PORT` و `HTTPS_PORT` خوانده می‌شوند؛ پیش‌فرض ۸۰ و ۴۴۳.
- HTTP به HTTPS هدایت می‌شود و resolver با نام `letsencrypt` گواهی‌ها را مدیریت می‌کند.
- `ACME_EMAIL` الزامی است؛ برای آزمون می‌توان `ACME_CA_SERVER` را روی staging گذاشت.
- داشبورد و API ناامن خاموش‌اند. Ping فقط برای healthcheck داخلی فعال است.
- گواهی‌ها در volume با نام `myserver-letsencrypt` ذخیره می‌شوند. `down` بدون `--volumes` آن‌ها را نگه می‌دارد.
- Middlewareهای `security-headers@file` و `compress@file` و TLS 1.3 از پوشهٔ `dynamic/` بارگذاری می‌شوند.

فایل `.env.example` این پوشه نمونهٔ تنظیمات خود پراکسی است؛ در استقرار مشترک از `.env.example` ریشهٔ `myserver` استفاده کنید. فایل قدیمی `letsencrypt/acme.json` روی میزبان در این شاخه mount نمی‌شود؛ اگر قبلاً استقرار مستقلی داشته‌اید، پیش از مهاجرت گواهی‌ها را به volume منتقل کنید.

منابع: [Docker provider](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/providers/docker/)، [شبکه‌های Compose](https://docs.docker.com/compose/how-tos/networking/).
