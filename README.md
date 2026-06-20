# Traefik + WhoAmi Load Balancer Example

استقرار سه عدد سرویس WhoAmi پشت یک reverse proxy / load balancer با استفاده از Traefik و Docker Compose.

## راه اندازی

### ۱. Clone کردن repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### ۲. راه‌اندازی سرویس ها

```bash
docker compose up -d
```

### ۳. بررسی وضعیت کانتینر ها

```bash
docker compose ps
```

### ۴. تست لود بالانسینگ

با ارسال چندین ریکوست باید Hostname های متفاوت مشاهده شود:

```bash
for i in 1 2 3 4 5 6; do curl -s http://localhost | grep "Hostname:"; done
```

خروجی مورد انتظار:

```
Hostname: whoami-1
Hostname: whoami-2
Hostname: whoami-3
Hostname: whoami-1
Hostname: whoami-2
Hostname: whoami-3
```

---

## CI/CD — GitHub Actions

پایپلاین موجود در `.github/workflows/deploy.yml` در زمان push اجرا می‌شود و مراحل راه اندازی را انجام می دهد و در انتها دستور تست را اجرا می کند.

---

## مانیتورینگ cAdvisor

سرویس cAdvisor در فایل compose اضافه شده و از آدرس `http://localhost:8081/metrics` برای مانیتورینگ سرویس ها قابل استفاده است.
