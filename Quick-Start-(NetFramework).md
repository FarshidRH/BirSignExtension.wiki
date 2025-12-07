<div dir="rtl">

# راه‌اندازی سریع — اتصال پروژه‌های ‪.‬NET Framework به سامانه احراز هویت بیرساین

این راهنما مراحل لازم برای اتصال سریع برنامه‌های وب مبتنی بر **‪.‬NET Framework** به سامانهٔ SSO سازمانی **بیرساین** را توضیح می‌دهد. با طی این مراحل، فرایند ورود، ثبت‌نام، خروج و دریافت نقش‌ها و Claimهای کاربر به‌طور کامل از طریق بیرساین مدیریت خواهد شد.

## ۱. نصب پکیج NuGet

برای فعال‌سازی اتصال آسان به بیرساین، ابتدا پکیج زیر را به پروژه اضافه کنید:

<div dir="ltr">

```bat
PM> Install-Package MapIdeaHub.BirSign.NetFrameworkExtension
```

</div>

این پکیج شامل تمام پیکربندی‌های OIDC و متدهای الحاقی لازم برای یکپارچه‌سازی سریع است.

## ۲. افزودن تنظیمات بیرساین به Web.config

در فایل `Web.config` آیتم‌های زیر را به بخش ‍‍`appSettings` اضافه کنید:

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

**نکته:**

* گزینهٔ `IsUse` برای سوییچ بین حالت ورود محلی (Local Identity) و SSO بیرساین استفاده می‌شود.
* `ClientId` و `ClientSecret` برای هر نرم‌افزار یکتا بوده و توسط ادمین سامانه بیرساین به شما تحویل داده خواهد شد.
* در `RedirectUri` و `PostLogoutRedirectUri` مقدار `<your_base_address>` را با آدرس دامنه نرم‌افزار خود جایگزین کنید.

## ۳. فعال‌سازی احراز هویت بیرساین در کلاس Startup

متد الحاقی زیر در پکیج NetFrameworkExtension ارائه شده و پیکربندی کامل OIDC را انجام می‌دهد:

<div dir="ltr">

```csharp
public static IAppBuilder UseBirSignAuthentication(
    this IAppBuilder app,
    Func<ClaimsIdentity, Task> manageUser = null,
    Action<OpenIdConnectAuthenticationOptions> optionsConfigurator = null)
```

</div>

به کلاس `Startup` قطعه کد زیر را اضافه کنید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    app.UseBirSignAuthentication();
}
```

</div>

این کد به‌طور خودکار فرایند اتصال به بیرساین را فعال می‌کند.

## ۴. هدایت کاربر به صفحهٔ ورود بیرساین در متد Login

در صورتی که SSO فعال باشد، صفحهٔ لاگین داخلی نباید نمایش داده شود.

در ابتدای متد `Login` کد زیر را قرار دهید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    return Redirect(BirSignConstants.LoginUri);
}
```

</div>

## ۵. هدایت کاربر به صفحه ثبت‌نام بیرساین در متد Register

برای غیرفعال کردن ثبت‌نام داخلی و هدایت کاربر به ثبت‌نام SSO، در ابتدای متد `Register` کد زیر را قرار دهید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    return Redirect(BirSignSettings.RegisterUri);
}
```

</div>

## ۶. فعال‌سازی خروج یکپارچه (Single Logout) در متد LogOff

برای خروج کامل از بیرساین و حذف کوکی‌های محلی، در ابتدای متد `LogOff` کد زیر را اضافه کنید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    AuthenticationManager.SignOut(DefaultAuthenticationTypes.ApplicationCookie);

    AuthenticationManager.SignOut(
        new AuthenticationProperties { RedirectUri = Url.Action("Index", "Home") },
        BirSignConstants.AuthenticationType);

    return new HttpUnauthorizedResult();
}
```

</div>

این کد کاربر را وارد جریان استاندارد OIDC Front-Channel Logout می‌کند.

## ۷. دسترسی به نقش‌ها و Claimهای کاربر

پس از انجام تنظیمات بالا:

* ورود کاربر کاملاً از طریق بیرساین انجام می‌شود.
* تمام claimها و نقش‌های کاربر داخل `User.Identity` موجود خواهند بود.
* پکیج NetFrameworkExtension به‌صورت خودکار Claimsهای دریافت‌شده از بیرساین را پردازش و در قالب قابل استفاده در پروژه اعمال می‌کند.

بنابراین تمام بخش‌های سیستم که قبلاً بر اساس کاربران محلی کار می‌کردند، بدون نیاز به تغییر اساسی همچنان کار خواهند کرد.

## پایان

اکنون پروژهٔ ‪.‬NET Framework شما به‌طور کامل به سامانهٔ احراز هویت یکپارچهٔ بیرساین متصل شده است.

در صورت نیاز به پیکربندی‌های پیشرفته‌تر (مانند مدیریت کاربر، شخصی‌سازی Claims، تغییر جریان OIDC، یا اتصال به APIها)، صفحات بعدی همین Wiki را مشاهده کنید.

</div>

