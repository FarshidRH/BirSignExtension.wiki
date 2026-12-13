<div dir="rtl">

# تغییرات نسخه‌ها و راهنمای مهاجرت

هر سه بسته (`NetCoreExtension`، `NetFrameworkExtension`، `SharedKernel`) یک شمارهٔ نسخهٔ مشترک دارند و با هم منتشر می‌شوند. همیشه هر سه را با هم ارتقا دهید.

## در حال توسعه — تثبیت Durable Webhook و حذف قابلیت آزمایشی HMAC

در شاخهٔ توسعه، امضای HMAC و SigningSecret به‌صورت آزمایشی اضافه شده بودند؛ **پیش از انتشار رسمی حذف شدند**. گیرنده‌های ASP.NET Core و .NET Framework و سازنده‌های Middleware اکنون به API اصلی قبل از آزمایش بازگشته‌اند. `WebhookSignature` نیز حذف شده است.

**Breaking Change برای اتصال‌های رسمی موجود: ندارد.** هیچ گیرندهٔ نسخهٔ آزمایشی منتشر یا نصب نشده است؛ مصرف‌کنندگان رسمی به تغییر کد، Secret یا تنظیمات احراز هویت نیاز ندارند.

Durable Queue، Retry، Dead Letter، Replay و شناسهٔ `EventId` حفظ شده‌اند. دریافت‌کننده باید پردازش تکراری رویداد را مدیریت کند و دسترسی Endpoint را در سطح شبکه محدود نگه دارد. `BirSign:ClientSecret` برای OIDC و API مدیریت بدون تغییر باقی می‌ماند.

این بخش مربوط به کد در حال توسعه است و اعلام انتشار نسخهٔ NuGet جدید نیست.

---

## ۶.۰.۱ — اعلام وابستگی‌های بستهٔ ‪.‬NET Framework

### 🐞 اصلاح

فایل `.nuspec` بستهٔ `NetFrameworkExtension` فقط `SharedKernel` را به‌عنوان وابستگی اعلام می‌کرد. برخلاف پروژه‌های SDK-style که فهرست وابستگی‌ها را خودکار تولید می‌کنند، یک `.nuspec` چیزی جز آنچه صریحاً نوشته شده نصب نمی‌کند — و نتیجه این بود که در پروژه‌ای که این بسته‌ها را از قبل نداشت، `UseBirSignAuthentication` کامپایل نمی‌شد یا در زمان اجرا با `FileNotFoundException` می‌افتاد.

اکنون هر بسته‌ای که کد این کتابخانه علیه آن کامپایل می‌شود اعلام شده است:

<div dir="ltr">

| بسته | چرا |
| --- | --- |
| `Microsoft.Owin.Security.OpenIdConnect` | خودِ handler‌ِ OIDC |
| `Microsoft.Owin.Host.SystemWeb` | میزبان OWIN زیر System.Web |
| `Microsoft.AspNet.Identity.Core` | `DefaultAuthenticationTypes` |
| `Microsoft.AspNet.Mvc` | `BirSignController` از `System.Web.Mvc.Controller` ارث می‌برد |
| `Microsoft.AspNet.WebPages` | `System.Web.Helpers.AntiForgeryConfig` |
| `Microsoft.IdentityModel.Protocols.OpenIdConnect` | Discovery و کلیدهای امضا |
| `System.IdentityModel.Tokens.Jwt` | اعتبارسنجی توکن خروج |
| `Newtonsoft.Json` | ساخت درخواست PAR |
| `System.Text.Json` | خواندن رویدادهای Webhook |

</div>

نسخه‌های اعلام‌شده **حداقل** هستند؛ اگر پروژهٔ شما روی نسخهٔ جدیدتری از MVC یا OWIN است، همان نگه داشته می‌شود. وابستگی‌های غیرمستقیم عمداً تکرار نشده‌اند. `System.Runtime.Caching` هم اسمبلی خودِ فریم‌ورک است و بسته‌ای لازم ندارد.

### مهاجرت

کاری لازم نیست. اگر پیش‌تر این بسته‌ها را دستی نصب کرده بودید، می‌توانید نگه‌شان دارید — نصب دوباره چیزی را خراب نمی‌کند.

بستهٔ `NetCoreExtension` از این موضوع تأثیری نگرفته بود: پروژهٔ SDK-style فهرست وابستگی‌ها را خودش تولید می‌کند.

---

## ۶.۰.۰ — حذف ارسال نقش کاربر

### 🔴 تغییر شکنند‌ه

فیلد `RoleSourcePrimaryKeys` از `UserRequest` **حذف شد**. اگر آن را پر می‌کردید، کد شما دیگر کامپایل نمی‌شود.

<div dir="ltr">

```csharp
// پیش از ۶.۰.۰
var request = new UserRequest
{
    NationalCode = "...",
    BirthDate = "...",
    RoleSourcePrimaryKeys = roleIds,   // ← دیگر وجود ندارد
};
```

</div>

### چرا

نقش‌ها به‌صورت یک **کاتالوگ** با `SendRolesAsync` ثبت می‌شوند و **بیرساین تصمیم می‌گیرد چه کسی کدام نقش را دارد**. نسخهٔ نقش‌های کاربر در پایگاه دادهٔ نرم‌افزار شما یک *کَش* است که در هر ورود از روی Claimها تازه می‌شود.

فرستادن آن کَش به بیرساین یعنی اجازه دادن به یک نسخهٔ کهنه که یک تخصیص مرکزی را باطل کند. حالت بدتر در عمل دیده شد: ارسال کاربری که هنوز هیچ نقشی در نرم‌افزار محلی نداشت، **همهٔ نقش‌هایی را که مدیر بیرساین به او داده بود پاک می‌کرد**.

### مهاجرت

فیلد را از کد خود بردارید. اگر تا امروز نقش اولیه را از این راه می‌دادید، آن گام باید به یک هماهنگی با مدیر بیرساین تبدیل شود: کاربر ساخته می‌شود، و نقش‌های مدیریتی را مدیر بیرساین تخصیص می‌دهد.

> این تغییر در سمت بیرساین هم اعمال شده است: `ManageUsersApi.Register` دیگر نقشی نمی‌پذیرد. بنابراین حتی اگر روی نسخهٔ ۵ بمانید، فرستادن این فیلد اثری ندارد.

## ۵.۲.۰ — گزارش درست خطای اسکوپ

* **`GetAccessTokenAsync` دیگر `EnsureSuccessStatusCode()` صدا نمی‌زند.** به‌جای آن، پاسخ رد‌شده را طبق **RFC 6749 §5.2** می‌خواند و `error` و `error_description` واقعی را در پیام استثنا می‌آورد.

  پیش از این، یک اسکوپ که به Client داده نشده بود، با پیام «Response status code does not indicate success: 400 (Bad Request)» ظاهر می‌شد که علت را کاملاً پنهان می‌کرد.

* **`SendUsersAsync` و `SendRolesAsync` حالا یک شکل دارند.** هر دو `ApiReponse<string>` برمی‌گردانند و پاسخ را از هر دو قالب — پوشش خود API و `problem+json` نسخه‌های قدیمی‌تر بیرساین — می‌خوانند.

بدون تغییر شکننده.

## ۵.۱.۰ — پرچم‌های تأیید و نشانی پستی

فیلدهای زیر به `UserRequest` اضافه شدند:

<div dir="ltr">

| فیلد | توضیح |
| --- | --- |
| `PhoneNumberConfirmed` | ادعای تأیید شمارهٔ همراه |
| `EmailConfirmed` | ادعای تأیید رایانامه |
| `StreetAddress` | نشانی |
| `PostalCode` | کد پستی |

</div>

> **`PhoneNumberConfirmed` مهم‌تر از آن است که به‌نظر می‌رسد.** کاربری که از این API ساخته می‌شود رمز عبور ندارد و تنها راهش بازیابی رمز است — که کانال تأییدشده می‌خواهد. تا پیش از این نسخه، حساب ساخته می‌شد و هرگز قابل استفاده نبود.
>
> ⚠️ این پرچم را فقط بر اساس بررسی‌ای که واقعاً انجام داده‌اید `true` کنید؛ یک ادعای مالکیت بر عامل بازیابی است.

بدون تغییر شکننده.

## ۵.۰.۰ — هم‌زیستی با ASP.NET Identity

### 🔴 تغییر شکننده

**`SendUsersAsync` به‌جای `string` حالا `ApiReponse<string>` برمی‌گرداند.**

<div dir="ltr">

```csharp
// پیش از ۵.۰.۰
string result = await _idsService.SendUsersAsync(request);

// از ۵.۰.۰
ApiReponse<string> result = await _idsService.SendUsersAsync(request);
if (!result.IsSuccess) { /* result.Error */ }
```

</div>

پیش از این، دو Endpoint شکست را متفاوت گزارش می‌کردند: `SendRoles` با `HTTP 200` و `IsSuccess = false`، اما `Register` با `HTTP 500` و بدنهٔ `problem+json`. یکسان‌سازی این دو، کارِ SDK است نه کارِ هر مصرف‌کننده.

### ➕ پارامتر `signInScheme`

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(
    builder.Configuration,
    signInScheme: IdentityConstants.ExternalScheme);
```

</div>

`AddBirSignAuthentication` تا پیش از این همیشه `AddAuthentication` را دوباره صدا می‌زد و `DefaultScheme` و `DefaultSignInScheme` را به کوکی خودش می‌داد. در برنامه‌ای که خودش صاحب کوکی است — هر چیزی روی ASP.NET Core Identity — این باعث می‌شد هر `[Authorize]` به کوکی اشتباه نگاه کند.

با پاس دادن این پارامتر، بسته فقط Handler‌ِ OpenID Connect را اضافه می‌کند. [[Advanced Configuration (NetCore)]].

### ➕ `ForgotPasswordUri` و `ManageUri`

<div dir="ltr">

```csharp
BirSignSettings.RegisterUri          // {Authority}/Account/Register
BirSignSettings.ForgotPasswordUri    // {Authority}/Account/ForgotPassword   ← جدید
BirSignSettings.ManageUri            // {Authority}/Manage                   ← جدید
```

</div>

### 🐞 اصلاح: زمان مقداردهی آدرس‌ها

هر سه آدرس بالا حالا داخل خود `AddBirSignAuthentication` مقداردهی می‌شوند.

پیش از این `RegisterUri` داخل Callback‌ِ `AddOpenIdConnect` مقدار می‌گرفت، و آن Callback فقط در **اولین Resolve شدن Options** اجرا می‌شود — یعنی اولین Challenge. صفحهٔ ورودی که می‌خواست لینک ثبت‌نام را نمایش دهد، زودتر از آن اجرا می‌شد و مقدار `null` می‌دید. این یک ایراد برای همهٔ مصرف‌کنندگان بود، نه فقط یک سناریوی خاص.

### ➕ `GetBirSignRoles()`

<div dir="ltr">

```csharp
IReadOnlyList<BirSignRole> roles = identity.GetBirSignRoles();
```

</div>

`AddUserRoles()` **مقدار** Claim یعنی نام نمایشی نقش را نگاشت می‌کند. کلید پایدار، `SourcePrimaryKey` است که در **نوع** Claim قرار دارد. تغییر نام یک نقش در کنسول بیرساین، مجوزدهی هر مصرف‌کننده‌ای را که روی نام تطبیق می‌داد بی‌سروصدا می‌شکست.

`AddUserRoles()` حذف نشده و همچنان برای `[Authorize(Roles = ...)]` مناسب است. [[Claims Reference]].

## ۴.۱.۰ — پشتیبانی از ‪.‬NET 8 تا ‪.‬NET 10

`NetCoreExtension` حالا `net8.0`، `net9.0` و `net10.0` را هدف می‌گیرد.

<div dir="ltr">

| Target | OpenIdConnect | PAR |
| --- | --- | --- |
| `net8.0` | 8.0.30 | با `ParHelper` (پیاده‌سازی دستی) |
| `net9.0` | 9.0.19 | بومی — `PushedAuthorizationBehavior.UseIfAvailable` |
| `net10.0` | 10.0.11 | بومی |

</div>

> روی `net8.0` بسته `Microsoft.IdentityModel.Protocols.OpenIdConnect` نسخهٔ 8.22.0 را صریحاً اضافه می‌کند، چون Handler‌ِ 8.0.x فقط نسخهٔ ۷ را می‌آورد که `OpenIdConnectScope.Profile` ندارد.

## نسخه‌های پیشین

* **خروج Back-Channel** — Endpoint اعتبارسنجی توکن خروج و ابطال نشست از طریق `IMemoryCache`.
* **Webhookها** — Middleware دریافت رویدادهای چارت سازمانی، با پشتیبانی از DI و سرویس‌های Scoped. [[Webhooks]].
* **`DependentRoles` و `DependentClaims`** روی `ClaimInfo`.
* **APIهای چارت سازمانی** روی `IdsService`. [[Management APIs]].

## چک‌لیست ارتقا به ۶.۰.۰

از هر نسخهٔ ۴.x:

- [ ] هر سه بسته را با هم به `6.0.0` ارتقا دهید
- [ ] `RoleSourcePrimaryKeys` را از هر `UserRequest` بردارید
- [ ] نوع بازگشتی `SendUsersAsync` را به `ApiReponse<string>` تغییر دهید و `IsSuccess` را بررسی کنید
- [ ] اگر برنامه‌تان ASP.NET Core Identity دارد، `signInScheme` را پاس دهید و راه‌حل موقتی `Configure<AuthenticationOptions>` را بردارید
- [ ] اگر نقش‌ها را همگام می‌کنید، از نام به `GetBirSignRoles().SourcePrimaryKey` مهاجرت کنید
- [ ] `PhoneNumberConfirmed` را در ارسال کاربر تنظیم کنید — وگرنه حساب ساخته می‌شود و قابل استفاده نیست
- [ ] با مدیر بیرساین هماهنگ کنید که تخصیص نقش از این پس فقط در بیرساین انجام می‌شود

</div>

## 6.1.0 — مدیریت افزایشی نقش‌ها (در حال آماده‌سازی انتشار)

دو متد AddRolesAsync و GetSoftwareRolesAsync بدون تغییر امضای APIهای قبلی اضافه شدند. هر دو پلتفرم از SharedKernel استفاده می‌کنند. برای سرورهای قدیمی که Endpoint جدید را ندارند، از fallback خودکار به SendRolesAsync اجتناب کنید. جزئیات: [[Management APIs]].

## پشتیبانی از .NET 11 و به‌روزرسانی امنیتی (6.1.0)

پکیج NetCoreExtension برای net8.0، net9.0، net10.0 و net11.0 خروجی اختصاصی دارد. .NET Framework 4.8 و SharedKernel مبتنی بر netstandard2.0 بدون تغییر Target Framework باقی مانده‌اند. برای ساخت تمام Targetها از SDK 11 استفاده کنید؛ برای اجرای تست‌ها Runtimeهای 10 و 11 لازم‌اند. نسخه 6.1.0 وابستگی‌های System.Text.Json، Microsoft.Bcl.Cryptography و System.Security.Cryptography.Pkcs را به نسخه‌های اصلاح‌شده ارتقا می‌دهد. Runtime میزبان برنامه را نیز با آخرین وصله امنیتی به‌روز نگه دارید؛ ارتقای NuGet جایگزین ارتقای Runtime نیست.
