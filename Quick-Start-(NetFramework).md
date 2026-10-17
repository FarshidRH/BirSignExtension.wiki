<div dir="rtl">

# راه‌اندازی سریع — ‪.‬NET Framework

این راهنما کوتاه‌ترین مسیر اتصال یک برنامهٔ **ASP.NET MVC** روی ‪.‬NET Framework (با OWIN) به بیرساین است.

> پیش از شروع، [[BirSign Prerequisites]] را بخوانید و `ClientId`، `ClientSecret` و آدرس‌ها را در دست داشته باشید.

## ۱. نصب پکیج

<div dir="ltr">

```powershell
PM> Install-Package MapIdeaHub.BirSign.NetFrameworkExtension
```

</div>

هدف: `net48`. بستهٔ `SharedKernel` (شامل DTOها و `IdsService`) به‌صورت خودکار نصب می‌شود.

> **نسخهٔ ۶.۰.۰ و پایین‌تر: وابستگی‌های OWIN را خودتان نصب کنید.** تا آن نسخه، فایل `.nuspec` تنها `SharedKernel` را به‌عنوان وابستگی اعلام می‌کرد، بنابراین در پروژه‌ای که این بسته‌ها را از قبل نداشت، `UseBirSignAuthentication` کامپایل نمی‌شد یا در زمان اجرا با `FileNotFoundException` می‌افتاد:
>
> ```powershell
> PM> Install-Package Microsoft.Owin.Security.OpenIdConnect
> PM> Install-Package Microsoft.Owin.Host.SystemWeb
> PM> Install-Package Microsoft.IdentityModel.Protocols.OpenIdConnect
> PM> Install-Package System.IdentityModel.Tokens.Jwt
> ```
>
> از نسخهٔ بعدی، همهٔ وابستگی‌های زمان کامپایل در `.nuspec` اعلام شده‌اند و نصب خود بسته کافی است. نسخه‌های اعلام‌شده حداقل‌اند: اگر پروژهٔ شما روی نسخهٔ جدیدتری از MVC یا OWIN است، همان نگه داشته می‌شود.

## ۲. تنظیمات در Web.config

آیتم‌های زیر را به بخش `appSettings` اضافه کنید:

<div dir="ltr">

```xml
<add key="BirSign:IsUse" value="true" />
<add key="BirSign:ClientId" value="<your_client_id>" />
<add key="BirSign:ClientSecret" value="<your_client_secret>" />
<add key="BirSign:Authority" value="https://sso.urmia.ir" />
<add key="BirSign:ApiUri" value="https://ssoapi.urmia.ir" />
<add key="BirSign:RedirectUri" value="https://<your_base_address>/BirSignIn" />
<add key="BirSign:PostLogoutRedirectUri" value="https://<your_base_address>/BirSignOut-Callback" />
```

</div>

> ⚠️ **تفاوت مهم با نسخهٔ ‪.‬NET Core:** اینجا `RedirectUri` و `PostLogoutRedirectUri` باید **آدرس مطلق** باشند (شامل `https://` و دامنه)، نه مسیر نسبی. OWIN آن‌ها را همان‌طور که هست به بیرساین می‌فرستد. مقدار `<your_base_address>` را با دامنهٔ واقعی نرم‌افزار جایگزین کنید.
>
> همچنین اینجا کلیدی به نام `LogoutRedirectUri` وجود ندارد؛ خروج Front-Channel با اکشن `FrontChannelLogout` روی کنترلر خود بسته انجام می‌شود.

## ۳. فعال‌سازی در کلاس Startup

امضای کامل متد الحاقی:

<div dir="ltr">

```csharp
public static IAppBuilder UseBirSignAuthentication(
    this IAppBuilder app,
    Func<ClaimsIdentity, Task> manageUser = null,
    Action<OpenIdConnectAuthenticationOptions> optionsConfigurator = null,
    string webhookUrl = "/api/birsign/webhook",
    Func<WebhookEvent, Task> webhookHandler = null)
```

</div>

در `Startup.Auth.cs`، **پس از** پیکربندی کوکی برنامه:

<div dir="ltr">

```csharp
app.UseCookieAuthentication(new CookieAuthenticationOptions { /* ... */ });

if (BirSignSettings.IsUseBirSign)
{
    app.UseBirSignAuthentication();
}
```

</div>

توجه کنید که در این پلتفرم `IsUseBirSign` یک **فیلد ایستا** است، نه متد — پارامتر `IConfiguration` نمی‌گیرد و مقدار را مستقیم از `appSettings` می‌خواند. چون فیلد است، یک بار هنگام بارگذاری کلاس مقداردهی می‌شود؛ تغییر `Web.config` در زمان اجرا تا Recycle شدن Application Pool اثری ندارد.

بسته این‌ها را پیکربندی می‌کند: `ResponseType = code`، `UsePkce = true`، `RedeemCode = true`، `ResponseMode = Query`، اسکوپ `openid profile`، **PAR** (با `ParHelper`)، و `SignInAsAuthenticationType = ApplicationCookie` — یعنی نشست همیشه روی کوکی خود برنامه ساخته می‌شود.

بسته همچنین `AntiForgeryConfig.UniqueClaimTypeIdentifier` را تنظیم می‌کند تا `@Html.AntiForgeryToken()` با Claimهای بیرساین کار کند.

## ۴. ورود

در ابتدای اکشن `Login` در `AccountController`:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    return Redirect(BirSignConstants.LoginUri);   // "/BirSign/Login"
}
```

</div>

## ۵. ثبت‌نام، فراموشی رمز و پروفایل

<div dir="ltr">

```csharp
BirSignSettings.RegisterUri          // {Authority}/Account/Register
BirSignSettings.ForgotPasswordUri    // {Authority}/Account/ForgotPassword
BirSignSettings.ManageUri            // {Authority}/Manage
```

</div>

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    return Redirect(BirSignSettings.RegisterUri);
}
```

</div>

> کاربری که از طریق `SendUsersAsync` در بیرساین ساخته می‌شود **بدون رمز عبور** ساخته می‌شود و تنها راه او برای گرفتن اولین رمز، صفحهٔ فراموشی رمز است. [[Management APIs]].

## ۶. خروج یکپارچه

در اکشن `LogOff`:

<div dir="ltr">

```csharp
[HttpPost]
public ActionResult LogOff()
{
    if (BirSignSettings.IsUseBirSign)
    {
        AuthenticationManager.SignOut(DefaultAuthenticationTypes.ApplicationCookie);

        AuthenticationManager.SignOut(
            new AuthenticationProperties { RedirectUri = Url.Action("Index", "Home") },
            BirSignConstants.AuthenticationType);

        return new HttpUnauthorizedResult();
    }

    AuthenticationManager.SignOut(DefaultAuthenticationTypes.ApplicationCookie);
    return RedirectToAction("Index", "Home");
}
```

</div>

فراخوانی اول کوکی محلی را پاک می‌کند و فراخوانی دوم خروج از بیرساین را ثبت می‌کند. اگر فقط دومی را بنویسید، کاربر از بیرساین خارج می‌شود اما کوکی محلی باقی می‌ماند و همچنان وارد به‌نظر می‌رسد.

`HttpUnauthorizedResult` اینجا یک خطا نیست؛ اصطلاح متعارف OWIN است: `SignOut` فقط نیت را ثبت می‌کند و پاسخ را نمی‌نویسد، و این مقدار بازگشتی کنترل را به Middleware می‌دهد تا هدایت به Endpoint خروج بیرساین انجام شود.

## ۷. خروج Back-Channel

کنترلر بسته دو اکشن دارد: `FrontChannelLogout` و `BackChannelLogout`. اکشن Back-Channel توکن خروج را اعتبارسنجی می‌کند و `sub` را در `MemoryCache.Default` با کلید `RevokedUser_{sub}` علامت می‌زند. یک Middleware در OWIN که همان `UseBirSignAuthentication` نصب می‌کند، در هر درخواست این علامت را می‌بیند و نشست را می‌بندد.

> **همان دو محدودیت نسخهٔ Core اینجا هم هست:** `MemoryCache.Default` درون‌فرآیندی است — با Recycle شدن Application Pool پاک می‌شود و بین چند سرور مشترک نیست. برای Web Farm باید این علامت‌گذاری را به یک انبار مشترک (پایگاه داده یا Redis) منتقل کنید.

## ۸. دسترسی به نقش‌ها و Claimها

بسته هر Claim با نوع `MPI_*` را به Claim از نوع `role` تبدیل می‌کند، بنابراین `[Authorize(Roles = "Admin")]` بدون تغییر کار می‌کند.

اگر نقش‌ها را در پایگاه دادهٔ خودتان همگام می‌کنید، **روی نام تطبیق ندهید** — روی `SourcePrimaryKey` تطبیق دهید:

<div dir="ltr">

```csharp
IReadOnlyList<BirSignRole> roles = identity.GetBirSignRoles();
```

</div>

فهرست کامل Claimها: [[Claims Reference]].

## گام بعدی

<div dir="ltr">

| اگر می‌خواهید… | بروید به |
| --- | --- |
| کاربر را در پایگاه دادهٔ خودتان ذخیره کنید | [[Advanced Configuration (NetFramework)]] |
| نقش‌ها، Claimها یا کاربران را به بیرساین بفرستید | [[Management APIs]] |
| تغییرات چارت سازمانی را دریافت کنید | [[Webhooks]] |
| خطایی را عیب‌یابی کنید | [[Troubleshooting]] |

</div>

</div>

- [OrganizationType در چارت و وب‌هوک، نسخه 6.0.3](Organization-Type-Chart-Contract)

