<div dir="rtl">

# Webhookها — دریافت تغییرات چارت سازمانی

اگر نرم‌افزار شما نسخه‌ای از چارت سازمانی (واحدها، جایگاه‌ها، انتساب کاربران) نگه می‌دارد، Webhook راه به‌روز نگه داشتن آن است. بیرساین هر تغییر را به‌صورت یک رویداد `POST` به آدرسی که اعلام کرده‌اید می‌فرستد.

جایگزین آن، خواندن دوره‌ای APIهای چارت است — [[Management APIs]] — که ساده‌تر است اما تأخیر دارد و بار بیشتری تولید می‌کند.

## قرارداد جدید وب‌هوک بدون امضا

از کامیت `13b7b1c0` ارسال‌کنندهٔ Durable Webhook دیگر هدرهای `X-BirSign-Signature` و `X-BirSign-Timestamp` نمی‌فرستد. هدر `X-BirSign-Event-Id` و شناسهٔ `EventId` در JSON باقی مانده‌اند.

نسخهٔ به‌روزشدهٔ هر دو Extension بدون Secret اختصاصی وب‌هوک کار می‌کند. تنظیمات قدیمی `BirSign:WebhookSigningSecret` و `BirSign.WebhookSigningSecret` نادیده گرفته می‌شوند. **گیرندهٔ قدیمی با Secret فعال ممکن است درخواست بدون امضا را با 401 رد کند.** ابتدا گیرنده را به‌روز کنید؛ در دورهٔ گذار می‌توانید فقط Secret وب‌هوک را در گیرندهٔ قدیمی حذف کنید.

`BirSign:ClientSecret` مربوط به ورود OIDC و فراخوانی APIهاست؛ **آن را حذف نکنید.** این تغییر هنوز به‌صورت نسخهٔ جدید NuGet منتشر نشده است.

## فعال‌سازی

### ‪.‬NET Core

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(
    builder.Configuration,
    webhookUrl: "/api/birsign/webhook",
    webhookHandler: async (serviceProvider, webhookEvent) =>
    {
        using var scope = serviceProvider.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();

        switch (webhookEvent)
        {
            case DepartmentCreatedEvent e:
                var dept = await db.Departments.FindAsync(e.Department.Id);
                if (dept == null)
                {
                    dept = new Department { Id = e.Department.Id };
                    db.Departments.Add(dept);
                }
                dept.Title = e.Department.Title ?? "Unnamed Department";
                dept.ParentDepartmentId = e.Department.ParentDepartmentId;
                dept.FullName = e.Department.FullName;
                dept.Level = e.Department.Level;
                await db.SaveChangesAsync();
                break;

            case DepartmentDeletedEvent e:
                var dept = await db.Departments.FindAsync(e.DepartmentId);
                if (dept != null)
                {
                    db.Departments.Remove(dept);
                    await db.SaveChangesAsync();
                }
                break;

            // ...
        }
    });
```

</div>

> `serviceProvider` اینجا Root Provider است، نه Scope یک درخواست. برای هر سرویس Scoped مثل `DbContext` **خودتان `CreateScope()` بسازید** — همان‌طور که در نمونهٔ بالا آمده. بدون آن، در بهترین حالت استثنا می‌گیرید و در بدترین حالت یک `DbContext` مشترک بین رویدادها.

### ‪.‬NET Framework

<div dir="ltr">

```csharp
app.UseBirSignAuthentication(
    webhookUrl: "/api/birsign/webhook",
    webhookHandler: async webhookEvent =>
    {
        // بدون IServiceProvider — وابستگی‌ها را خودتان بسازید
    });
```

</div>

مقدار پیش‌فرض `webhookUrl` در هر دو پلتفرم `/api/birsign/webhook` است. Middleware **فقط وقتی نصب می‌شود که `webhookHandler` غیر `null` باشد**؛ اگر Handler ندهید، هیچ Endpointی باز نمی‌شود.

## رویدادها

قالب JSON با فیلد `eventType` تفکیک می‌شود و بسته آن را به کلاس متناظر Deserialize می‌کند:

<div dir="ltr">

| `eventType` | کلاس | داده |
| --- | --- | --- |
| `DepartmentCreated` | `DepartmentCreatedEvent` | `Department` |
| `DepartmentUpdated` | `DepartmentUpdatedEvent` | `Department` |
| `DepartmentDeleted` | `DepartmentDeletedEvent` | `DepartmentId` |
| `PositionCreated` | `PositionCreatedEvent` | `Position` |
| `PositionUpdated` | `PositionUpdatedEvent` | `Position` |
| `PositionDeleted` | `PositionDeletedEvent` | `PositionId` |
| `UserPositionCreated` | `UserPositionCreatedEvent` | `UserPosition` |
| `UserPositionUpdated` | `UserPositionUpdatedEvent` | `UserPosition` |
| `UserPositionDeleted` | `UserPositionDeletedEvent` | `UserPositionId` · `PositionId` |
| `UserProfileUpdated` | `UserProfileUpdatedEvent` | `UserId` · نام · رایانامه · شمارهٔ همراه |

</div>

همهٔ رویدادها از `WebhookEvent` ارث می‌برند که `EventType` و `Timestamp` دارد.

> **`UserPositionCreatedEvent` ممکن است کاربری را معرفی کند که هنوز در پایگاه دادهٔ شما نیست** — کسی که هرگز وارد نرم‌افزار شما نشده. اگر می‌خواهید انتساب را ذخیره کنید، باید کاربر را همان‌جا بسازید. `UserPositionApiDto` مشخصات لازم (`UserName`، `UserEmail`، `UserFirstName`، …) را همراه دارد.

## ⚠️ امنیت و محدودسازی دسترسی

**Middleware درخواست‌های Webhook را با HMAC یا Secret احراز اصالت نمی‌کند.** هر کلاینتی که به مسیر دسترسی شبکه‌ای داشته باشد، می‌تواند رویدادی با JSON معتبر به Handler بفرستد. این موضوع مستقل از امنیت ورود کاربران با OIDC است.

Endpoint را در Nginx، IIS یا فایروال به IP واقعی سرورهای BirSign محدود کنید. داخل شبکه بودن به‌تنهایی کنترل دسترسی کافی نیست؛ `[Authorize]` نیز Middlewareای را که قبل از Authentication اجرا می‌شود محافظت نمی‌کند.

<div dir="ltr">

```nginx
location = /api/birsign/webhook {
    allow 10.20.30.40; # replace with actual BirSign IP
    deny all;
    proxy_pass http://127.0.0.1:5000;
    proxy_set_header Host $host;
}
```

</div>

در IIS از IP and Domain Restrictions روی همین مسیر استفاده کنید. هدر Secret سفارشی را بدون پشتیبانی متناظر ارسال‌کننده اجباری نکنید، چون همهٔ تحویل‌ها رد خواهند شد.

## تحویل مجدد و Idempotency

Durable Queue از الگوی **at-least-once** استفاده می‌کند. پس از Timeout یا پاسخ ناموفق ممکن است همان رویداد چند بار ارسال شود. `EventId` در تلاش‌های مجدد ثابت می‌ماند و هدر `X-BirSign-Event-Id` هم آن را مشخص می‌کند. در محیط عملیاتی، ثبت EventId پردازش‌شده با ایندکس یکتا را در **همان تراکنش** اعمال تغییرات کسب‌وکار انجام دهید.

نمونهٔ MVC Core در ایجاد Department/Position/UserPosition از Upsert استفاده می‌کند تا Retry ساده خطای Duplicate Key ندهد؛ ولی Upsert جایگزین Inbox تراکنشی EventId نیست.

## پاسخ‌ها و رفتار در خطا

| وضعیت | پاسخ |
| --- | --- |
| پردازش موفق | `200 Success` |
| استثنا در Handler | `500` بدون افشای جزئیات |
| JSON نامعتبر یا خالی | `400` |
| `eventType` ناشناخته | `400` |
| اندازهٔ بیش از حد | `413` |
| درخواست بدون امضا به گیرندهٔ جدید | پذیرفته می‌شود؛ HMAC بررسی نمی‌شود |
| ارسال‌کنندهٔ جدید به گیرندهٔ قدیمی دارای Secret | امکان `401` |

فرستندهٔ Durable Webhook بعضی خطاهای `4xx` از جمله `401` را دائمی تلقی می‌کند و رویداد را به Dead Letter می‌برد؛ خطاهای موقت مثل `500` و `503` با Backoff مجدداً امتحان می‌شوند. پس از رفع علت، از داشبورد BirSign برای **Replay** استفاده کنید.

## آزمودن بدون بیرساین

چون Endpoint احراز هویت ندارد، می‌توانید مستقیم به آن درخواست بزنید:

<div dir="ltr">

```bash
curl -X POST https://localhost:5001/api/birsign/webhook \
  -H "Content-Type: application/json" \
  -d '{"eventType":"DepartmentCreated","department":{"id":"11111111-1111-1111-1111-111111111111","title":"واحد آزمایشی","level":1}}'
```

</div>

نمونهٔ کامل با پوشش هر ده رویداد در `samples/MvcNetCore/Program.cs` مخزن است.

</div>
