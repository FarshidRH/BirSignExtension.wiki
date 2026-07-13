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

        // تعریف ویژگی‌ها (Claims) و وابستگی نقش‌ها/ویژگی‌ها به یکدیگر
        var claims = new List<ClaimInfo>
        {
            new()
            {
                ClaimType = "AllowedLocations",
                Description = "سالن‌های مجاز دسترسی",
                ValueType = ClaimValueType.PredefinedList,
                PredefinedValues = new List<string> { "salon1", "salon2" },
                DependentRoles = new List<string> { "User" } // نقش‌های وابسته
            },
            new()
            {
                ClaimType = "IsVIPChecker",
                Description = "آیا کاربر ارشد بررسی بلیط است؟",
                ValueType = ClaimValueType.Boolean,
            }
        };

        var result = await _idsService.SendRolesAsync(new RoleRequest { Roles = roles, Claims = claims });
        return Json(result);
    }
}
```

</div>

در کلاس `ClaimInfo` ویژگی‌های کلیدی زیر فراهم شده است:
* **`DependentRoles`**: مشخص کردن لیست نقش‌هایی که در صورت داشتن این ویژگی، باید به کاربر انتساب داده شوند.
* **`DependentClaims`**: مشخص کردن لیست ویژگی‌هایی که به این ویژگی وابسته هستند.
* **`ValueType`**: تعیین نوع مقدار ویژگی با استفاده از پیش‌فرض‌های `ClaimValueType` (مانند `Boolean` ،`FreeText` ،`PredefinedList`).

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

## سرویس‌های مدیریت چارت سازمانی (IdsService)

پکیج `SharedKernel` متدهای جدیدی را در کلاس `IdsService` برای تعامل با بخش‌های مختلف چارت سازمانی (ادارات، سمت‌ها و انتساب کاربران) فراهم کرده است. این متدها از Scopes احراز هویت سرویس-به-سرویس (Client Credentials) با شناسهٔ دسترسی `get_chart_data_scope` استفاده می‌کنند:

* **`GetDepartmentTreeAsync()`**: دریافت درخت کامل ساختار ادارات و دپارتمان‌ها در قالب شیء `DepartmentApiDto`.
* **`GetPositionsByDepartmentAsync()`**: دریافت لیست سمت‌های سازمانی تعریف‌شده در قالب `List<PositionApiDto>`.
* **`GetUserPositionsByDepartmentAsync()`**: دریافت لیست تمامی انتساب‌های کاربران به سمت‌های سازمانی در قالب `List<UserPositionApiDto>`.
* **`GetActiveAssignmentsByDepartmentAsync()`**: دریافت لیست انتساب‌های فعال کاربران به سمت‌های سازمانی.
* **`GetDepartmentTreeWithDetailsAsync()`**: دریافت درخت ادارات همراه با جزئیات کامل دپارتمان‌ها و دپارتمان‌های زیرمجموعه در قالب `DepartmentTreeApiDto`.
* **`GetUsersFromParentToLeafAsync()`**: دریافت لیست کاربران از بالاترین سطح درخت سازمانی تا برگ‌ها.
* **`GetActiveUsersFromParentToLeafAsync()`**: دریافت لیست کاربران فعال از ریشه تا برگ‌ها.

این متدها خروجی خود را در قالب شیء استاندارد `ApiReponse<T>` برمی‌گردانند.

## مدیریت رویدادهای وب‌هووک (Webhook Event Handling)

برای به‌روزرسانی بلادرنگ اطلاعات محلی سیستم شما همگام با تغییرات در پنل بیرساین (مانند افزودن اداره جدید، تغییر سمت کاربر، ویرایش مشخصات و غیره)، مکانیزم وب‌هووک تعبیه شده است. با فعال‌سازی این قابلیت، بیرساین بلافاصله پس از هر تغییر، اطلاعات رویداد را به Endpoint مشخص‌شده ارسال می‌کند.

### ۱. فعال‌سازی و ثبت وب‌هووک در Program.cs

هنگام صدا زدن متد `AddBirSignAuthentication` می‌توانید آدرس وب‌هووک و هندلر پردازش رویدادها را ثبت کنید. 

در متد `webhookHandler` شیء `IServiceProvider` به همراه بدنه رویداد (`WebhookEvent`) ارسال می‌شود که به شما اجازه می‌دهد سرویس‌های Scoped مانند `DbContext` خود را بسازید و تغییرات را مستقیماً در دیتابیس اعمال کنید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(builder.Configuration))
{
    builder.Services.AddBirSignAuthentication(
        builder.Configuration,
        manageUser: UserHelper.EnsureUserExistsAsync,
        webhookUrl: "/api/birsign/webhook", // آدرس وب‌هووک برنامه شما
        webhookHandler: async (serviceProvider, webhookEvent) =>
        {
            // ایجاد یک Scope جهت دسترسی به دیتابیس محلی
            using var scope = serviceProvider.CreateScope();
            var dbContext = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();

            switch (webhookEvent)
            {
                case DepartmentCreatedEvent deptCreated:
                    var deptDto = deptCreated.Department;
                    dbContext.Departments.Add(new Department {
                        Id = deptDto.Id,
                        Title = deptDto.Title,
                        ParentDepartmentId = deptDto.ParentDepartmentId,
                        FullName = deptDto.FullName,
                        Level = deptDto.Level
                    });
                    break;

                case DepartmentUpdatedEvent deptUpdated:
                    var updatedDto = deptUpdated.Department;
                    var existingDept = await dbContext.Departments.FindAsync(updatedDto.Id);
                    if (existingDept != null)
                    {
                        existingDept.Title = updatedDto.Title;
                        existingDept.ParentDepartmentId = updatedDto.ParentDepartmentId;
                        existingDept.FullName = updatedDto.FullName;
                        existingDept.Level = updatedDto.Level;
                        dbContext.Departments.Update(existingDept);
                    }
                    break;

                case DepartmentDeletedEvent deptDeleted:
                    var existing = await dbContext.Departments.FindAsync(deptDeleted.DepartmentId);
                    if (existing != null)
                    {
                        dbContext.Departments.Remove(existing);
                    }
                    break;

                case PositionCreatedEvent posCreated:
                    var posDto = posCreated.Position;
                    dbContext.Positions.Add(new Position {
                        Id = posDto.Id,
                        Title = posDto.Title,
                        DepartmentId = posDto.DepartmentId,
                        PositionType = posDto.PositionType,
                        Row = posDto.Row
                    });
                    break;

                // پردازش رویدادهای دیگر مانند سمت کاربر و به‌روزرسانی پروفایل
                case UserPositionCreatedEvent upCreated:
                    // همسان‌سازی انتساب کاربر به سمت سازمانی
                    break;

                case UserProfileUpdatedEvent profileUpdated:
                    // به‌روزرسانی اطلاعات پروفایل کاربر
                    break;
            }

            await dbContext.SaveChangesAsync();
        });
}
```

</div>

### ۲. رویدادهای وب‌هووک پشتیبانی‌شده

کلاس پایه رویدادها `WebhookEvent` نام دارد و رویدادهای ارسالی بیرساین به فرزندان پلی‌مورفیک آن دیسپچ می‌شوند:

* **دپارتمان‌ها**: `DepartmentCreatedEvent`، `DepartmentUpdatedEvent`، `DepartmentDeletedEvent`
* **سمت‌ها**: `PositionCreatedEvent`، `PositionUpdatedEvent`، `PositionDeletedEvent`
* **انتساب سمت‌ها**: `UserPositionCreatedEvent`، `UserPositionUpdatedEvent`، `UserPositionDeletedEvent`
* **پروفایل کاربری**: `UserProfileUpdatedEvent`

</div>
