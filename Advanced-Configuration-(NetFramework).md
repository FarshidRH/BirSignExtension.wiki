<div dir="rtl">

# **پیکربندی‌های پیشرفته (‪.‬NET Framework)**

در این بخش قابلیت‌های پیشرفتهٔ اتصال به بیرساین در نرم‌افزارهای وب مبتنی بر **‪.‬NET Framework** معرفی شده‌اند. این قابلیت‌ها در مواقعی استفاده می‌شوند که:

* نیاز به **ذخیرهٔ کاربران پس از ورود (Local User Storage)** وجود دارد
* نیاز به ذخیره یا همسان‌سازی **نقش‌ها و Claimهای محلی** وجود دارد
* نیاز به **شخصی‌سازی تنظیمات OIDC** وجود دارد
* نیاز به **ارسال نقش‌های محلی به بیرساین** یا مدیریت نقش‌ها وجود دارد

## ذخیره‌سازی کاربر به صورت محلی (Local User Storage)

در برخی سناریوها لازم است اطلاعات کاربر پس از لاگین در پایگاه داده سیستم شما ذخیره شود؛ برای مثال:

* سیستم Audit و ثبت عملیات
* وجود جداول مرتبط مانند سفارشات، تراکنش‌ها، پروفایل کاربران
* نیاز به همسان‌سازی نقش‌ها و دسترسی‌ها

برای این منظور در پکیج NetFrameworkExtension یک پارامتر اختیاری در متد الحاقی ‍‍`UseBirSignAuthentication` معرفی شده است:

<div dir="ltr">

```csharp
Func<ClaimsIdentity, Task> manageUser
```

</div>

چنانچه قصد دارید کاربر بعد از ورود در سیستم شما ذخیره شود، به‌جای خط زیر:

<div dir="ltr">

```csharp
app.UseBirSignAuthentication();
```

</div>

باید از نمونه زیر استفاده کنید:

<div dir="ltr">

```csharp
app.UseBirSignAuthentication(
    manageUser: UserHelper.EnsureUserExistsAsync);
```

</div>

نمونهٔ کامل کلاس `UserHelper`:

<div dir="ltr">

```csharp
public class UserHelper
{
    public static async Task EnsureUserExistsAsync(ClaimsIdentity identity)
    {
        var userManager = HttpContext.Current.GetOwinContext().GetUserManager<ApplicationUserManager>();
        ApplicationUser user = await userManager.FindByNameAsync(identity.Name);

        if (user == null)
        {
            user = new ApplicationUser()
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

پارامتر اختیاری زیر برای همین منظور در متد الحاقی ‍‍`UseBirSignAuthentication` ارائه شده است:

<div dir="ltr">

```csharp
Action<OpenIdConnectAuthenticationOptions> optionsConfigurator
```

</div>

نمونهٔ استفاده:

<div dir="ltr">

```csharp
app.UseBirSignAuthentication(
    optionsConfigurator: options =>
    {
        options.Scope = "openid profile offline_access";
        options.SaveTokens = true;
    });
```

</div>

## ارسال نقش‌های محلی به بیرساین

اگر سیستم شما نقش‌های محلی دارد اما می‌خواهید این نقش‌ها در بیرساین نیز قابل استفاده باشند یا به نحو دیگری در بیرساین ثبت شوند، سرویس زیر در پکیج NetFrameworkExtension فراهم شده است:

<div dir="ltr">

```csharp
IdsService.SendRolesAsync
```

</div>

نمونهٔ استفاده در یک کنترلر:

<div dir="ltr">

```csharp
public class BirSignManageController : Controller
{
    private readonly IdsService _idsService;
    private ApplicationRoleManager _roleManager;

    public ApplicationRoleManager RoleManager
    {
        get => _roleManager ?? HttpContext.GetOwinContext().GetUserManager<ApplicationRoleManager>();
        private set => _roleManager = value;
    }

    public BirSignManageController()
    {
        _idsService = new IdsService(
            ConfigurationManager.AppSettings["BirSign:Authority"],
            ConfigurationManager.AppSettings["BirSign:ApiUri"],
            ConfigurationManager.AppSettings["BirSign:ClientId"],
            ConfigurationManager.AppSettings["BirSign:ClientSecret"]);
    }

    public BirSignManageController(
        ApplicationRoleManager roleManager) : this()
    {
        RoleManager = roleManager;
    }

    public async Task<ActionResult> SendRoles()
    {
        var roles = await RoleManager.Roles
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
                    throw new NotImplementedException($"The role of '{role.Name}' is not defined in the system.");
            }
        }

        // تعریف ویژگی‌ها (Claims) و وابستگی نقش‌ها/ویژگی‌ها به یکدیگر
        var claims = new List<ClaimInfo>
        {
            new ClaimInfo
            {
                ClaimType = "AllowedLocations",
                Description = "سالن‌های مجاز دسترسی",
                ValueType = ClaimValueType.PredefinedList,
                PredefinedValues = new List<string> { "salon1", "salon2" },
                DependentRoles = new List<string> { "User" } // نقش‌های وابسته
            },
            new ClaimInfo
            {
                ClaimType = "IsVIPChecker",
                Description = "آیا کاربر ارشد بررسی بلیط است؟",
                ValueType = ClaimValueType.Boolean,
            }
        };

        var result = await _idsService.SendRolesAsync(new RoleRequest { Roles = roles, Claims = claims });
        return Json(result, JsonRequestBehavior.AllowGet);
    }

    protected override void Dispose(bool disposing)
    {
        if (disposing)
        {
            if (_roleManager != null)
            {
                _roleManager.Dispose();
                _roleManager = null;
            }

            base.Dispose(disposing);
        }
    }
}
```

</div>

در کلاس `ClaimInfo` ویژگی‌های کلیدی زیر فراهم شده است:
* **`DependentRoles`**: مشخص کردن لیست نقش‌هایی که در صورت داشتن این ویژگی، باید به کاربر انتساب داده شوند.
* **`DependentClaims`**: مشخص کردن لیست ویژگی‌هایی که به این ویژگی وابسته هستند.
* **`ValueType`**: تعیین نوع مقدار ویژگی با استفاده از پیش‌فرض‌های `ClaimValueType` (مانند `Boolean` ،`FreeText` ،`PredefinedList`).

## سرویس‌های مدیریت چارت سازمانی (IdsService)

کلاس `IdsService` در پکیج `SharedKernel` متدهای کاملی را جهت کار با چارت سازمانی، ادارات و سمت‌های کاربران در هر دو پلتفرم .NET Core و .NET Framework فراهم می‌آورد. متدهای کلیدی عبارتند از:

* **`GetDepartmentTreeAsync()`**: دریافت درخت کامل ساختار ادارات و دپارتمان‌ها.
* **`GetPositionsByDepartmentAsync()`**: دریافت لیست سمت‌های سازمانی تعریف‌شده.
* **`GetUserPositionsByDepartmentAsync()`**: دریافت لیست تمامی انتساب‌های کاربران به سمت‌های سازمانی.
* **`GetActiveAssignmentsByDepartmentAsync()`**: دریافت لیست انتساب‌های فعال کاربران به سمت‌های سازمانی.
* **`GetDepartmentTreeWithDetailsAsync()`**: دریافت درخت ادارات همراه با جزئیات کامل دپارتمان‌ها و زیرمجموعه‌ها.
* **`GetUsersFromParentToLeafAsync()`**: دریافت لیست کاربران از بالاترین سطح درخت سازمانی تا برگ‌ها.
* **`GetActiveUsersFromParentToLeafAsync()`**: دریافت لیست کاربران فعال از ریشه تا برگ‌ها.

## مدیریت رویدادهای وب‌هووک (Webhook Event Handling)

برای یکپارچه‌سازی و همسان‌سازی بلادرنگ اطلاعات محلی سیستم شما همگام با تغییرات در پنل بیرساین، قابلیت وب‌هووک در نسخهٔ OWIN نیز تعبیه شده است.

### ۱. فعال‌سازی و ثبت وب‌هووک در Startup.Auth.cs

هنگام فراخوانی متد `UseBirSignAuthentication` در خط لولهٔ OWIN (فایل `Startup.Auth.cs`) می‌توانید آدرس وب‌هووک و هندلر پردازش آن را ثبت کنید.

توجه داشته باشید که امضای هندلر وب‌هووک در دات‌نت فریم‌ورک به صورت `Func<WebhookEvent, Task>` است:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign)
{
    app.UseBirSignAuthentication(
        manageUser: UserHelper.EnsureUserExistsAsync,
        webhookUrl: "/api/birsign/webhook", // آدرس وب‌هووک برنامه شما
        webhookHandler: async (webhookEvent) =>
        {
            // دریافت Context دیتابیس در OWIN
            var dbContext = System.Web.HttpContext.Current?.GetOwinContext()?.Get<ApplicationDbContext>();
            if (dbContext == null) return;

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
                    var existingDept = await dbContext.Departments.Find(updatedDto.Id);
                    if (existingDept != null)
                    {
                        existingDept.Title = updatedDto.Title;
                        existingDept.ParentDepartmentId = updatedDto.ParentDepartmentId;
                        existingDept.FullName = updatedDto.FullName;
                        existingDept.Level = updatedDto.Level;
                    }
                    break;

                case DepartmentDeletedEvent deptDeleted:
                    var existing = dbContext.Departments.Find(deptDeleted.DepartmentId);
                    if (existing != null)
                    {
                        dbContext.Departments.Remove(existing);
                    }
                    break;

                // پردازش سایر رویدادها مانند تغییر سمت کاربر و ویرایش پروفایل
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
