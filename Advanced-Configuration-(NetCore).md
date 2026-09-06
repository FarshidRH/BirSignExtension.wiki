<div dir="rtl">

# پیکربندی‌های پیشرفته — ‪.‬NET Core

این صفحه سناریوهایی را پوشش می‌دهد که فراتر از [[Quick Start (NetCore)]] هستند:

* هم‌زیستی با **ASP.NET Core Identity** (`signInScheme`)
* ذخیرهٔ کاربر در پایگاه دادهٔ خودتان (`manageUser`)
* سفارشی‌سازی جریان OIDC (`optionsConfigurator`)
* پیاده‌سازی اختصاصی خروج Back-Channel

## ۱. هم‌زیستی با ASP.NET Core Identity — `signInScheme`

### مسئله

`AddBirSignAuthentication` در حالت پیش‌فرض، `services.AddAuthentication(...)` را **دوباره** صدا می‌زند و `DefaultScheme` و `DefaultSignInScheme` را به Cookie Scheme خودش می‌دهد.

در برنامه‌ای که خودش صاحب کوکی است — هر چیزی که روی ASP.NET Core Identity بنا شده — نتیجه این است که هر `[Authorize]` در برنامه به **کوکی اشتباه** نگاه می‌کند. علامت بیرونی‌اش گیج‌کننده است: ورود موفق به‌نظر می‌رسد، اما کاربر در صفحهٔ بعد خارج است.

### راه‌حل

پارامتر `signInScheme` را پاس دهید. بسته آنگاه **فقط Handler‌ِ OpenID Connect** را اضافه می‌کند و Schemeهای پیش‌فرض را دست نمی‌زند:

<div dir="ltr">

```csharp
builder.Services.AddIdentity<User, Role>().AddSignInManager<SignInManager>();

if (BirSignSettings.IsUseBirSign(builder.Configuration))
{
    builder.Services.AddBirSignAuthentication(
        builder.Configuration,
        signInScheme: IdentityConstants.ExternalScheme);
}
```

</div>

`IdentityConstants.ExternalScheme` مقدار متعارف است: بیرساین به یک **Provider ورود خارجی** پشت Identity تبدیل می‌شود، دقیقاً مثل Google یا Microsoft.

> این پارامتر از نسخهٔ **5.0.0** اضافه شده است. پیش از آن تنها راه‌حل، بازنویسی دوبارهٔ `AuthenticationOptions` **پس از** فراخوانی بسته بود (چون Callbackهای `Configure` به ترتیب ثبت اجرا می‌شوند). اگر روی نسخهٔ قدیمی‌تر گیر کرده‌اید:

<div dir="ltr">

```csharp
builder.Services.Configure<AuthenticationOptions>(o =>
{
    o.DefaultScheme = IdentityConstants.ApplicationScheme;
    o.DefaultSignInScheme = IdentityConstants.ExternalScheme;
});
```

</div>

### آنچه در این حالت بر عهدهٔ شماست

با پاس دادن `signInScheme`، بسته دیگر نشست را کامل نمی‌کند. الگوی استاندارد Identity را خودتان می‌نویسید:

<div dir="ltr">

```csharp
[HttpGet("challenge")]
[AllowAnonymous]
public IActionResult Challenge(string? next)
{
    var properties = _signInManager.ConfigureExternalAuthenticationProperties(
        BirSignConstants.AuthenticationType,
        Url.Action(nameof(Complete), new { next }));

    return Challenge(properties, BirSignConstants.AuthenticationType);
}

[HttpGet("complete")]
[AllowAnonymous]
public async Task<IActionResult> Complete(string? next)
{
    var info = await _signInManager.GetExternalLoginInfoAsync();
    if (info is null) { return Redirect("/?error=external_login_failed"); }

    // 1) با ProviderKey کاربر را پیدا کنید، وگرنه بسازید و AddLoginAsync کنید
    // 2) نقش‌ها را از info.Principal همگام کنید
    // 3) SignInManager.SignInAsync
    // 4) به برنامه بازگردید — next را با Url.IsLocalUrl اعتبارسنجی کنید
}
```

</div>

> ⚠️ **`next` را حتماً با `Url.IsLocalUrl` بررسی کنید.** بدون آن، `challenge?next=https://evil.example` یک Open Redirect از داخل جریان ورود است.

> ⚠️ **`SignInManager.SignInAsync` متد `PreSignInCheck` را اجرا نمی‌کند.** یعنی `IUserConfirmation` و بررسی «آیا این حساب فعال است؟» — که مسیر ورود با رمز را محافظت می‌کند — در این مسیر دور زده می‌شود. اگر مفهومی مثل «حساب غیرفعال» دارید، باید **صریحاً** پیش از `SignInAsync` بررسی‌اش کنید.

## ۲. ذخیره‌سازی کاربر محلی — `manageUser`

اگر لازم است کاربر پس از ورود در پایگاه دادهٔ شما ذخیره شود — برای Audit، کلید خارجی از جداول دیگر، یا همگام‌سازی نقش‌ها:

<div dir="ltr">

```csharp
Func<IServiceProvider, ClaimsIdentity, Task>? manageUser
```

</div>

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(
    builder.Configuration,
    manageUser: UserHelper.EnsureUserExistsAsync);
```

</div>

<div dir="ltr">

```csharp
public class UserHelper
{
    public static async Task EnsureUserExistsAsync(
        IServiceProvider serviceProvider, ClaimsIdentity identity)
    {
        var userManager = serviceProvider.GetRequiredService<UserManager<ApplicationUser>>();
        ApplicationUser? user = await userManager.FindByNameAsync(identity.Name!);

        if (user is null)
        {
            user = new()
            {
                Name = identity.FindFirst("MPH_name")?.Value ?? "",
                Family = identity.FindFirst("MPH_family")?.Value ?? "",
                BirthDay = identity.FindFirst("MPH_birthdate")?.Value ?? "",
                Email = identity.FindFirst("MPH_email")?.Value ?? "",
                PhoneNumber = identity.FindFirst("MPH_phonenumber")?.Value ?? "",
                NationalCode = identity.Name,
                UserName = identity.Name
            };

            await userManager.CreateAsync(user);
        }
    }
}
```

</div>

این Callback داخل رویداد `OnTokenValidated` و **در هر ورود** اجرا می‌شود، نه فقط بار اول. پس جای مناسبی است برای تازه‌سازی فیلدهایی که بیرساین صاحب آن‌هاست (نام، جنسیت) — همان‌هایی که به‌هرحال بازنویسی می‌شوند.

> `serviceProvider` اینجا `HttpContext.RequestServices` است، پس سرویس‌های Scoped در دسترس‌اند. اگر کار سنگینی انجام می‌دهید، به یاد داشته باشید که این کد **در مسیر ورود کاربر** اجرا می‌شود و تأخیرش را کاربر حس می‌کند.

## ۳. سفارشی‌سازی OIDC — `optionsConfigurator`

<div dir="ltr">

```csharp
Action<OpenIdConnectOptions>? optionsConfigurator
```

</div>

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(
    builder.Configuration,
    optionsConfigurator: options =>
    {
        options.Scope.Add(OpenIdConnectScope.Address);
        options.SaveTokens = true;
    });
```

</div>

### ⚠️ هرگز یک `OpenIdConnectEvents` تازه اختصاص ندهید

<div dir="ltr">

```csharp
// ❌ اشتباه — هر چیزی که بسته تنظیم کرده پاک می‌شود
options.Events = new OpenIdConnectEvents { OnRedirectToIdentityProvider = ... };
```

</div>

بسته در `Events` رویداد `OnTokenValidated` را تنظیم می‌کند — همان که Claimهای `MPI_` را به نقش تبدیل می‌کند و `manageUser` را صدا می‌زند — و روی `net8.0` رویداد `OnRedirectToIdentityProvider` را هم برای PAR. اختصاص یک شیء تازه، هر دو را از بین می‌برد و علامتش این است که کاربر وارد می‌شود ولی هیچ نقشی ندارد.

روش درست، **زنجیر کردن** به Delegate موجود است:

<div dir="ltr">

```csharp
optionsConfigurator: options =>
{
    var inner = options.Events.OnRedirectToIdentityProvider;
    options.Events.OnRedirectToIdentityProvider = async context =>
    {
        await inner(context);            // ابتدا کار بسته
        // سپس تغییر شما
    };
}
```

</div>

### وقتی مرورگر برنامه را روی Origin دیگری می‌بیند

اگر جلوی برنامه یک Proxy است که هدر `Host` را بازنویسی می‌کند (مثلاً Proxy توسعهٔ Vite)، Handler آدرس `redirect_uri` را بر اساس آنچه Kestrel می‌بیند می‌سازد — نه آنچه مرورگر می‌بیند. بیرساین همان آدرس را محترم می‌شمارد و کاربر جایی می‌رسد که برنامه‌ای در آن سرو نمی‌شود.

<div dir="ltr">

```csharp
var inner = options.Events.OnRedirectToIdentityProvider;
options.Events.OnRedirectToIdentityProvider = async context =>
{
    await inner(context);
    context.ProtocolMessage.RedirectUri = ToPublicUri(context.ProtocolMessage.RedirectUri, publicOrigin);
};
```

</div>

در محیط عملیاتی، به‌جای این کار **هدرهای Forwarded را درست پیکربندی کنید** (`UseForwardedHeaders` با `KnownProxies`/`KnownNetworks`). این بازنویسی دستی فقط برای محیط توسعه توجیه دارد.

> **دام مرتبط:** کوکی‌های `correlation` و `nonce` مقدار `SecurePolicy = SameAsRequest` دارند. اگر Kestrel درخواست را روی HTTPS ببیند ولی مرورگر روی HTTP باشد، این کوکی‌ها `Secure` نوشته می‌شوند و هرگز برنگردانده می‌شوند؛ ورود در Callback با `Correlation failed` شکست می‌خورد — که شبیه یک Client بدپیکربندی به‌نظر می‌رسد، نه کوکی حذف‌شده. در آن شرایط `SecurePolicy` و `SameSite` را با هم پایین بیاورید (`SameSite = None` فقط روی کوکی `Secure` پذیرفته می‌شود).

> **دام دیگر:** `localhost` و `127.0.0.1` از نظر مرورگر **دو Origin متفاوت‌اند**، هرچند به یک سوکت می‌رسند. اگر یکی را در تنظیمات و دیگری را در مرورگر باز کنید، همین خطای `Correlation failed` را می‌گیرید.

## ۴. خروج Back-Channel اختصاصی

سازوکار پیش‌فرض بسته (`IMemoryCache` با کلید `RevokedUser_{sub}`) در دو حالت کافی نیست:

* **بیش از یک Instance** — حافظه درون‌فرآیندی است و با Restart پاک می‌شود؛
* **برنامه کوکی خودش را صادر می‌کند** — کلید `sub` است و کوکی شما احتمالاً آن را حمل نمی‌کند.

در ASP.NET Core Identity راه‌حل تمیزتری هست: `UpdateSecurityStampAsync`. تغییر Security Stamp باعث می‌شود `SecurityStampValidator` — که `AddIdentity` خودش نصب می‌کند — نشست را در بررسی بعدی باطل کند. بدون حالت جدید، و در همهٔ Instanceها.

<div dir="ltr">

```csharp
[HttpPost("back-channel-logout")]
[AllowAnonymous]
public async Task<IActionResult> BackChannelLogoutAsync()
{
    var form = await Request.ReadFormAsync();
    var logoutToken = form["logout_token"].ToString();
    if (string.IsNullOrEmpty(logoutToken)) { return BadRequest(); }

    var subject = await ValidateLogoutTokenAsync(logoutToken);   // زیر را بخوانید
    if (subject is null) { return BadRequest(); }

    var user = await _userManager.FindByLoginAsync(BirSignConstants.AuthenticationType, subject);
    if (user is not null) { await _userManager.UpdateSecurityStampAsync(user); }

    return Ok();
}
```

</div>

اعتبارسنجی توکن خروج باید سه چیز را بررسی کند:

1. **امضا و صادرکننده** — با کلیدهای Discovery؛
2. **نبودِ `nonce`** — استاندارد آن را در توکن خروج ممنوع کرده است؛
3. **بودنِ Claim نوع `events`** با کلید `http://schemas.openid.net/event/backchannel-logout` — همین است که یک توکن خروج را از یک `id_token` بازپخش‌شده تشخیص می‌دهد.

> **بیرساین دو اعلان می‌فرستد و اولی Claim نوع `events` ندارد.** بنابراین در لاگ یک `400` و بلافاصله یک `200` می‌بینید، در هر خروج. این ایراد نیست. **این بررسی را برای ساکت کردن لاگ حذف نکنید** — نشست به‌هرحال بسته می‌شود، و همین اعتبارسنجی تنها چیزی است که میان این Endpoint و هرکسی که می‌تواند یک توکن به آن بفرستد ایستاده است.

> اگر ابطال فوری برایتان مهم است، `SecurityStampValidatorOptions.ValidationInterval` را کوتاه کنید؛ پیش‌فرض ۳۰ دقیقه است.

## ۵. Webhookها

پارامترهای `webhookUrl` و `webhookHandler` تغییرات چارت سازمانی را دریافت می‌کنند. صفحهٔ جداگانه: [[Webhooks]].

## ۶. ارسال به بیرساین

ثبت `IdsService` و ارسال نقش‌ها، Claimها و کاربران: [[Management APIs]].

</div>
