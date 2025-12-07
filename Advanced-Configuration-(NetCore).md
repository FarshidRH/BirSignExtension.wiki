<div dir="rtl">

# **پیکربندی‌های پیشرفته (‪.‬NET Core)**

در این بخش قابلیت‌های پیشرفتهٔ اتصال به بیرساین در نرم‌افزارهای مبتنی بر **ASP.NET Core** معرفی شده‌اند. این قابلیت‌ها در مواقعی استفاده می‌شوند که:

* نیاز به **ذخیرهٔ کاربران پس از ورود (Local User Storage)** وجود دارد
* نیاز به ذخیره یا همسان‌سازی **نقش‌ها و Claimهای محلی** وجود دارد
* نیاز به **شخصی‌سازی تنظیمات OIDC** وجود دارد
* نیاز به **ارسال نقش‌های محلی به بیرساین** یا مدیریت نقش‌ها وجود دارد

## ذخیره‌سازی کاربر به صورت محلی (Local User Storage)

در برخی سناریوها لازم است اطلاعات کاربر پس از لاگین در پایگاه داده سیستم شما ذخیره شود؛ برای مثال:

* سیستم Audit و ثبت عملیات
* وجود جداول مرتبط مانند سفارشات، تراکنش‌ها، پروفایل کاربران
* نیاز به همسان‌سازی نقش‌ها و دسترسی‌ها

برای این منظور در پکیج NetCoreExtension یک پارامتر اختیاری در متد الحاقی ‍‍`AddBirSignAuthentication` معرفی شده است:

<div dir="ltr">

```csharp
Func<IServiceProvider, ClaimsIdentity, Task>? manageUser
```

</div>

چنانچه قصد دارید کاربر بعد از ورود در سیستم شما ذخیره شود، به‌جای خط زیر:

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(builder.Configuration);
```

</div>

باید از نمونه زیر استفاده کنید:

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(
    builder.Configuration,
    manageUser: UserHelper.EnsureUserExistsAsync);
```

</div>

نمونهٔ کامل کلاس `UserHelper`:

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
                Name = identity.Claims.FirstOrDefault(c => c.Type == "MPH_name")?.Value ?? "",
                Family = identity.Claims.FirstOrDefault(c => c.Type == "MPH_family")?.Value ?? "",
                BirthDay = identity.Claims.FirstOrDefault(c => c.Type == "MPH_birthdate")?.Value ?? "",
                Email = identity.Claims.FirstOrDefault(c => c.Type == "MPH_email")?.Value ?? "",
                PhoneNumber = identity.Claims.FirstOrDefault(c => c.Type == "MPH_phonenumber")?.Value ?? "",
                NationalCode = identity.Name,
                UserName = identity.Name
            };

            await userManager.CreateAsync(user);
        }
    }
}
```

</div>

این متد تنها زمانی اجرا می‌شود که کاربر لاگین کند.

## تغییر تنظیمات ‫OIDC‬ (Customize OpenIdConnect Options)

در برخی شرایط لازم است تنظیمات پیش‌فرض بیرساین برای OIDC سفارشی‌سازی شود؛ مثلاً:

* اضافه کردن Scopes جدید
* تنظیم ResponseType
* تغییر Callback Path
* اضافه‌کردن Claimهای سفارشی

پارامتر اختیاری زیر برای همین منظور در متد الحاقی ‍‍`AddBirSignAuthentication` ارائه شده است:

<div dir="ltr">

```csharp
Action<OpenIdConnectOptions>? optionsConfigurator
```

</div>

نمونهٔ استفاده:

<div dir="ltr">

```csharp
builder.Services.AddBirSignAuthentication(
    builder.Configuration,
    optionsConfigurator: options =>
    {
        options.Scope.Add("offline_access");
        options.SaveTokens = true;
    });
```

</div>

## ارسال نقش‌های محلی به بیرساین

اگر سیستم شما نقش‌های محلی دارد اما می‌خواهید این نقش‌ها در بیرساین نیز قابل استفاده باشند یا به نحو دیگری در بیرساین ثبت شوند، سرویس زیر در پکیج NetCoreExtension فراهم شده است:

<div dir="ltr">

```csharp
IdsService.SendRolesAsync
```

</div>

نمونهٔ استفاده در یک کنترلر:

<div dir="ltr">

```csharp
public class BirSignManageController(
    IdsService idsService,
    RoleManager<IdentityRole> roleManager) : Controller
{
    private readonly IdsService _idsService = idsService;
    private readonly RoleManager<IdentityRole> _roleManager = roleManager;

    public async Task<ActionResult> SendRoles()
    {
        var roles = await _roleManager.Roles
            .AsNoTracking()
            .Select(x => new RoleInfo
            {
                Name = x.Name,
                SourcePrimaryKey = x.Id,
            })
            .ToListAsync();

        foreach (var role in roles)
        {
            switch (role.Name)
            {
                case "Admin":
                    role.IsPublicForAll = false;
                    role.IsPublicForOrganUsers = false;
                    role.Description = "دسترسی ادمین برای مدیریت کامل سیستم";
                    break;

                case "User":
                    role.IsPublicForAll = true;
                    role.IsPublicForOrganUsers = false;
                    role.Description = "دسترسی عمومی برای کاربران عادی سامانه";
                    break;

                default:
                    throw new NotImplementedException(
                        $"The role of '{role.Name}' is not defined in the system.");
            }
        }

        var result = await _idsService.SendRolesAsync(new RoleRequest { Roles = roles });
        return Json(result);
    }
}
```

</div>

برای استفاده از متد `SendRolesAsync` باید سرویس `IdsService` در DI ثبت شود:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(builder.Configuration))
{
    builder.Services.AddScoped(sp =>
    {
        var config = builder.Configuration.GetSection("BirSign");
        var authorityUri = config["Authority"] 
            ?? throw new InvalidOperationException("BirSign:Authority is not configured.");
        var birSignApiUri = config["ApiUri"] 
            ?? throw new InvalidOperationException("BirSign:ApiUri is not configured.");
        var clientId = config["ClientId"] 
            ?? throw new InvalidOperationException("BirSign:ClientId is not configured.");
        var clientSecret = config["ClientSecret"] 
            ?? throw new InvalidOperationException("BirSign:ClientSecret is not configured.");

        return new IdsService(authorityUri, birSignApiUri, clientId, clientSecret);
    });
}
```

</div>

</div>
