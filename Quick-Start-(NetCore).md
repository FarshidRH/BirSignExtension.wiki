<div dir="rtl">

# راه‌اندازی سریع — ‪.‬NET (Core)

این راهنما کوتاه‌ترین مسیر اتصال یک برنامهٔ **ASP.NET Core** به بیرساین است. در پایان، ورود، ثبت‌نام، خروج و دریافت نقش‌ها و Claimها به‌طور کامل از طریق بیرساین انجام می‌شود.

> پیش از شروع، [[BirSign Prerequisites]] را بخوانید و `ClientId`، `ClientSecret` و آدرس‌ها را در دست داشته باشید. بدون آن‌ها این راهنما تا مرحلهٔ آخر پیش می‌رود و بعد شکست می‌خورد.

## ۱. نصب پکیج

<div dir="ltr">

```bat
dotnet add package MapIdeaHub.BirSign.NetCoreExtension
```

</div>

پشتیبانی از `net8.0`، `net9.0`، `net10.0` و `net11.0` (از 6.1.0). بستهٔ `SharedKernel` (شامل DTOها و `IdsService`) به‌صورت خودکار نصب می‌شود.

## ۲. تنظیمات در appsettings.json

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

<div dir="ltr">

| کلید | توضیح |
| --- | --- |
| `IsUse` | سوییچ بین ورود محلی و SSO. کل بسته پشت این کلید غیرفعال می‌شود |
| `ClientId` / `ClientSecret` | از مدیر بیرساین. **Secret در محیط عملیاتی از متغیر محیطی** خوانده شود، نه از این فایل |
| `Authority` | میزبان صفحات ورود و Token Endpoint |
| `ApiUri` | میزبان APIهای مدیریتی — **میزبانی متفاوت از `Authority`** |
| `RedirectUri` | مسیری که کد Authorization به آن برمی‌گردد (`CallbackPath`) |
| `LogoutRedirectUri` | مسیر خروج Front-Channel (`RemoteSignOutPath`) |
| `PostLogoutRedirectUri` | مسیر بازگشت پس از خروج (`SignedOutCallbackPath`) |

</div>

سه مسیر آخر باید **دقیقاً** با آنچه در بیرساین ثبت شده یکی باشند و باید واقعاً به برنامهٔ شما برسند — نه به یک Fallback مثل `index.html`.

## ۳. فعال‌سازی در Program.cs

امضای کامل متد الحاقی:

<div dir="ltr">

```csharp
public static IServiceCollection AddBirSignAuthentication(
    this IServiceCollection services,
    IConfiguration configuration,
    Func<IServiceProvider, ClaimsIdentity, Task>? manageUser = null,
    Action<OpenIdConnectOptions>? optionsConfigurator = null,
    string? webhookUrl = "/api/birsign/webhook",
    Func<IServiceProvider, WebhookEvent, Task>? webhookHandler = null,
    string? signInScheme = null)
```

</div>

سادهٔ‌ترین حالت — بسته صاحب نشست است:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(builder.Configuration))
{
    builder.Services.AddBirSignAuthentication(builder.Configuration);
}
```

</div>

> ⚠️ **اگر برنامهٔ شما ASP.NET Core Identity دارد، همین‌جا متوقف شوید.** این فراخوانی `AddAuthentication` را دوباره صدا می‌زند و `DefaultScheme` و `DefaultSignInScheme` را به کوکی خودش می‌دهد؛ نتیجه آنکه هر `[Authorize]` در برنامه به کوکی اشتباه نگاه می‌کند و کاربران واردشده، خارج به‌نظر می‌رسند. در آن حالت باید `signInScheme` را پاس دهید — [[Advanced Configuration (NetCore)]].

بسته این‌ها را پیکربندی می‌کند: `ResponseType = code`، `UsePkce = true`، `ResponseMode = Query`، دریافت Claim از UserInfo Endpoint، اسکوپ‌های `openid` و `profile`، و **PAR** (روی ‪.‬NET 9 به بالا به‌صورت بومی، روی ‪.‬NET 8 با کمک `ParHelper`).

## ۴. در دسترس قرار دادن مسیرهای بیرساین

بسته یک `BirSignController` دارد که مسیرهای `/BirSign/Login` و `/BirSign/BackChannelLogout` را فراهم می‌کند. چون این کنترلر در **اسمبلی دیگری** قرار دارد، اگر مسیرها به `404` خوردند آن اسمبلی را به‌عنوان Application Part معرفی کنید:

<div dir="ltr">

```csharp
builder.Services
    .AddControllersWithViews()
    .AddApplicationPart(typeof(MapIdeaHub.BirSign.NetCoreExtension.Controllers.BirSignController).Assembly);
```

</div>

## ۵. ورود

در ابتدای اکشن `Login` خودتان:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(_configuration))
{
    return Redirect(BirSignConstants.LoginUri);   // "/BirSign/Login"
}
```

</div>

## ۶. ثبت‌نام، فراموشی رمز و پروفایل

سه آدرس زیر پس از فراخوانی `AddBirSignAuthentication` آمادهٔ استفاده‌اند:

<div dir="ltr">

```csharp
BirSignSettings.RegisterUri          // {Authority}/Account/Register
BirSignSettings.ForgotPasswordUri    // {Authority}/Account/ForgotPassword
BirSignSettings.ManageUri            // {Authority}/Manage
```

</div>

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(_configuration))
{
    return Redirect(BirSignSettings.RegisterUri);
}
```

</div>

> **لینک «رمز عبور را فراموش کرده‌اید؟» را جدی بگیرید.** کاربری که از طریق API (`SendUsersAsync`) در بیرساین ساخته می‌شود **بدون رمز عبور** ساخته می‌شود؛ تنها راه او برای گرفتن اولین رمز، همین صفحه است. جزئیات در [[Management APIs]].
>
> این سه مقدار از نسخهٔ **5.0.0** داخل خود `AddBirSignAuthentication` مقداردهی می‌شوند. در نسخه‌های پیش از آن، `RegisterUri` تا اولین Challenge مقدار `null` داشت — یعنی دقیقاً وقتی که صفحهٔ ورود می‌خواست آن را نمایش دهد.

## ۷. خروج یکپارچه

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

خط اول کوکی محلی را پاک می‌کند و خط دوم کاربر را وارد جریان End-Session بیرساین می‌کند تا نشست مرکزی هم بسته شود. اگر فقط خط دوم را بنویسید، کاربر از بیرساین خارج می‌شود اما کوکی محلی باقی می‌ماند.

> در حالت `signInScheme` (وقتی برنامه صاحب نشست است) نام Scheme در خط اول با نام Scheme برنامهٔ شماست، نه `CookieAuthenticationDefaults`.

## ۸. خروج Back-Channel

در حالت پیش‌فرض، بسته این را خودکار مدیریت می‌کند: اکشن `BackChannelLogout` توکن خروج را اعتبارسنجی می‌کند و `sub` را برای ۲۴ ساعت در `IMemoryCache` با کلید `RevokedUser_{sub}` علامت می‌زند؛ رویداد `OnValidatePrincipal` کوکی در هر درخواست بعدی آن را می‌بیند و نشست را باطل می‌کند.

> **دو محدودیت که باید بدانید:** این حافظه **درون‌فرآیندی** است — با Restart پاک می‌شود و بین چند Instance مشترک نیست. همچنین کلید آن `sub` است، پس اگر برنامهٔ شما کوکی خودش را صادر می‌کند و `sub` را در آن نگه نمی‌دارد، این سازوکار کار نمی‌کند. در هر دو حالت، مسیر درست پیاده‌سازی Endpoint اختصاصی است — [[Advanced Configuration (NetCore)]].

## ۹. دسترسی به نقش‌ها و Claimها

پس از ورود، همهٔ Claimهای کاربر در `User.Identity` موجود است. بسته به‌صورت خودکار هر Claim با نوع `MPI_*` را به یک Claim از نوع `role` تبدیل می‌کند، بنابراین این کد کار می‌کند:

<div dir="ltr">

```csharp
[Authorize(Roles = "Admin")]
public IActionResult AdminPanel() => View();
```

</div>

> ⚠️ **اما اگر نقش‌ها را در پایگاه دادهٔ خودتان همگام می‌کنید، روی نام تطبیق ندهید.** مقدار Claim، *نام نمایشی* نقش است که مدیر بیرساین هر لحظه می‌تواند تغییرش دهد و آن تغییر بی‌سروصدا مجوزدهی شما را می‌شکند. شناسهٔ پایدار، `SourcePrimaryKey` است که در **نوع** Claim قرار دارد:

<div dir="ltr">

```csharp
IReadOnlyList<BirSignRole> roles = identity.GetBirSignRoles();
// roles[0].SourcePrimaryKey  → کلیدی که خودتان ثبت کرده‌اید (پایدار)
// roles[0].Name              → نام نمایشی (قابل تغییر)
```

</div>

فهرست کامل Claimها و معنای هرکدام: [[Claims Reference]].

## گام بعدی

<div dir="ltr">

| اگر می‌خواهید… | بروید به |
| --- | --- |
| کاربر را در پایگاه دادهٔ خودتان ذخیره کنید | [[Advanced Configuration (NetCore)]] |
| با ASP.NET Core Identity هم‌زیستی کنید | [[Advanced Configuration (NetCore)]] |
| نقش‌ها، Claimها یا کاربران را به بیرساین بفرستید | [[Management APIs]] |
| تغییرات چارت سازمانی را دریافت کنید | [[Webhooks]] |
| خطایی را عیب‌یابی کنید | [[Troubleshooting]] |

</div>

</div>

- [OrganizationType در چارت و وب‌هوک، نسخه 6.0.3](Organization-Type-Chart-Contract)
