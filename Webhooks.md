<div dir="rtl">

# Webhookها — دریافت تغییرات چارت سازمانی

اگر نرم‌افزار شما نسخه‌ای از چارت سازمانی (واحدها، جایگاه‌ها، انتساب کاربران) نگه می‌دارد، Webhook راه به‌روز نگه داشتن آن است. بیرساین هر تغییر را به‌صورت یک رویداد `POST` به آدرسی که اعلام کرده‌اید می‌فرستد.

جایگزین آن، خواندن دوره‌ای APIهای چارت است — [[Management APIs]] — که ساده‌تر است اما تأخیر دارد و بار بیشتری تولید می‌کند.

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
                db.Departments.Add(new Department
                {
                    Id = e.Department.Id,
                    Title = e.Department.Title ?? "Unnamed Department",
                    ParentDepartmentId = e.Department.ParentDepartmentId,
                    FullName = e.Department.FullName,
                    Level = e.Department.Level
                });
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

## ⚠️ امنیت — این را حتماً بخوانید

**Middleware داخل بسته هیچ احراز هویت یا اعتبارسنجی امضایی روی درخواست انجام نمی‌دهد.** هر `POST` با بدنهٔ JSON معتبر به این آدرس، Handler شما را اجرا می‌کند.

اگر Handler شما در پایگاه داده می‌نویسد — که تقریباً همیشه همین است — این یعنی هرکسی که بتواند به این آدرس درخواست بزند، می‌تواند چارت سازمانی شما را تغییر دهد، یا با `UserPositionCreated` کاربر بسازد.

پیش از فعال کردن Webhook در محیط عملیاتی، **دست‌کم یکی** از این‌ها را برقرار کنید:

* **محدودسازی شبکه** — مسیر Webhook فقط از IP سرور بیرساین قابل دسترسی باشد. ساده‌ترین و مؤثرترین گزینه، و در سطح Reverse Proxy اعمال می‌شود؛
* **یک هدر مشترک محرمانه** که در Handler بررسی کنید و در صورت نبودنش کاری نکنید؛
* **قرار دادن Endpoint روی یک شبکهٔ داخلی** که از اینترنت قابل دسترس نیست.

محدودسازی در nginx، وقتی نرم‌افزار روی یک Origin عمومی سرو می‌شود:

<div dir="ltr">

```nginx
location = /api/birsign/webhook {
    allow 10.20.30.40;      # فقط سرور بیرساین
    deny  all;

    proxy_pass         http://127.0.0.1:5000;
    proxy_set_header   Host $host;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

</div>

معادل آن در IIS، با ماژول **IP and Domain Restrictions** روی همان مسیر اعمال می‌شود.

> اگر Handler شما فقط می‌خواند و چیزی نمی‌نویسد، این ریسک تقریباً صفر است. اما نمونهٔ رسمی و تقریباً هر پیاده‌سازی واقعی، در پایگاه داده **می‌نویسد** — و `UserPositionCreatedEvent` رکورد کاربر می‌سازد، در حالی که مقدار `Id`، `UserName` و `EmailConfirmed` را خودِ درخواست تعیین می‌کند. یعنی یک `POST` بدون احراز هویت، یک سطر در جدول کاربران شما.

همچنین توجه کنید که Middleware **پیش از** `UseAuthentication` و `UseAuthorization` در خط لوله قرار می‌گیرد (از طریق `IStartupFilter`)، پس گذاشتن `[Authorize]` روی چیزی آن را محافظت نمی‌کند.

## پاسخ‌ها و رفتار در خطا

<div dir="ltr">

| وضعیت | پاسخ |
| --- | --- |
| پردازش موفق | `200 Success` |
| استثنا در Handler شما | `500` با متن استثنا |
| بدنهٔ `null` | `200 Success` — Handler صدا زده نمی‌شود |
| JSON خراب یا بدنهٔ خالی | `500` — `JsonException` پیش از رسیدن به Handler |
| `eventType` ناشناخته | `500` — همان `JsonException` |

</div>

دو نکتهٔ عملی:

* **متن استثنا در بدنهٔ پاسخ برمی‌گردد.** اگر پیام‌های استثنای شما جزئیات داخلی دارند، آن‌ها را خودتان بگیرید و پیام عمومی برگردانید؛
* **یک `eventType` ناشناخته خطاست، نه بی‌اعتنایی.** `WebhookEvent` با `[JsonPolymorphic]` تعریف شده و `System.Text.Json` برای شناسه‌ای که در فهرست `[JsonDerivedType]` نیست `JsonException` پرتاب می‌کند — پیام دقیقش `Read unrecognized type discriminator id '...'` است. نتیجه: اگر بیرساین رویداد تازه‌ای اضافه کند، نرم‌افزار شما تا زمانی که بسته را ارتقا ندهید به آن رویداد `500` می‌دهد و بیرساین احتمالاً بارها تکرار می‌کند. هنگام ارتقای بیرساین، نسخهٔ بسته را هم بررسی کنید؛
* **Handler خود را Idempotent بنویسید.** اگر پاسخ `500` بدهید یا شبکه قطع شود، ممکن است همان رویداد دوباره فرستاده شود. `Add` بدون بررسی وجود، در تلاش دوم با خطای کلید تکراری شکست می‌خورد. الگوی «اگر هست به‌روزرسانی کن، وگرنه بساز» را به کار ببرید — همان کاری که نمونهٔ `UserPositionUpdatedEvent` در پروژهٔ Sample انجام می‌دهد.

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
