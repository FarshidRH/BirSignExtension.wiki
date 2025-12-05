<div dir="rtl">

# راه‌اندازی سریع — اتصال پروژه‌های ‪.‬NET (Core) به سامانه احراز هویت بیرساین

این راهنما مراحل لازم برای اتصال سریع برنامه‌های وب مبتنی بر **‪.‬NET (Core)** به سامانهٔ SSO سازمانی **بیرساین** را توضیح می‌دهد. با طی این مراحل، فرایند ورود، ثبت‌نام، خروج و دریافت نقش‌ها و Claimهای کاربر به‌طور کامل از طریق بیرساین مدیریت خواهد شد.

---

## ۱. نصب پکیج NuGet

برای فعال‌سازی اتصال آسان به بیرساین، ابتدا پکیج زیر را به پروژه اضافه کنید:

<div dir="ltr">

```bat
dotnet add package MapIdeaHub.BirSign.NetCoreExtension
```

</div>

این پکیج شامل تمام پیکربندی‌های OIDC و متدهای الحاقی لازم برای یکپارچه‌سازی سریع است.

---

## ۲. افزودن تنظیمات بیرساین به appsettings.json

در فایل `appsettings.json` بخش زیر را اضافه کنید:

<div dir="ltr">

```json
"BirSign": {
  "IsUse": true,
  "ClientId": "<your_client_id>",
  "ClientSecret": "<your_client_secret>",
  "Authority": "https://sso.urmia.ir",
  "ApiUri": "https://ssoapi.urmia.ir",
  "RedirectUri": "/BirSignIn",
  "LogoutRedirectUri": "/BirSign/FrontChannelLogout",
  "PostLogoutRedirectUri": "/BirSignOut-Callback"
}
```

</div>

**نکته:**

* گزینهٔ `IsUse` برای سوییچ بین حالت ورود محلی (Local Identity) و SSO بیرساین استفاده می‌شود.
* `ClientId` و `ClientSecret` برای هر نرم‌افزار یکتا بوده و توسط ادمین سامانه بیرساین به شما تحویل داده خواهد شد.

---

## ۳. فعال‌سازی احراز هویت بیرساین در Program.cs

متد الحاقی زیر در پکیج NetCoreExtension ارائه شده و پیکربندی کامل OIDC را انجام می‌دهد:

<div dir="ltr">

```csharp
public static IServiceCollection AddBirSignAuthentication(
    this IServiceCollection services,
    IConfiguration configuration,
    Func<IServiceProvider, ClaimsIdentity, Task>? manageUser = null,
    Action<OpenIdConnectOptions>? optionsConfigurator = null)
```

</div>

در فایل `Program.cs` قطعه کد زیر را اضافه کنید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(builder.Configuration))
{
    builder.Services.AddBirSignAuthentication(builder.Configuration);
}
```

</div>

این کد به‌طور خودکار فرایند اتصال به بیرساین را فعال می‌کند.

---

## ۴. هدایت کاربر به صفحهٔ ورود بیرساین در متد Login

در صورتی که SSO فعال باشد، صفحهٔ لاگین داخلی نباید نمایش داده شود.

در ابتدای متد Login کد زیر را قرار دهید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(_configuration))
{
    return Redirect(BirSignConstants.LoginUri);
}
```

</div>

---

## ۵. هدایت کاربر به صفحه ثبت‌نام بیرساین در متد Register

برای غیرفعال کردن ثبت‌نام داخلی و هدایت کاربر به ثبت‌نام SSO، در ابتدای متد Register کد زیر را قرار دهید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(_configuration))
{
    return Redirect(BirSignSettings.RegisterUri);
}
```

</div>

---

## ۶. فعال‌سازی خروج یکپارچه (Single Logout) در متد Logout

برای خروج کامل از بیرساین و حذف کوکی‌های محلی، در ابتدای متد Logout کد زیر را اضافه کنید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(_configuration))
{
    await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);

    return SignOut(
        new AuthenticationProperties { RedirectUri = Url.Action("Index", "Home") },
        BirSignConstants.AuthenticationType);
}
```

</div>

این کد کاربر را وارد جریان استاندارد OIDC Front-Channel Logout می‌کند.

---

## ۷. دسترسی به نقش‌ها و Claimهای کاربر

پس از انجام تنظیمات بالا:

* ورود کاربر کاملاً از طریق بیرساین انجام می‌شود.
* تمام claimها و نقش‌های کاربر داخل `User.Identity` موجود خواهند بود.
* پکیج NetCoreExtension به‌صورت خودکار Claimsهای دریافت‌شده از بیرساین را پردازش و در قالب قابل استفاده در پروژه اعمال می‌کند.

بنابراین تمام بخش‌های سیستم که قبلاً بر اساس کاربران محلی کار می‌کردند، بدون نیاز به تغییر اساسی همچنان کار خواهند کرد.

---

## پایان

اکنون پروژهٔ ‪.‬NET (Core) شما به‌طور کامل به سامانهٔ احراز هویت یکپارچهٔ بیرساین متصل شده است.

در صورت نیاز به پیکربندی‌های پیشرفته‌تر (مانند مدیریت کاربر، شخصی‌سازی Claims، تغییر جریان OIDC، یا اتصال به APIها)، صفحات بعدی همین Wiki را مشاهده کنید.

</div>

