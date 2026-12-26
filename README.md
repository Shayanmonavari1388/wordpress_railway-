<div align="center">

# WordPress on Railway

**Ready-to-deploy official WordPress on Railway — MySQL, persistent volume, custom domain, no VPS.**


| WordPress | PHP | Database | Storage | License |
| --- | --- | --- | --- | --- |
| 7.2.0 (pinned) | 8.4 Apache | Railway MySQL | Persistent Volume at `/var/www/html` | MIT (WordPress itself is GPL) |

</div>



Ready-to-deploy **official WordPress** on [Railway](https://railway.app).

پروژه آماده برای اجرای **WordPress رسمی** روی Railway.

- Official image `wordpress:7.2.0-php8.4-apache` / Image رسمی
- Separate Railway **MySQL** / سرویس MySQL جداگانه
- **Persistent Volume** at `/var/www/html`
- Custom domain support / دامنه اختصاصی
- No VPS required / بدون نیاز به VPS
- Language is chosen during WordPress install wizard  
  زبان در صفحه نصب وردپرس انتخاب می‌شود


[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new)

> دکمه بالا داشبورد Railway را باز می‌کند. سپس **New Project → Deploy from GitHub repo** را انتخاب و همین Repository را وصل کنید؛ مراحل کامل MySQL، متغیرها و Volume در ادامه آمده است.
>
> The button opens Railway. Choose **New Project → Deploy from GitHub repo**, connect this repository, then follow the MySQL, variables, and volume steps below.

نسخه وردپرس در Dockerfile قفل شده است: `wordpress:7.2.0-php8.4-apache`. برای ارتقا، همین تگ را آگاهانه تغییر دهید و قبل از انتشار روی محیط آزمایشی بررسی کنید.

WordPress is pinned in the Dockerfile as `wordpress:7.2.0-php8.4-apache`. Change that tag deliberately when upgrading and test before production.

```
wordpress_railway-/
├── Dockerfile          # pinned wordpress:7.2.0-php8.4-apache + Apache MPM fix
├── .dockerignore
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

## Download

Clone this repository, or download the source ZIP from the green **Code** button:

```bash
git clone https://github.com/Shayanmonavari1388/wordpress_railway-.git
cd wordpress_railway-
```

There is nothing to install locally: the `Dockerfile` is deployed on Railway, as described in the English deploy steps below.

<div dir="rtl" lang="fa">

## دانلود

این مخزن را clone کنید یا ZIP سورس را از دکمه‌ی سبز **Code** بگیرید:

```bash
git clone https://github.com/Shayanmonavari1388/wordpress_railway-.git
cd wordpress_railway-
```

نصب محلی لازم نیست: فایل `Dockerfile` روی Railway مستقر می‌شود؛ مراحل در بخش فارسی ادامه آمده است.

</div>

---

## فارسی

### پیش‌نیازها

1. حساب [Railway](https://railway.app)
2. حساب [GitHub](https://github.com)
3. این Repository را روی GitHub قرار دهید

### مراحل Deploy

#### ۱. ساخت Project
- [Railway Dashboard](https://railway.app/dashboard) → **New Project** → **Empty Project**

#### ۲. اضافه کردن MySQL
- **+ New** → **Database** → **MySQL**
- نام سرویس را یادداشت کنید (معمولاً `MySQL`)

#### ۳. Deploy از GitHub
- **+ New** → **GitHub Repo** → این Repository را انتخاب کنید
- نام سرویس مثلاً `WordPress`

#### ۴. Environment Variables

سرویس WordPress → **Variables**:

| Variable | Value |
|----------|--------|
| `WORDPRESS_DB_HOST` | `${{MySQL.MYSQLHOST}}:${{MySQL.MYSQLPORT}}` |
| `WORDPRESS_DB_USER` | `${{MySQL.MYSQLUSER}}` |
| `WORDPRESS_DB_PASSWORD` | `${{MySQL.MYSQLPASSWORD}}` |
| `WORDPRESS_DB_NAME` | `${{MySQL.MYSQLDATABASE}}` |

اگر نام سرویس MySQL متفاوت است، `MySQL` را عوض کنید.

Raw Editor:

```
WORDPRESS_DB_HOST=${{MySQL.MYSQLHOST}}:${{MySQL.MYSQLPORT}}
WORDPRESS_DB_USER=${{MySQL.MYSQLUSER}}
WORDPRESS_DB_PASSWORD=${{MySQL.MYSQLPASSWORD}}
WORDPRESS_DB_NAME=${{MySQL.MYSQLDATABASE}}
```

#### ۵. Persistent Volume
- Settings → **Volumes**
- Mount Path: `/var/www/html`
- حداقل `1 GB`

#### ۶. Generate Domain
- Settings → **Networking** → **Generate Domain**

#### ۷. نصب وردپرس
دامنه را باز کنید → صفحه نصب → **زبان را انتخاب کنید** (فارسی یا انگلیسی) → نصب را کامل کنید.

#### ۸. دامنه اختصاصی (اختیاری)
- Custom Domain + CNAME در DNS → SSL خودکار

### نکات مهم

- MySQL داخل کانتینر WordPress نیست.
- Dockerfile خطای `More than one MPM loaded` را روی Railway رفع می‌کند.
- **Custom Start Command** را خالی بگذارید.
- اگر هنوز خطای MPM دیدید، این Start Command را بگذارید:

```
bash -c "a2dismod mpm_event mpm_worker 2>/dev/null || true; rm -f /etc/apache2/mods-enabled/mpm_event.* /etc/apache2/mods-enabled/mpm_worker.* 2>/dev/null || true; a2enmod mpm_prefork 2>/dev/null || true; exec docker-entrypoint.sh apache2-foreground"
```

---

## English

### Prerequisites

1. [Railway](https://railway.app) account
2. [GitHub](https://github.com) account
3. Push this repository to GitHub

### Deploy steps

#### 1. Create a Project
- [Railway Dashboard](https://railway.app/dashboard) → **New Project** → **Empty Project**

#### 2. Add MySQL
- **+ New** → **Database** → **MySQL**
- Note the service name (usually `MySQL`)

#### 3. Deploy from GitHub
- **+ New** → **GitHub Repo** → select this repository
- Name the service e.g. `WordPress`

#### 4. Environment Variables

WordPress service → **Variables**:

| Variable | Value |
|----------|--------|
| `WORDPRESS_DB_HOST` | `${{MySQL.MYSQLHOST}}:${{MySQL.MYSQLPORT}}` |
| `WORDPRESS_DB_USER` | `${{MySQL.MYSQLUSER}}` |
| `WORDPRESS_DB_PASSWORD` | `${{MySQL.MYSQLPASSWORD}}` |
| `WORDPRESS_DB_NAME` | `${{MySQL.MYSQLDATABASE}}` |

Replace `MySQL` if your database service has a different name.

Raw Editor:

```
WORDPRESS_DB_HOST=${{MySQL.MYSQLHOST}}:${{MySQL.MYSQLPORT}}
WORDPRESS_DB_USER=${{MySQL.MYSQLUSER}}
WORDPRESS_DB_PASSWORD=${{MySQL.MYSQLPASSWORD}}
WORDPRESS_DB_NAME=${{MySQL.MYSQLDATABASE}}
```

#### 5. Persistent Volume
- Settings → **Volumes**
- Mount Path: `/var/www/html`
- At least `1 GB`

#### 6. Generate Domain
- Settings → **Networking** → **Generate Domain**

#### 7. WordPress install
Open the URL → install wizard → **choose language** → finish setup.

#### 8. Custom domain (optional)
- Add Custom Domain + CNAME in DNS → SSL is automatic

### Important notes

- MySQL is not inside the WordPress container.
- The Dockerfile fixes Railway’s `AH00534: More than one MPM loaded` error.
- Keep **Custom Start Command** empty.
- If MPM error persists, set Start Command to:

```
bash -c "a2dismod mpm_event mpm_worker 2>/dev/null || true; rm -f /etc/apache2/mods-enabled/mpm_event.* /etc/apache2/mods-enabled/mpm_worker.* 2>/dev/null || true; a2enmod mpm_prefork 2>/dev/null || true; exec docker-entrypoint.sh apache2-foreground"
```

---

## Railway layout

```
Railway Project
├── WordPress Service
│   ├── Source: this GitHub Repo
│   ├── Volume → /var/www/html
│   └── Variables: WORDPRESS_DB_* → MySQL
└── MySQL Service
```

## Backup, update, and security

- **Backup:** export the MySQL database from Railway and copy the `/var/www/html` volume (uploads, themes, plugins) before any upgrade.
- **Update WordPress:** change the pinned tag in the `Dockerfile` deliberately, deploy to a test environment first, then production.
- **Secrets:** database credentials live only in Railway Variables (`${{MySQL.*}}` references); never commit real passwords to this repository.
- **Hardening:** use a strong WordPress admin password, keep plugins/themes updated, and remove unused plugins. See [`SECURITY.md`](SECURITY.md).

<div dir="rtl" lang="fa">

## پشتیبان‌گیری، به‌روزرسانی و امنیت

- **پشتیبان:** پیش از هر ارتقا، از دیتابیس MySQL خروجی بگیرید و از Volume مسیر `/var/www/html` کپی نگه دارید.
- **به‌روزرسانی:** تگ قفل‌شده در `Dockerfile` را آگاهانه تغییر دهید، اول روی محیط آزمایشی و بعد روی اصلی منتشر کنید.
- **رمزها:** اطلاعات دیتابیس فقط در Variables ریلیوی می‌مانند؛ رمز واقعی را هرگز در ریپو نگذارید.
- **سخت‌سازی:** رمز مدیر قوی، به‌روزرسانی افزونه و قالب و حذف افزونه‌های بلااستفاده؛ [`SECURITY.md`](SECURITY.md) را ببینید.

</div>

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Error establishing a database connection` | Check the four `WORDPRESS_DB_*` variables and that the MySQL service name in `${{MySQL.*}}` matches your service |
| `More than one MPM loaded` | Keep **Custom Start Command** empty; if it persists, use the start command in the notes above |
| Uploads disappear after redeploy | The Volume must be mounted at `/var/www/html`; without it the filesystem is ephemeral |
| Site loads but install wizard repeats | The volume or database was reset; restore from backup before reinstalling |

<div dir="rtl" align="right">

| مشکل | راه‌حل |
| --- | --- |
| خطای اتصال به دیتابیس | هر چهار متغیر `WORDPRESS_DB_*` و نام سرویس MySQL در ارجاع‌ها را بررسی کنید |
| خطای چند MPM | **Custom Start Command** را خالی بگذارید؛ اگر ماند، از دستور بخش نکات استفاده کنید |
| ناپدیدشدن آپلودها بعد از Deploy | Volume باید روی `/var/www/html` باشد؛ بدون آن فایل‌ها ماندگار نیستند |
| تکرار صفحه نصب | Volume یا دیتابیس بازنشانی شده است؛ پیش از نصب دوباره از پشتیبان برگردانید |

</div>

## Limitations

- Railway usage and pricing follow your Railway plan; this template does not include hosting.
- WordPress is pinned on purpose; security updates arrive when you bump the tag and redeploy.
- No release is published for this template; deploy from the `main` branch.

<div dir="rtl" lang="fa">

## محدودیت‌ها

- هزینه و سقف مصرف تابع پلن Railway شماست و این قالب شامل هاستینگ نیست.
- وردپرس عمداً قفل شده است؛ به‌روزرسانی امنیتی با تغییر تگ و Deploy دوباره می‌رسد.
- برای این قالب Release منتشر نشده است؛ از شاخه `main` Deploy کنید.

</div>

## Documentation

- [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [LICENSE](LICENSE)
- Author: **Shayan Monavari — Sh.M** · [shayanmonavari.ir](https://shayanmonavari.ir)

## License

MIT (see `LICENSE`). WordPress itself is GPL.
