# آموزش چالش اول Angular: نبودن `@angular/service-worker`

> **جزوه مجاز برای مرور در جلسه آزمون | پاسخ همه تمرین‌ها کاملاً باز و قابل کپی است**
>
> موضوع: نصب و فعال‌سازی Angular Service Worker، `angular.json`، کش، تست آفلاین، به‌روزرسانی و خطایابی. مثال‌های اصلی برای Angular Standalone و Builder جدید نوشته شده‌اند؛ تنظیمات نسخه و Builder پروژه خود را بررسی کنید.

## ۱. صورت مسئله

پروژه‌ای Angular قرار است قابلیت PWA یا اجرای محدود در حالت آفلاین داشته باشد، اما پکیج `@angular/service-worker` در وابستگی‌ها وجود ندارد. باید تشخیص دهیم آیا واقعاً مشکل است، آن را درست نصب و پیکربندی کنیم و عملکردش را آزمایش کنیم.

**نکته کلیدی:** نبودن این پکیج در هر پروژه Angular خطا نیست. فقط زمانی مشکل است که برنامه به Service Worker رسمی Angular نیاز داشته باشد. ممکن است پروژه اصلاً آفلاین نباشد یا از Service Worker سفارشی استفاده کند.

## ۲. Service Worker چیست؟

Service Worker اسکریپتی است که مرورگر جدا از صفحه وب اجرا می‌کند. می‌تواند درخواست‌های تحت کنترل خود را رهگیری کند و با Cache Storage منابع ذخیره‌شده را ارائه دهد. به DOM دسترسی مستقیم ندارد و عمر اجرای آن با عمر تب یکی نیست؛ مرورگر می‌تواند آن را متوقف و دوباره راه‌اندازی کند.

### مثال کاربردی

در اپلیکیشن مدیریت کارها، پس از یک بازدید آنلاین، فایل‌های اصلی JavaScript، CSS و HTML می‌توانند کش شوند. در بازدید بعدی، در صورت قطع اینترنت، پوسته برنامه ممکن است باز شود. **این به معنای کارکرد آفلاین تمام APIها نیست.** داده‌های تازه، ارسال فرم و عملیات بانکی همچنان به طراحی جداگانه نیاز دارند.

### چه زمانی به درد می‌خورد؟

- بارگذاری منابع ثابت برنامه در حالت آفلاین؛
- کاهش دریافت مجدد فایل‌ها و مدیریت نسخه‌های برنامه؛
- کش کنترل‌شده بعضی APIهای عمومی GET؛
- فراهم‌کردن بخشی از تجربه PWA.

**هشدار امنیتی:** اطلاعات مالی، هویتی، توکن‌ها و پاسخ‌های حساس API را بدون تحلیل امنیتی و الزامات تازگی داده‌ها کش نکنید.

## ۳. اجزای مهم Angular Service Worker

| جزء | نقش |
|---|---|
| `@angular/service-worker` | وابستگی و APIهای Angular برای Service Worker |
| `package.json` | ثبت وابستگی |
| `angular.json` | تنظیمات Build مربوط به Service Worker |
| `app.config.ts` | ثبت Worker در برنامه Standalone |
| `ngsw-config.json` | تعریف منابع و سیاست‌های Cache |
| `ngsw-worker.js` | اسکریپت Worker در خروجی Build |
| `ngsw.json` | Manifest نسخه و منابع تولیدشده |
| `SwUpdate` | مشاهده و مدیریت به‌روزرسانی نسخه |

فایل‌های خروجی Worker را معمولاً دستی نمی‌نویسیم.

## ۴. تشخیص مشکل

ابتدا در ریشه پروژه اجرا کنید:

```cmd
npm ls @angular/service-worker
```

اگر ماژول نصب نشده و کد از `@angular/service-worker` استفاده کند، ممکن است خطای زیر رخ دهد:

```text
Cannot find module '@angular/service-worker'
```

اما حتی اگر نصب شده باشد، باید **ثبت Worker، تنظیمات Build، فایل کش و نحوه سروکردن خروجی** را جداگانه بررسی کنیم. موفقیت Build به‌تنهایی اثبات نمی‌کند که آفلاین درست کار می‌کند.

## ۵. نصب و راه‌اندازی استاندارد

برای افزودن امکانات PWA با Schematic رسمی:

```cmd
ng add @angular/pwa
```

این دستور، بسته به نسخه Angular و ساختار پروژه، وابستگی، تنظیمات Worker، فایل `ngsw-config.json` و فایل‌های مربوط به Web App Manifest را اضافه یا تنظیم می‌کند. قبل از اجرا بهتر است تغییرات پروژه در Git ثبت شده باشند.

اگر پروژه از قبل کاملاً پیکربندی شده و **فقط وابستگی** حذف شده باشد، می‌توان نسخه سازگار با Angular پروژه را نصب کرد:

```cmd
npm install @angular/service-worker
```

تفاوت مهم: `npm install` فقط وابستگی را نصب می‌کند؛ `ng add @angular/pwa` پیکربندی‌های لازم را هم انجام می‌دهد. نسخه‌های اصلی بسته‌های Angular باید با هم سازگار باشند.

## ۶. ثبت Worker در پروژه Standalone

نمونه در `app.config.ts`:

```typescript
import { ApplicationConfig, isDevMode } from '@angular/core';
import { provideServiceWorker } from '@angular/service-worker';

export const appConfig: ApplicationConfig = {
  providers: [
    provideServiceWorker('ngsw-worker.js', {
      enabled: !isDevMode(),
      registrationStrategy: 'registerWhenStable:30000'
    })
  ]
};
```

- `enabled`: در این نمونه در حالت Development غیرفعال است.
- `registrationStrategy`: ثبت Worker پس از پایدارشدن برنامه یا حداکثر پس از ۳۰ ثانیه.
- `ngsw-worker.js`: مسیر اسکریپت Worker که باید واقعاً توسط سرور ارائه شود.

**توجه:** این فقط ثبت Worker است. تنظیمات Build و تولید `ngsw.json` هم ضروری‌اند. در پروژه‌های NgModule روش ثبت متفاوت است؛ در هر دو حالت باید نسخه Angular و ساختار پروژه را ملاک قرار داد.

## ۷. کش فایل‌های برنامه با `assetGroups`

نمونه `ngsw-config.json`:

```json
{
  "$schema": "./node_modules/@angular/service-worker/config/schema.json",
  "index": "/index.html",
  "assetGroups": [
    {
      "name": "app",
      "installMode": "prefetch",
      "resources": {
        "files": [
          "/favicon.ico",
          "/index.html",
          "/*.css",
          "/*.js"
        ]
      }
    },
    {
      "name": "assets",
      "installMode": "lazy",
      "updateMode": "prefetch",
      "resources": {
        "files": [
          "/assets/**",
          "/*.(png|jpg|svg|webp|woff2)"
        ]
      }
    }
  ]
}
```

- `prefetch`: منابع هنگام نصب نسخه دریافت می‌شوند؛ مناسب پوسته اصلی برنامه.
- `lazy`: منابع هنگام درخواست دریافت و کش می‌شوند؛ مناسب منابع غیراصلی.
- `updateMode`: رفتار دریافت منابع هنگام انتشار نسخه جدید را مشخص می‌کند.

الگوهای مسیر باید با ساختار واقعی خروجی پروژه مطابقت داشته باشند.

## ۸. کش API با `dataGroups`

برای داده‌های **عمومی و غیرحساس** که استفاده از نسخه ذخیره‌شده آن‌ها مجاز است، نمونه زیر را در سطح اصلی `ngsw-config.json` کنار `assetGroups` اضافه کنید:

```json
"dataGroups": [
  {
    "name": "categories-api",
    "urls": [
      "https://api.example.com/api/categories"
    ],
    "cacheConfig": {
      "strategy": "freshness",
      "maxSize": 20,
      "maxAge": "1d",
      "timeout": "5s"
    }
  }
]
```

این قطعه به‌تنهایی یک فایل JSON کامل نیست.

| گزینه | معنی |
|---|---|
| `urls` | درخواست‌های هدف |
| `strategy: freshness` | تلاش برای پاسخ شبکه و امکان استفاده از کش در شرایط مناسب |
| `maxSize` | حداکثر تعداد ورودی‌های کش |
| `maxAge` | حداکثر عمر پاسخ کش‌شده |
| `timeout` | مهلت انتظار پاسخ شبکه پیش از استفاده از کش |

در Angular Service Worker، `dataGroups` برای کش پاسخ درخواست‌های GET/HEAD مناسب است؛ عملیات نوشتن مثل POST را به‌صورت خودکار آفلاین نمی‌کند. کش APIهای دارای احراز هویت و داده‌های حساس نیازمند طراحی امنیتی جداگانه است.

## ۹. آزمایش عملی

۱. Build تولید کنید:

```cmd
ng build --configuration production
```

۲. مسیر خروجی واقعی را بررسی کنید. در بعضی پروژه‌های جدید، فایل‌های قابل سرو در زیرپوشه `browser` قرار می‌گیرند.

۳. برای نمونه، اگر مسیر زیر وجود دارد، آن را با سرور استاتیک اجرا کنید:

```cmd
npx http-server -p 8080 -c-1 dist/PROJECT_NAME/browser
```

۴. `http://localhost:8080` را در Chrome باز کنید. Service Worker معمولاً به HTTPS نیاز دارد، اما `localhost` برای آزمایش مجاز است.

۵. در DevTools بخش **Application → Service Workers** را بررسی کنید. یک‌بار آنلاین برنامه را باز کنید و تا نصب/فعال‌شدن Worker صبر کنید.

۶. در تب Network حالت **Offline** را فعال و صفحه را Refresh کنید. اگر فایل‌های لازم کش شده باشند، پوسته برنامه باید قابل بارگذاری باشد.

۷. اگر کار نکرد، وضعیت Worker، فایل‌های `ngsw-worker.js` و `ngsw.json`، خطاهای Console، Scope و مسیرهای فایل را بررسی کنید. برای آزمایش نسخه جدید، مطمئن شوید Worker جدید فعال شده است.

## ۱۰. تفاوت HTTP Cache و Service Worker

| موضوع | HTTP Cache مرورگر | Service Worker |
|---|---|---|
| کنترل | عمدتاً هدرهای HTTP | منطق و سیاست‌های Worker |
| رهگیری درخواست | نه به شکل Worker | بله، برای درخواست‌های تحت کنترل |
| آفلاین | ممکن است بعضی منابع در دسترس بمانند | امکان طراحی رفتار آفلاین هدفمند |
| چرخه حیات | مدیریت داخلی مرورگر | نصب، فعال‌سازی و کنترل صفحات |

## ۱۱. مدیریت نسخه جدید با `SwUpdate`

Service Worker ممکن است نسخه قدیمی برنامه را تا زمان فعال‌شدن نسخه جدید نگه دارد. بهتر است هنگام آماده‌شدن نسخه جدید، به کاربر اطلاع دهیم و پس از تأیید او صفحه را Reload کنیم.

```typescript
import { Injectable, inject } from '@angular/core';
import { SwUpdate } from '@angular/service-worker';
import { filter } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UpdateService {
  private readonly swUpdate = inject(SwUpdate);

  constructor() {
    if (!this.swUpdate.isEnabled) return;

    this.swUpdate.versionUpdates
      .pipe(filter(event => event.type === 'VERSION_READY'))
      .subscribe(() => {
        if (window.confirm('نسخه جدید آماده است. صفحه بارگذاری مجدد شود؟')) {
          window.location.reload();
        }
      });
  }
}
```

این سرویس باید واقعاً در برنامه Instantiate شود؛ مثلاً در کامپوننت ریشه Inject شود. همچنین این مثال فقط **به رویداد آماده‌شدن نسخه** گوش می‌دهد؛ برای بررسی دوره‌ای باید `checkForUpdate()` را با زمان‌بندی مناسب اضافه کرد. فراخوانی بدون بررسی `activateUpdate()` و ادامه اجرای صفحه بدون Reload ممکن است به ناسازگاری منابع نسخه‌ها منجر شود.

---

# ۱۲. پنج سناریوی کدنویسی با راه‌حل آماده

## سؤال ۱ — آسان: خطای پیدا نشدن ماژول

**مسئله:** در `app.config.ts` از `provideServiceWorker` استفاده شده اما Build خطای `Cannot find module '@angular/service-worker'` می‌دهد.

**راه‌حل:**

```cmd
npm ls @angular/service-worker
ng add @angular/pwa
```

اگر پروژه قبلاً پیکربندی شده و فقط پکیج کم است، نسخه سازگار را با `npm install @angular/service-worker` نصب کنید. سپس Build را تکرار و تنظیمات ثبت را بررسی کنید.

**دلیل:** نبودن وابستگی مانع Resolve شدن Import می‌شود؛ نصب به‌تنهایی تضمین‌کننده فعال‌شدن Worker نیست.

## سؤال ۲ — آسان: Worker ثبت نمی‌شود

**مسئله:** پکیج نصب است ولی `providers: []` در `app.config.ts` وجود دارد و در Production هیچ Worker ثبت نشده است.

**راه‌حل:**

```typescript
import { ApplicationConfig, isDevMode } from '@angular/core';
import { provideServiceWorker } from '@angular/service-worker';

export const appConfig: ApplicationConfig = {
  providers: [
    provideServiceWorker('ngsw-worker.js', {
      enabled: !isDevMode(),
      registrationStrategy: 'registerWhenStable:30000'
    })
  ]
};
```

**دلیل:** Worker باید در برنامه ثبت شود و فایل‌های لازم نیز در خروجی Production تولید و سرو شوند. فقط ثبت Provider کافی نیست.

## سؤال ۳ — متوسط: صفحه آفلاین باز نمی‌شود

**مسئله:** `ngsw-config.json` دارای `"assetGroups": []` است. پس از نصب Worker و قطع اینترنت، Refresh شکست می‌خورد.

**راه‌حل:** گروه `app` را با `installMode: "prefetch"` و الگوهای `"/index.html"`, `"/*.js"`, `"/*.css"` تعریف کنید؛ برای تصاویر گروه `assets` با `installMode: "lazy"` قرار دهید. نمونه کامل در بخش ۷ آمده است.

**دلیل:** Worker بدون فهرست منابع لازم نمی‌تواند تضمین کند پوسته برنامه برای آفلاین ذخیره شود. پس از اصلاح، Build جدید بگیرید و فعال‌شدن نسخه جدید را بررسی کنید.

## سؤال ۴ — متوسط: API دسته‌بندی در آفلاین کار نمی‌کند

**مسئله:** سرویس زیر در حالت آنلاین کار می‌کند اما هنگام قطع اینترنت خطا می‌دهد:

```typescript
@Injectable({ providedIn: 'root' })
export class CategoryService {
  private readonly http = inject(HttpClient);

  getCategories() {
    return this.http.get('https://api.example.com/api/categories');
  }
}
```

**راه‌حل:** برای API عمومی GET، `dataGroups` با `strategy: "freshness"`, `maxAge`, `maxSize` و `timeout` تعریف کنید؛ نمونه کامل در بخش ۸ آمده است. ابتدا باید درخواست آنلاین موفق انجام شود تا پاسخ قابل استفاده در کش قرار بگیرد.

**دلیل:** کش فایل‌های JavaScript و CSS با کش پاسخ API متفاوت است. این روش برای داده‌های حساس یا عملیات POST راهکار عمومی نیست.

## سؤال ۵ — سخت: کاربران نسخه قدیمی را می‌بینند

**مسئله:** توسعه‌دهنده در Constructor بدون بررسی وضعیت نسخه جدید `swUpdate.activateUpdate()` را فراخوانی می‌کند.

**راه‌حل:** به `versionUpdates` گوش دهید، رویداد `VERSION_READY` را تشخیص دهید، از کاربر تأیید بگیرید و سپس `window.location.reload()` کنید؛ نمونه کد کامل در بخش ۱۱ آمده است. سرویس باید در برنامه Inject شود. برای بررسی دوره‌ای از `checkForUpdate()` استفاده کنید.

**دلیل:** فعال‌سازی دستی بدون Reload کامل می‌تواند فایل‌های نسخه‌های متفاوت را ترکیب کند. Reload بعد از آماده‌شدن نسخه جدید معمولاً راه امن‌تری است.

---

## ۱۳. نمونه سؤال مفهومی کوتاه آزمون

**سؤال:** پروژه Angular باید PWA باشد، اما `@angular/service-worker` نصب نیست. چه می‌کنید؟

**پاسخ نمونه:** ابتدا نیازمندی PWA و نبودن وابستگی را بررسی می‌کنم. سپس با `ng add @angular/pwa` یا نصب نسخه سازگار، وابستگی و پیکربندی لازم را فراهم می‌کنم. ثبت Worker در برنامه، تنظیمات Build و `ngsw-config.json` را کنترل می‌کنم. در پایان Production Build می‌گیرم، آن را با یک سرور محلی اجرا می‌کنم و در DevTools ثبت Worker و عملکرد منابع کش‌شده را در حالت Offline آزمایش می‌کنم. برای APIها سیاست کش و ملاحظات امنیتی را جداگانه بررسی می‌کنم.

## ۱۴. چک‌لیست نهایی

- [ ] آیا پروژه واقعاً به PWA یا Service Worker رسمی Angular نیاز دارد؟
- [ ] آیا نسخه `@angular/service-worker` با Angular سازگار است؟
- [ ] آیا Worker در برنامه ثبت می‌شود؟
- [ ] آیا تنظیمات Build فایل‌های Service Worker را تولید می‌کند؟
- [ ] آیا `ngsw-config.json` شامل `assetGroups` مناسب است؟
- [ ] آیا APIهای مجاز نیازمند `dataGroups` هستند؟
- [ ] آیا داده‌های حساس از کش نامناسب محافظت شده‌اند؟
- [ ] آیا Production Build روی HTTPS یا localhost سرو می‌شود؟
- [ ] آیا Worker در DevTools ثبت و فعال است؟
- [ ] آیا آزمایش Offline و به‌روزرسانی نسخه انجام شده است؟

**منابع برای مطالعه بیشتر:** [Angular Service Workers](https://angular.dev/ecosystem/service-workers) · [Angular Service Worker Configuration](https://angular.dev/ecosystem/service-workers/config) · [SwUpdate API](https://angular.dev/api/service-worker/SwUpdate)

---

## ۱۵. پنج تمرین کاملاً عملی با کد پاسخ (از آسان تا سخت)

> این بخش مخصوص **کدنویسی** است: هر سؤال یک فایل یا قابلیت ناقص دارد و پاسخ، کد قابل اجرا یا تغییرات مشخص فایل‌هاست؛ نه سؤال و جواب تشریحی. فرض: پروژه Angular با معماری Standalone است و پکیج‌های Angular هم‌نسخه‌اند. برای سؤال‌های ۲ تا ۵، PWA با `ng add @angular/pwa` فعال شده است.

### تمرین ۱ — آسان: رفع Import شکسته

**فایل:** `src/app/app.config.ts` — کد ناقص:

```ts
import { ApplicationConfig } from '@angular/core';
import { provideServiceWorker } from '@angular/service-worker';

export const appConfig: ApplicationConfig = {
  providers: [provideServiceWorker('ngsw-worker.js')]
};
```

**صورت مسئله عملی:** پروژه‌ای که `@angular/service-worker` ندارد را به نحوی اصلاح کن که Import و Build کار کنند و Worker در حالت Development ثبت نشود.


**پاسخ کامل و کد آماده:**

```cmd
ng add @angular/pwa
```

پس از بررسی تغییرات خودکار CLI، تنظیم ثبت را به شکل زیر نگه دار یا اصلاح کن (Provider تکراری نساز):

```ts
import { ApplicationConfig, isDevMode } from '@angular/core';
import { provideServiceWorker } from '@angular/service-worker';

export const appConfig: ApplicationConfig = {
  providers: [
    provideServiceWorker('ngsw-worker.js', {
      enabled: !isDevMode(),
      registrationStrategy: 'registerWhenStable:30000'
    })
  ]
};
```



### تمرین ۲ — آسان رو به متوسط: اصلاح پیکربندی کش فایل‌های برنامه

**فایل:** `ngsw-config.json` — فرض کن مقدار `assetGroups` خالی است:

```json
{
  "$schema": "./node_modules/@angular/service-worker/config/schema.json",
  "index": "/index.html",
  "assetGroups": []
}
```

**صورت مسئله عملی:** فایل‌های اصلی برنامه را هنگام نصب Worker از قبل Cache کن و تصاویر را فقط هنگام نیاز Cache کن.


**پاسخ کامل و کد آماده:**

```json
{
  "$schema": "./node_modules/@angular/service-worker/config/schema.json",
  "index": "/index.html",
  "assetGroups": [
    {
      "name": "app",
      "installMode": "prefetch",
      "resources": {
        "files": ["/favicon.ico", "/index.html", "/*.css", "/*.js"]
      }
    },
    {
      "name": "images",
      "installMode": "lazy",
      "updateMode": "prefetch",
      "resources": {
        "files": ["/assets/**", "/*.(png|jpg|jpeg|svg|webp)"]
      }
    }
  ]
}
```



### تمرین ۳ — متوسط: کش آفلاین یک API عمومی

**فایل:** `ngsw-config.json` — پروژه `assetGroups` معتبر دارد ولی `dataGroups` ندارد.

**صورت مسئله عملی:** پاسخ GET آدرس `https://api.example.com/api/categories` را با اولویت شبکه Cache کن؛ حداکثر ۳۰ پاسخ، عمر ۱۲ ساعت و Timeout شبکه ۳ ثانیه باشد. **تنظیمات موجود `assetGroups` را حفظ کن.**


**پاسخ کامل و کد آماده:**

در سطح اصلی JSON، کنار `assetGroups` موجود اضافه کن:

```json
"dataGroups": [
  {
    "name": "public-categories",
    "urls": ["https://api.example.com/api/categories"],
    "cacheConfig": {
      "strategy": "freshness",
      "maxSize": 30,
      "maxAge": "12h",
      "timeout": "3s"
    }
  }
]
```

`api.example.com` آدرس نمونه است؛ برای تست واقعی آن را با API عمومی در دسترس جایگزین کن و ابتدا یک پاسخ موفق آنلاین دریافت کن.



### تمرین ۴ — متوسط رو به سخت: ساخت نشانگر آنلاین/آفلاین

**صورت مسئله عملی:** یک کامپوننت Standalone بساز که وضعیت اتصال مرورگر را نمایش دهد، به رویدادهای `online` و `offline` واکنش نشان دهد و هنگام نابودی کامپوننت Listenerها را آزاد کند. این قابلیت مستقل از ثبت Service Worker است و برای رابط کاربری PWA مفید است.


**پاسخ کامل و کد آماده:**

**فایل:** `src/app/connection-status.component.ts`

```ts
import { Component, OnDestroy, signal } from '@angular/core';

@Component({
  selector: 'app-connection-status',
  standalone: true,
  template: `
    <p role="status" aria-live="polite">
      {{ online() ? 'آنلاین' : 'آفلاین' }}
    </p>
  `
})
export class ConnectionStatusComponent implements OnDestroy {
  readonly online = signal(navigator.onLine);

  private readonly onOnline = () => this.online.set(true);
  private readonly onOffline = () => this.online.set(false);

  constructor() {
    window.addEventListener('online', this.onOnline);
    window.addEventListener('offline', this.onOffline);
  }

  ngOnDestroy(): void {
    window.removeEventListener('online', this.onOnline);
    window.removeEventListener('offline', this.onOffline);
  }
}
```

در کامپوننت ریشه، `ConnectionStatusComponent` را در `imports` قرار بده و `<app-connection-status />` را در Template استفاده کن. مقدار `navigator.onLine` فقط وضعیت تخمینی اتصال است و دسترس‌پذیری واقعی API را تضمین نمی‌کند. این نمونه برای اجرای مرورگری (بدون SSR) است.



### تمرین ۵ — سخت: اعلان نسخه جدید و Refresh امن

**فایل:** `src/app/update-notifier.service.ts`

**صورت مسئله عملی:** سرویسی بساز که به `VERSION_READY` گوش دهد، فقط در صورت فعال‌بودن Angular Service Worker کار کند، برای Reload از کاربر تأیید بگیرد و Subscription را هنگام نابودی سرویس آزاد کند. آن را در کامپوننت اصلی فعال کن.


**پاسخ کامل و کد آماده:**

**فایل:** `src/app/update-notifier.service.ts`

```ts
import { DestroyRef, Injectable, inject } from '@angular/core';
import { SwUpdate } from '@angular/service-worker';
import { filter } from 'rxjs';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Injectable({ providedIn: 'root' })
export class UpdateNotifierService {
  private readonly swUpdate = inject(SwUpdate);
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    if (!this.swUpdate.isEnabled) return;

    this.swUpdate.versionUpdates.pipe(
      filter(event => event.type === 'VERSION_READY'),
      takeUntilDestroyed(this.destroyRef)
    ).subscribe(() => {
      if (window.confirm('نسخه جدید آماده است. صفحه بارگذاری مجدد شود؟')) {
        window.location.reload();
      }
    });
  }
}
```

**بخشی از کامپوننت اصلی** (در کلاس کامپوننت ریشه):

```ts
private readonly updateNotifier = inject(UpdateNotifierService);
```

و Import لازم:

```ts
import { UpdateNotifierService } from './update-notifier.service';
```

از `activateUpdate()` بدون Reload کامل استفاده نکن؛ این تمرین به محض آماده‌شدن نسخه جدید، پیشنهاد Reload می‌دهد. برای پیدا کردن دوره‌ای نسخه‌های جدید، باید جداگانه `checkForUpdate()` را زمان‌بندی کنی.



### روش بررسی صحت کدها

- `ng build --configuration production` بدون خطای پیکربندی انجام شود.
- فایل‌های `ngsw-worker.js` و `ngsw.json` در خروجی مناسب Build موجود باشند.
- برنامه را از یک سرور HTTP روی `localhost` یا HTTPS اجرا کنی، نه با بازکردن مستقیم `index.html`.
- وضعیت Worker در **Chrome DevTools → Application → Service Workers** قابل مشاهده باشد.
- برای آزمون Offline، ابتدا آنلاین صفحه را باز کن و اجازه بده Worker فعال شود؛ سپس Offline و Refresh را آزمایش کن.
- در تمرین ۵، برای تست به‌روزرسانی، دو Production Build با محتوای متفاوت منتشر کن و در مرورگر به رویداد نسخه جدید توجه کن.


---

# ۱۶. راهنمای سریع مخصوص جلسه آزمون: تشخیص Builder و نسخه Angular

ابتدا این سه دستور را در ریشه پروژه اجرا کن:

```cmd
ng version
npm ls @angular/core @angular/service-worker
ng build --configuration production
```

در `angular.json` مقدار `projects.<project>.architect.build.builder` یا `projects.<project>.targets.build.builder` را پیدا کن. شکل مسیر `architect` و `targets` ممکن است فرق کند.

| Builder | تنظیم رایج فعال‌سازی Service Worker | نکته |
|---|---|---|
| `@angular/build:application` | `"serviceWorker": "ngsw-config.json"` | Builder جدید؛ مقدار مسیر فایل پیکربندی است |
| `@angular-devkit/build-angular:application` | `"serviceWorker": "ngsw-config.json"` | Builder application در پروژه‌های دیگر |
| `@angular-devkit/build-angular:browser` | `"serviceWorker": true` و `"ngswConfigPath": "ngsw-config.json"` | الگوی Builder قدیمی؛ قبل از تغییر Schema نسخه را بررسی کن |

**اشتباه پرتکرار:** کپی کردن `serviceWorker: true` از پروژه قدیمی در Builder جدیدی که مسیر فایل انتظار دارد. همیشه Schema همان Builder نصب‌شده ملاک است.

## ۱۶.۱ کد ناقص و اصلاح‌شده `angular.json`

**کد مشکل‌دار** (فقط قسمت مرتبط، نه کل فایل):

```json
"build": {
  "builder": "@angular/build:application",
  "options": {
    "browser": "src/main.ts",
    "tsConfig": "tsconfig.app.json",
    "assets": [{ "glob": "**/*", "input": "public" }],
    "styles": ["src/styles.scss"]
  },
  "configurations": {
    "production": {
      "optimization": true,
      "outputHashing": "all"
    }
  },
  "defaultConfiguration": "production"
}
```

**اصلاح** (در همان `production`، بدون حذف گزینه‌های دیگر):

```json
"production": {
  "optimization": true,
  "outputHashing": "all",
  "serviceWorker": "ngsw-config.json"
}
```

در برخی پروژه‌ها `serviceWorker` در `build.options` قرار دارد. اگر قصد فعال‌سازی فقط برای Production را داری، محل تنظیم را با دقت انتخاب کن و از تعریف‌های متناقض اجتناب کن. در پروژه‌ای که `ng add @angular/pwa` قبلاً اجرا شده، قبل از افزودن مجدد، تنظیم موجود را بررسی کن.

## ۱۶.۲ نسخه NgModule

اگر پروژه به جای Standalone از `AppModule` استفاده می‌کند، الگوی ثبت می‌تواند به صورت زیر باشد (برای نسخه‌هایی که این API را پشتیبانی می‌کنند):

```typescript
import { NgModule, isDevMode } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { ServiceWorkerModule } from '@angular/service-worker';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    ServiceWorkerModule.register('ngsw-worker.js', {
      enabled: !isDevMode(),
      registrationStrategy: 'registerWhenStable:30000'
    })
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

برای نسخه‌های جدید Standalone از `provideServiceWorker` استفاده کن. در پروژه NgModule هم می‌توان بسته به نسخه از Providerهای جدید استفاده کرد؛ دو بار Worker را ثبت نکن.

# ۱۷. پروژه تست آماده: تشخیص نقص `angular.json`

**هدف:** برنامه Build شود، ولی با حذف تنظیم `serviceWorker` فایل‌های Worker ساخته نشوند؛ سپس مشکل را برطرف و اثبات کنیم.

## ۱۷.۱ ساخت پروژه و آماده‌سازی

```cmd
ng new angular-sw-build-lab --standalone --routing --style=scss
cd angular-sw-build-lab
ng add @angular/pwa
```

پیشنهاد: قبل از خراب کردن تنظیمات، یک کپی از `angular.json` نگه دار. سپس در `build.configurations.production` مقدار `serviceWorker` را حذف کن (اگر در `build.options` بود، از آنجا حذف کن). فقط همین گزینه را تغییر بده.

## ۱۷.۲ کامپوننت وضعیت واقعی Worker

**فایل:** `src/app/sw-diagnostics/sw-diagnostics.ts` (ابتدا با `ng generate component sw-diagnostics --standalone` بساز)

```typescript
import { Component, OnInit, inject } from '@angular/core';
import { SwUpdate } from '@angular/service-worker';

@Component({
  selector: 'app-sw-diagnostics',
  standalone: true,
  template: `
    <h2>Service Worker Diagnostics</h2>
    <p>Angular service enabled: {{ angularEnabled }}</p>
    <p>Browser registration: {{ registrationStatus }}</p>
    <p>Manifest request: {{ manifestStatus }}</p>
    <button (click)="inspect()">Inspect</button>
  `
})
export class SwDiagnostics implements OnInit {
  private readonly swUpdate = inject(SwUpdate);
  angularEnabled = this.swUpdate.isEnabled;
  registrationStatus = 'not checked';
  manifestStatus = 'not checked';

  ngOnInit(): void {
    void this.inspect();
  }

  async inspect(): Promise<void> {
    if ('serviceWorker' in navigator) {
      const registrations = await navigator.serviceWorker.getRegistrations();
      this.registrationStatus = registrations.length
        ? registrations.map(r => r.scope).join(', ')
        : 'no registration';
    } else {
      this.registrationStatus = 'unsupported';
    }

    try {
      const response = await fetch('/ngsw.json', { cache: 'no-store' });
      this.manifestStatus = `HTTP ${response.status}`;
    } catch (error) {
      this.manifestStatus = `request failed: ${String(error)}`;
    }
  }
}
```

**نکته:** این نمونه برای برنامه‌ای که در ریشه دامنه `/` سرو می‌شود و فقط در مرورگر اجرا می‌شود مناسب است. اگر پروژه SSR یا مسیر پایه متفاوت دارد، از بررسی `isPlatformBrowser` و مسیر مناسب استفاده کن. وجود Registration قدیمی لزوماً اثبات نمی‌کند Worker همین Build فعال است؛ داده‌های سایت را پاک کن.

**فایل:** `src/app/app.ts` در پروژه‌های جدید با کلاس `App`:

```typescript
import { Component } from '@angular/core';
import { SwDiagnostics } from './sw-diagnostics/sw-diagnostics';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [SwDiagnostics],
  template: '<h1>SW Build Lab</h1><app-sw-diagnostics />'
})
export class App {}
```

اگر CLI پروژه کلاس یا نام فایل دیگری تولید کرده است، نام موجود را نگه دار و فقط Import و Template را متناسب اصلاح کن.

## ۱۷.۳ Build، بررسی فایل‌ها و اجرای واقعی

```cmd
ng build --configuration production
```

مسیر `Output location` را از خروجی CLI بخوان. برای پروژه‌ای که فایل‌های قابل سرو داخل `browser` هستند:

```cmd
npx http-server dist/angular-sw-build-lab/browser -p 8080 -c-1
```

در CMD دیگری، وجود فایل‌ها را بررسی کن:

```cmd
dir dist\angular-sw-build-lab\browser\ngsw*.js
 dir dist\angular-sw-build-lab\browser\ngsw.json
```

اگر پوشه `browser` وجود نداشت، مسیر خروجی واقعی را جایگزین کن. برای پروژه‌ای که در ریشه دامنه سرو می‌شود، `http://localhost:8080/ngsw.json` باید بعد از فعال‌سازی Build پاسخ 200 با محتوای JSON بدهد؛ **پاسخ 200 با HTML صفحه index، موفقیت محسوب نمی‌شود**. همچنین وجود فایل `ngsw-worker.js` و Registration را بررسی کن.

برای تست دقیق:

1. در DevTools بخش **Application → Storage**، داده‌های سایت و Workerهای قبلی را پاک کن.
2. نسخه خراب را Build و سرو کن. بررسی کن فایل `ngsw.json` تولید نشده باشد.
3. گزینه `"serviceWorker": "ngsw-config.json"` را به Production برگردان.
4. دوباره Build کن، همان خروجی جدید را سرو کن و یک بار آنلاین صفحه را باز کن.
5. در **Application → Service Workers** منتظر فعال‌شدن Worker بمان.
6. در **Network → Offline** صفحه را Refresh کن؛ پوسته اصلی باید در صورت Cache شدن درست، باز شود.

**نکته:** `SwUpdate.isEnabled === true` فقط فعال‌بودن قابلیت Angular را نشان می‌دهد؛ ثبت موفق مرورگر و صحت فایل‌های Build را به‌تنهایی ثابت نمی‌کند.

# ۱۸. خطایابی سریع؛ از علامت به علت و کد اصلاح

| علامت | بررسی فوری | راهکار |
|---|---|---|
| `Cannot find module '@angular/service-worker'` | `npm ls @angular/service-worker` | نصب نسخه سازگار یا `ng add @angular/pwa` |
| `ngsw.json` در خروجی نیست | `build.builder` و `serviceWorker` | تنظیم مسیر فایل در Builder جدید یا تنظیم مناسب Builder قدیمی |
| `ngsw-worker.js` با 404 مواجه می‌شود | مسیر خروجی، Base URL، سرور استاتیک | سرو فایل واقعی و اصلاح مسیر ثبت |
| `ngsw.json` به‌جای JSON، HTML برمی‌گرداند | fallback سرور به `index.html` | اطمینان از تولید و ارائه Manifest درست |
| `SwUpdate.isEnabled` مقدار false دارد | محیط Development یا ثبت نشدن Provider | Production Build و تنظیم `enabled` و Provider |
| Worker در DevTools نیست | HTTPS/localhost، Console، Registration | بررسی Secure Context، ثبت و خطاهای Console |
| آفلاین فقط صفحه اصلی کار می‌کند | `assetGroups` و `dataGroups` | تعریف منابع و APIهای مجاز برای Cache |
| بعد از Deploy نسخه قدیمی دیده می‌شود | `VERSION_READY` و Manifest | مدیریت Update، Reload و Cache سرور/CDN |
| تست آفلاین ناپایدار است | Worker قبلی، زمان نصب، Cache Storage | پاک‌کردن داده‌ها و انتظار برای فعال‌شدن Worker |

## ۱۸.۱ خطای تنظیم اشتباه نوع `serviceWorker`

**اشتباه در Builder جدید:**

```json
"serviceWorker": true
```

**اصلاح برای `@angular/build:application`:**

```json
"serviceWorker": "ngsw-config.json"
```

**برای Builder قدیمی `browser` (در نسخه‌های پشتیبانی‌کننده):**

```json
"serviceWorker": true,
"ngswConfigPath": "ngsw-config.json"
```

# ۱۹. پنج سؤال اضافه پرتکرار آزمون عملی؛ همراه با پاسخ کدنویسی

## سؤال ۱ — آسان: تشخیص فایل گمشده بعد از Build

**مسئله:** `ngsw.json` تولید نشده، Builder برابر `@angular/build:application` است. کد اصلاح‌شده را بنویس.

**پاسخ — `angular.json`، بخش Production:**

```json
"production": {
  "optimization": true,
  "outputHashing": "all",
  "serviceWorker": "ngsw-config.json"
}
```

**تست:** `ng build --configuration production` و بررسی وجود `ngsw.json` در خروجی واقعی.

## سؤال ۲ — آسان تا متوسط: ثبت فقط در Production

**مسئله:** Worker نباید با `ng serve` معمولی ثبت شود، ولی در Production باید فعال باشد.

**پاسخ — `src/app/app.config.ts`:**

```typescript
import { ApplicationConfig, isDevMode } from '@angular/core';
import { provideServiceWorker } from '@angular/service-worker';

export const appConfig: ApplicationConfig = {
  providers: [
    provideServiceWorker('ngsw-worker.js', {
      enabled: !isDevMode(),
      registrationStrategy: 'registerWhenStable:30000'
    })
  ]
};
```

**تست:** Production Build را با سرور استاتیک روی localhost سرو کن. `ng serve` معمولی برای اثبات کارکرد Production Service Worker مناسب نیست.

## سؤال ۳ — متوسط: کش فایل‌های اصلی برای Offline

**مسئله:** Worker ثبت می‌شود، ولی پس از قطع شبکه صفحه اصلی بارگذاری نمی‌شود.

**پاسخ — `ngsw-config.json` (نسخه حداقلی برای فایل‌های خروجی ریشه):**

```json
{
  "$schema": "./node_modules/@angular/service-worker/config/schema.json",
  "index": "/index.html",
  "assetGroups": [
    {
      "name": "app",
      "installMode": "prefetch",
      "resources": {
        "files": ["/index.html", "/*.js", "/*.css"]
      }
    }
  ]
}
```

**تست:** بعد از یک بار بازدید آنلاین و فعال‌شدن Worker، حالت Offline را روشن کن و Refresh بزن. اگر برنامه Lazy Chunk یا فونت خارجی دارد، برای آن‌ها سیاست جداگانه لازم است.

## سؤال ۴ — متوسط تا سخت: Cache یک API عمومی

**مسئله:** `GET /api/categories` باید در زمان قطع شبکه از Cache معتبر پاسخ بگیرد.

**پاسخ — بخش `dataGroups` در `ngsw-config.json` (کنار `assetGroups`):**

```json
"dataGroups": [
  {
    "name": "public-categories",
    "urls": ["/api/categories"],
    "cacheConfig": {
      "strategy": "freshness",
      "maxSize": 10,
      "maxAge": "1d",
      "timeout": "3s"
    }
  }
]
```

**تست:** یک بار درخواست GET را آنلاین اجرا کن؛ سپس Offline کن و مجدداً همان درخواست را بزن. برای داده حساس، احراز هویت یا اطلاعات مالی از این الگو بدون بررسی امنیتی استفاده نکن.

## سؤال ۵ — سخت: اعلان به‌روزرسانی بدون `activateUpdate()`

**مسئله:** وقتی نسخه جدید آماده شد، برنامه باید به کاربر پیشنهاد Reload بدهد؛ سرویس باید واقعاً Instantiate شود.

**پاسخ — `src/app/update-notifier.service.ts`:**

```typescript
import { DestroyRef, Injectable, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { SwUpdate } from '@angular/service-worker';
import { filter } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UpdateNotifierService {
  private readonly sw = inject(SwUpdate);
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    if (!this.sw.isEnabled) return;

    this.sw.versionUpdates.pipe(
      filter(event => event.type === 'VERSION_READY'),
      takeUntilDestroyed(this.destroyRef)
    ).subscribe(() => {
      if (window.confirm('نسخه جدید آماده است. صفحه بازنشانی شود؟')) {
        window.location.reload();
      }
    });
  }
}
```

**فعال‌سازی در کامپوننت ریشه:**

```typescript
import { Component, inject } from '@angular/core';
import { UpdateNotifierService } from './update-notifier.service';

@Component({
  selector: 'app-root',
  standalone: true,
  template: '<h1>My App</h1>'
})
export class App {
  private readonly notifier = inject(UpdateNotifierService);
}
```

**تست:** نسخه اول را منتشر و باز کن، سپس Build با محتوای تغییرکرده را روی همان مسیر منتشر کن. پس از شناسایی و آماده‌شدن نسخه جدید، پیام Reload باید نمایش داده شود. برای بررسی دوره‌ای نسخه‌ها، `checkForUpdate()` را جداگانه فراخوانی کن.

# ۲۰. خلاصه یک‌صفحه‌ای برای مرور سریع جلسه امتحان

**ترتیب تشخیص:** `package.json` → `angular.json` و Builder → `ngsw-config.json` → `app.config.ts` یا `AppModule` → Production Build → فایل‌های خروجی → DevTools → تست Offline.

**دستورات اصلی:**

```cmd
ng version
npm ls @angular/service-worker
ng add @angular/pwa
ng build --configuration production
npx http-server dist/PROJECT_NAME/browser -p 8080 -c-1
```

**نکته‌های حفظی مهم:**

- نصب پکیج به معنی ثبت Worker نیست؛ ثبت Worker هم به معنی تولید فایل‌های Build نیست.
- `ngsw-config.json` ورودی پیکربندی است؛ `ngsw.json` خروجی Manifest تولیدشده است.
- `assetGroups` برای فایل‌های برنامه و `dataGroups` برای پاسخ APIهای مناسب است.
- `prefetch` و `lazy` نحوه دریافت منابع را تعیین می‌کنند؛ `performance` و `freshness` استراتژی Cache داده را تعیین می‌کنند.
- `ng serve` معمولی و اجرای مستقیم فایل HTML معیار مناسبی برای آزمون آفلاین نیستند.
- Service Worker برای HTTPS یا `localhost` است و ممکن است پس از بارگذاری اولیه با تأخیر ثبت شود.
- آفلاین باز شدن صفحه **به معنای آفلاین شدن همه APIها و عملیات نوشتن نیست**.
- `navigator.onLine` به تنهایی ثابت نمی‌کند API قابل دسترس است.
- `SwUpdate.isEnabled` به‌تنهایی نشانه ثبت موفق مرورگر نیست.
- قبل از تست، Worker قدیمی و Cache قدیمی را در نظر بگیر؛ تغییر فایل بدون Build مجدد کافی نیست.
- در داده‌های حساس بانکی و کاربری، Cache باید با سیاست امنیت و تازگی داده‌ها هماهنگ باشد.

**پایان جزوه — همه پاسخ‌های برنامه‌نویسی به‌صورت مستقیم و بدون بخش مخفی درج شده‌اند.**
