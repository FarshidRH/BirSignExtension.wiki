<div dir="rtl">

# پیکربندی‌های پیشرفته — ‪.‬NET Framework

این صفحه سناریوهایی فراتر از [[Quick Start (NetFramework)]] را پوشش می‌دهد:

* ذخیرهٔ کاربر در پایگاه دادهٔ خودتان (`manageUser`)
* سفارشی‌سازی جریان OIDC (`optionsConfigurator`)
* خروج Back-Channel در Web Farm

> **تفاوت بنیادی با نسخهٔ ‪.‬NET Core:** اینجا پارامتری معادل `signInScheme` وجود ندارد. `UseBirSignAuthentication` همیشه `SignInAsAuthenticationType = DefaultAuthenticationTypes.ApplicationCookie` می‌گذارد، یعنی نشست همیشه روی کوکی خود برنامه ساخته می‌شود. این همان چیزی است که یک برنامهٔ ASP.NET Identity روی OWIN می‌خواهد، پس مسئلهٔ بازنویسی Schemeها که در نسخهٔ Core وجود دارد، اینجا پیش نمی‌آید.

## ۱. ذخیره‌سازی کاربر محلی — `manageUser`

<div dir="ltr">

```csharp
Func<ClaimsIdentity, Task> manageUser
```

</div>

توجه کنید که برخلاف نسخهٔ Core، این Delegate پارامتر `IServiceProvider` **نمی‌گیرد**؛ سرویس‌ها را از `HttpContext.Current` و OWIN Context بردارید.

<div dir="ltr">

```csharp
app.UseBirSignAuthentication(
    manageUser: UserHelper.EnsureUserExistsAsync);
```

</div>

<div dir="ltr">

```csharp
public class UserHelper
{
    public static async Task EnsureUserExistsAsync(ClaimsIdentity identity)
    {
        var userManager = HttpContext.Current.GetOwinContext()
            .GetUserManager<ApplicationUserManager>();

        ApplicationUser user = await userManager.FindByNameAsync(identity.Name);

        if (user == null)
        {
            user = new ApplicationUser()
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

این Callback داخل `SecurityTokenValidated` و **در هر ورود** اجرا می‌شود، نه فقط بار اول — پس جای مناسبی است برای تازه‌سازی فیلدهایی که بیرساین صاحبشان است.

## ۲. سفارشی‌سازی OIDC — `optionsConfigurator`

<div dir="ltr">

```csharp
Action<OpenIdConnectAuthenticationOptions> optionsConfigurator
```

</div>

<div dir="ltr">

```csharp
app.UseBirSignAuthentication(
    optionsConfigurator: options =>
    {
        options.Scope = OpenIdConnectScope.OpenIdProfile + " address";
        options.UseTokenLifetime = true;
    });
```

</div>

> ⚠️ **`Notifications` را با یک شیء تازه جایگزین نکنید.** بسته در آن `SecurityTokenValidated` (نگاشت Claimهای `MPI_` به نقش و فراخوانی `manageUser`) و `RedirectToIdentityProvider` (فعال‌سازی PAR) را تنظیم می‌کند. اگر یک `OpenIdConnectAuthenticationNotifications` تازه بسازید، هر دو از بین می‌روند و علامتش این است که کاربر وارد می‌شود ولی هیچ نقشی ندارد.
>
> اگر لازم است رفتاری اضافه کنید، Delegate موجود را نگه دارید و آن را صدا بزنید:

<div dir="ltr">

```csharp
optionsConfigurator: options =>
{
    var inner = options.Notifications.SecurityTokenValidated;
    options.Notifications.SecurityTokenValidated = async n =>
    {
        await inner(n);
        // کار شما
    };
}
```

</div>

> ⚠️ **`address` را تا وقتی مدیر بیرساین آن اسکوپ را به Client نداده اضافه نکنید.** اسکوپی که Client مجاز به آن نیست نادیده گرفته نمی‌شود؛ کل درخواست رد می‌شود و هیچ‌کس نمی‌تواند وارد شود.

## ۳. خروج Back-Channel در Web Farm

بسته `sub` باطل‌شده را در `MemoryCache.Default` با کلید `RevokedUser_{sub}` نگه می‌دارد و یک Middleware در OWIN در هر درخواست آن را بررسی می‌کند.

این حافظه **درون‌فرآیندی** است. در دو حالت کافی نیست:

* **Recycle شدن Application Pool** علامت‌ها را پاک می‌کند و نشست‌های باطل‌شده دوباره معتبر می‌شوند؛
* **چند سرور پشت Load Balancer** — اعلان خروج فقط به یکی می‌رسد و بقیه چیزی نمی‌دانند.

راه‌حل، جایگزینی این انبار با یک انبار مشترک (پایگاه داده یا Redis) است. اکشن `BackChannelLogout` را در کنترلر خودتان بازنویسی کنید و به‌جای `MemoryCache.Default`، `sub` را در انبار مشترک ثبت کنید؛ سپس یک Middleware مشابه بنویسید که همان انبار را بخواند.

منطق اعتبارسنجی توکن خروج باید سه چیز را بررسی کند: امضا و صادرکننده، **نبودِ** `nonce`، و **بودنِ** Claim نوع `events`. توضیح کامل و نمونهٔ کد در [[Advanced Configuration (NetCore)]] آمده و منطق آن مستقل از پلتفرم است.

> **بیرساین دو اعلان می‌فرستد و اولی Claim نوع `events` ندارد** — پس یک `400` و بلافاصله یک `200` در لاگ، رفتار طبیعی است، نه ایراد.

## ۴. AntiForgery

`UseBirSignAuthentication` مقدار `AntiForgeryConfig.UniqueClaimTypeIdentifier` را برابر `NameClaimType` تنظیم می‌کند (یعنی `name`). این کار لازم است تا `@Html.AntiForgeryToken()` با Claimهای بیرساین کار کند؛ بدون آن، ASP.NET دنبال `NameIdentifier` می‌گردد که در توکن بیرساین لزوماً یکتا نیست و خطای «claim of type ... was not present» می‌دهد.

اگر خودتان این مقدار را جای دیگری تنظیم می‌کنید، توجه کنید که فراخوانی بسته آن را بازنویسی می‌کند — پس تنظیم خودتان را **بعد از** آن بگذارید.

## ۵. Webhookها

پارامترهای `webhookUrl` و `webhookHandler` تغییرات چارت سازمانی را دریافت می‌کنند. صفحهٔ جداگانه: [[Webhooks]].

## ۶. ارسال به بیرساین

`IdsService` در `SharedKernel` است و در هر دو پلتفرم یکسان کار می‌کند. در ‪.‬NET Framework آن را دستی بسازید:

<div dir="ltr">

```csharp
public class BirSignManageController : Controller
{
    private readonly IdsService _idsService = new IdsService(
        ConfigurationManager.AppSettings["BirSign:Authority"],
        ConfigurationManager.AppSettings["BirSign:ApiUri"],
        ConfigurationManager.AppSettings["BirSign:ClientId"],
        ConfigurationManager.AppSettings["BirSign:ClientSecret"]);

    public async Task<ActionResult> SendRoles()
    {
        // ...
    }
}
```

</div>

جزئیات کامل، فیلدها و دام‌ها: [[Management APIs]].

</div>
