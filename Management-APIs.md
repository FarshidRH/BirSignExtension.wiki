<div dir="rtl">

# APIهای مدیریتی — `IdsService`

`IdsService` کلاینت APIهای مدیریتی بیرساین است. با آن نقش‌ها و تعریف Claimهای نرم‌افزار را ثبت می‌کنید، کاربر می‌سازید و چارت سازمانی را می‌خوانید.

هر فراخوانی با **`client_credentials`** و همان `ClientId` و `ClientSecret` توکن می‌گیرد، و برای هر Endpoint اسکوپ مخصوص خودش را می‌خواهد.

## ثبت سرویس

`IdsService` به‌صورت خودکار در DI ثبت **نمی‌شود**؛ خودتان ثبتش کنید:

<div dir="ltr">

```csharp
if (BirSignSettings.IsUseBirSign(builder.Configuration))
{
    builder.Services.AddScoped(sp =>
    {
        var config = builder.Configuration.GetSection("BirSign");
        return new IdsService(
            config["Authority"]    ?? throw new InvalidOperationException("BirSign:Authority is not configured."),
            config["ApiUri"]       ?? throw new InvalidOperationException("BirSign:ApiUri is not configured."),
            config["ClientId"]     ?? throw new InvalidOperationException("BirSign:ClientId is not configured."),
            config["ClientSecret"] ?? throw new InvalidOperationException("BirSign:ClientSecret is not configured."));
    });
}
```

</div>

سازندهٔ دومی هم وجود دارد که `HttpClient` می‌گیرد — برای استفاده با `IHttpClientFactory`:

<div dir="ltr">

```csharp
public IdsService(HttpClient httpClient, string authorityUri, string birSignApiUri, string clientId, string clientSecret)
```

</div>

> **`IdsService` برای هر فراخوانی یک توکن تازه می‌گیرد.** یعنی هر عملیات دو رفت‌وبرگشت شبکه است. برای اقدام دستی یک مدیر کاملاً مناسب است؛ برای کاری که در حلقه روی صدها کاربر اجرا شود، کند است.

## ⚠️ همیشه `IsSuccess` را بخوانید، نه کد HTTP

مهم‌ترین نکتهٔ این صفحه. بیرساین برای شکست هم **HTTP 200** برمی‌گرداند و خطا را داخل بدنهٔ پاسخ می‌گذارد:

<div dir="ltr">

```csharp
var result = await _idsService.SendRolesAsync(request);

if (!result.IsSuccess)
{
    _logger.LogError("BirSign rejected the role catalogue: {Error}", result.Error);
    return;
}
```

</div>

<div dir="ltr">

```csharp
public class ApiReponse<T>
{
    public T Data { get; set; }
    public bool IsSuccess { get; set; } = true;
    public string Error { get; set; }
}
```

</div>

مقادیر رایج `Error`: `"ClientNotFound"`، `"SoftwareForClientNotFound"`، `"NoRolesInRequest"`، `"ErrorInData: ..."`.

> از نسخهٔ **5.0.0** هر دو متد `SendRolesAsync` و `SendUsersAsync` همین پوشش را برمی‌گردانند. پیش از آن `SendUsersAsync` یک `string` خام برمی‌گرداند و شکست را با `HTTP 500` و بدنهٔ `problem+json` اعلام می‌کرد. بسته هر دو شکل را می‌خواند، پس با نسخه‌های قدیمی‌تر بیرساین هم کار می‌کند.

## `SendRolesAsync` — کاتالوگ نقش‌ها و Claimها

اسکوپ: `send_roles_to_ids_scope`

<div dir="ltr">

```csharp
var roles = await _roleManager.Roles
    .AsNoTracking()
    .Select(x => new RoleInfo { Name = x.Name, SourcePrimaryKey = x.Id })
    .ToListAsync();

foreach (var role in roles)
{
    switch (role.Name)
    {
        case "Admin":
            role.IsPublicForAll = false;
            role.IsPublicForOrganUsers = false;
            role.Description = "دسترسی کامل به تنظیمات و مدیریت کاربران سامانهٔ فروش بلیط.";
            break;

        case "User":
            role.IsPublicForAll = true;
            role.IsPublicForOrganUsers = false;
            role.Description = "خرید بلیط و مشاهدهٔ سفارش‌های خود. نقش پیش‌فرض همهٔ کاربران.";
            break;

        default:
            throw new NotImplementedException($"The role '{role.Name}' is not defined in the system.");
    }
}

var claims = new List<ClaimInfo>
{
    new()
    {
        ClaimType = "AllowedLocations",
        Description = "سالن‌های مجاز دسترسی",
        ValueType = ClaimValueType.PredefinedList,
        PredefinedValues = ["salon1", "salon2"],
        DependentRoles = ["User"]
    },
    new()
    {
        ClaimType = "IsVIPChecker",
        Description = "آیا کاربر ارشد بررسی بلیط است؟",
        ValueType = ClaimValueType.Boolean,
    }
};

var result = await _idsService.SendRolesAsync(new RoleRequest { Roles = roles, Claims = claims });
```

</div>

### ⚠️ این یک همگام‌سازی کامل و مخرب است

هر نقش یا Claim مربوط به این نرم‌افزار که `SourcePrimaryKey` یا `ClaimType` آن **در Payload نباشد، حذف می‌شود**. این یک `Upsert` جزئی نیست.

بنابراین:

* **همیشه فهرست کامل را بفرستید**، نه فقط موارد تغییریافته؛
* اگر فراخوانی با فهرست ناقص انجام شود، نقش‌های حذف‌شده از همهٔ کاربران گرفته می‌شود؛
* نقش‌های این نرم‌افزار را در کنسول بیرساین **دستی ویرایش نکنید** — اولین همگام‌سازی بعدی آن‌ها را بازنویسی می‌کند.

از نسخهٔ اخیر بیرساین، اگر `Roles` خالی یا `null` باشد، درخواست با `"NoRolesInRequest"` رد می‌شود به‌جای آنکه همه‌چیز را پاک کند. همچنین نقشی که هنوز به کاربری تخصیص دارد، حذف نمی‌شود و نامش در پاسخ می‌آید.

### فیلدهای `RoleInfo`

<div dir="ltr">

| فیلد | نقش |
| --- | --- |
| `Name` | نام ماشینی نقش. همین مقدار در Claim `MPI_` می‌نشیند |
| `SourcePrimaryKey` | کلید پایدار شما (معمولاً `Id` نقش محلی). **این** چیزی است که باید روی آن تطبیق دهید |
| `Description` | متنی که یک مدیر بیرساین می‌خواند |
| `IsPublicForAll` | نقش به‌صورت خودکار به همهٔ کاربران داده شود |
| `IsPublicForOrganUsers` | همان، اما فقط برای کاربران سازمانی |

</div>

> **`Description` را جدی بنویسید.** این تنها چیزی است که مدیر بیرساین هنگام تخصیص نقش می‌بیند. «مدیر ارشد» به او نمی‌گوید این نقش در نرم‌افزار *شما* چه اجازه‌ای می‌دهد. یک جملهٔ کامل بنویسید که بگوید دارندهٔ این نقش چه کارهایی می‌تواند بکند و چه کارهایی نمی‌تواند.

### فیلدهای `ClaimInfo`

<div dir="ltr">

| فیلد | نقش |
| --- | --- |
| `ClaimType` | نام Claim. **دقیقاً** همین رشته در توکن برمی‌گردد |
| `Description` | توضیح برای مدیر بیرساین |
| `ValueType` | `Boolean` · `FreeText` · `PredefinedList` |
| `PredefinedValues` | فهرست مقادیر مجاز، وقتی `ValueType = PredefinedList` |
| `DependentRoles` | نقش‌هایی که کاربر یا جایگاه **باید داشته باشد** تا این Claim برایش معنا پیدا کند |
| `DependentClaims` | Claimهایی که **باید از قبل وجود داشته باشند** تا این Claim معنا پیدا کند |

</div>

> ⚠️ **جهت این دو فیلد را برعکس نخوانید.** هر دو *پیش‌نیاز* را توصیف می‌کنند، نه نتیجه را: «برای داشتن این Claim چه چیزی لازم است»، و نه «این Claim چه چیزی به کاربر می‌دهد». متن راهنمای خود کنسول بیرساین همین را می‌گوید — `Roles required for user/position to have this claim`. خواندن برعکس آن (یعنی «این Claim این نقش‌ها را به کاربر می‌دهد») این تصور را می‌سازد که با یک Claim می‌توان نقش تخصیص داد، که نه درست است و نه در بیرساین چنین کاری می‌کند.

`PredefinedList` رابط کاربری بهتری به مدیر بیرساین می‌دهد، اما هر بار که فهرست مقادیر تغییر کند باید دوباره ارسال شود. اگر مقادیر پویا هستند (مثلاً شناسهٔ سازمان‌هایی که کاربران در نرم‌افزار شما می‌سازند)، `FreeText` انتخاب درست است.

## مدیریت افزایشی نقش‌های نرم‌افزار (SDK 6.1.0)

از نسخه 6.1.0 (در حال آماده‌سازی انتشار)، هر دو اکستنشن .NET و .NET Framework از طریق `IdsService` در SharedKernel به دو API جدید دسترسی دارند. سرور بیرساین باید شامل تغییرات کامیت `98e89aa9` یا جدیدتر باشد. همان Client Credentials و Scope قبلی `send_roles_to_ids_scope` لازم است؛ کلاینت باید به نرم‌افزار خودش در بیرساین متصل باشد.

| متد | کاربرد |
| --- | --- |
| `AddRolesAsync` | افزودن نقش‌های خصوصی جدید بدون حذف یا ویرایش نقش‌ها و Claimهای موجود |
| `GetSoftwareRolesAsync` | خواندن کاتالوگ نقش‌های همان نرم‌افزار با جستجو و صفحه‌بندی |
| `SendRolesAsync` | همگام‌سازی کامل نقش‌ها و Claimها؛ موارد ارسال‌نشده ممکن است حذف شوند |

### افزودن نقش‌های جدید

```csharp
using MapIdeaHub.BirSign.SharedKernel.Dtos;
// idsService: نمونه پیکربندی‌شده IdsService
var result = await idsService.AddRolesAsync(new AddSoftwareRolesRequest
{
    Roles = new List<NewSoftwareRole>
    {
        new NewSoftwareRole
        {
            SourcePrimaryKey = "inventory-reviewer",
            Name = "InventoryReviewer",
            Description = "بررسی موجودی انبار",
        }
    }
});
if (!result.IsSuccess)
    throw new InvalidOperationException(result.Error);
foreach (var role in result.Data.Added)
    Console.WriteLine(role.Id + " " + role.Name);
foreach (var key in result.Data.Existing)
    Console.WriteLine("Already exists: " + key);
```

مسیر: `POST /api/ManageRolesApi/AddRoles`. در هر درخواست ۱ تا ۱۰۰ نقش؛ `SourcePrimaryKey` کلید پایدار محلی (حداکثر ۵۰۰ کاراکتر) و `Name` الزامی هستند. کلیدهای تکراری داخل یک درخواست پس از Trim و بدون حساسیت به بزرگی حروف رد می‌شوند. `Existing` شامل کلیدهای موجود است، نه رکوردهای تازه. ارسال مجدد یک کلید موجود آن را بازنویسی نمی‌کند. این متد نقش را به هیچ کاربری اختصاص نمی‌دهد، Claim تعریف نمی‌کند و پرچم‌های نقش عمومی را نمی‌پذیرد. برای بیش از ۱۰۰ نقش، دسته‌های جداگانه ارسال کنید.

### دریافت نقش‌ها

```csharp
var result = await idsService.GetSoftwareRolesAsync(page: 1, search: "Inventory");
if (!result.IsSuccess)
    throw new InvalidOperationException(result.Error);
foreach (var role in result.Data.Roles)
    Console.WriteLine(role.SourcePrimaryKey + " " + role.Name);
var totalPages = (int)Math.Ceiling(result.Data.TotalCount / 25.0);
```

مسیر: `GET /api/ManageRolesApi/GetSoftwareRoles?page=1&search=Inventory`. شماره صفحه از ۱ شروع می‌شود؛ اندازه صفحه در سرور ثابت و ۲۵ است. جستجو بر اساس نام یا کلید محلی است و `TotalCount` تعداد کل نتایج فیلترشده است. `Id` شناسه GUID بیرساین و `SourcePrimaryKey` کلید نرم‌افزار شماست. برای پیمایش کامل، شماره صفحه را تا `totalPages` افزایش دهید؛ در صورت تغییر همزمان کاتالوگ نتایج صفحات ممکن است جابه‌جا شوند.

### خطاها و سازگاری

همیشه `IsSuccess` را قبل از استفاده از `Data` بررسی کنید. خطاهای API (از جمله `DuplicateRoleKey`، ۴۰۰، ۴۰۳ و ۴۰۴) با `IsSuccess = false` و `Error` گزارش می‌شوند. خطای دریافت توکن یا ارتباط شبکه به شکل `HttpRequestException` و لغو درخواست به شکل `OperationCanceledException` قابل مدیریت است. هر دو متد `CancellationToken` اختیاری دارند. سرور قدیمی ممکن است ۴۰۴ بدهد؛ در این حالت **به SendRolesAsync به‌صورت خودکار fallback نکنید** زیرا همگام‌سازی ناقص می‌تواند نقش‌های موجود را حذف کند.

نمونه‌های MVC هر دو فریم‌ورک در `samples` و راهنمای کامل در [Management APIs](https://github.com/FarshidRH/BirSignExtension/wiki/Management-APIs) قرار دارند.

تست قرارداد HTTP: `dotnet run --project tests/RoleCatalogueProtocolTests/RoleCatalogueProtocolTests.csproj -f net11.0` (با HttpMessageHandler شبیه‌سازی‌شده، بدون تغییر داده‌های Production).

## `SendUsersAsync` — ساخت کاربر در بیرساین

اسکوپ: `external_user_registration_scope`

<div dir="ltr">

```csharp
var result = await _idsService.SendUsersAsync(new UserRequest
{
    NationalCode = "1234567890",
    BirthDate = "1370/01/01",
    Email = "user@example.com",
    PhoneNumber = "09123456789",
    PhoneNumberConfirmed = true,
    Claims = [ new UserClaimInfo { ClaimType = "AllowedLocations", ClaimValue = "salon1" } ],
});
```

</div>

### پنج رفتاری که باید بشناسید

**۱. یک Upsert است که بی‌سروصدا بازنویسی می‌کند.** کلید تطبیق `NationalCode` است. اگر کاربر وجود داشته باشد، به‌روزرسانی می‌شود — نه `409`. و **هر فیلدی که در Payload نباشد، خالی می‌شود**؛ پس همیشه `Email` و `PhoneNumber` کامل را بفرستید، نه Patch جزئی.

**۲. نام و جنسیت از ثبت احوال می‌آید، نه از Payload شما.** بیرساین کد ملی و تاریخ تولد را با ثبت احوال بررسی می‌کند و نام را از آنجا می‌گیرد. نرم‌افزار شما نمی‌تواند نام را تحمیل کند، و نسخهٔ محلی شما در ورود بعدی از روی Claimها بازنویسی می‌شود. بنابراین منطقی است که فیلدهای نام را در فرم‌های خودتان **فقط‌خواندنی** کنید.

**۳. کاربر بدون رمز عبور ساخته می‌شود.** او باید از صفحهٔ فراموشی رمز (`BirSignSettings.ForgotPasswordUri`) اولین رمز خود را بگیرد.

**۴. بدون `PhoneNumberConfirmed`، حساب غیرقابل استفاده می‌ماند.** بازیابی رمز به یک کانال تأییدشده نیاز دارد. اگر این پرچم `false` بماند، حساب ساخته می‌شود اما هرگز نمی‌توان با آن وارد شد.

> ⚠️ این پرچم را فقط بر اساس بررسی‌ای که **واقعاً انجام داده‌اید** تنظیم کنید. این یک ادعای مالکیت بر یک عامل بازیابی است؛ یک `true` بی‌دقت، مسیری برای تصاحب حساب است. همین هشدار دربارهٔ `EmailConfirmed` هم صدق می‌کند.

**۵. رایانامه در بیرساین باید یکتا باشد.** اگر نرم‌افزار شما رایانامهٔ تکراری را مجاز می‌داند، ارسال کاربر دوم با همان رایانامه رد می‌شود.

### فیلدهای `UserRequest`

<div dir="ltr">

| فیلد | توضیح |
| --- | --- |
| `NationalCode` | **الزامی** — کلید تطبیق |
| `BirthDate` | **الزامی** — با ثبت احوال بررسی می‌شود |
| `Email` / `PhoneNumber` | کامل بفرستید؛ فیلد غایب خالی می‌شود |
| `PhoneNumberConfirmed` / `EmailConfirmed` | ادعای تأیید کانال — بالا را بخوانید |
| `StreetAddress` / `PostalCode` | نشانی؛ `null` مقدار موجود را دست‌نخورده می‌گذارد، رشتهٔ خالی آن را پاک می‌کند |
| `ActiveDirectoryUser` | نام کاربری AD، در صورت وجود |
| `Claims` | مقدار Claimهای اختصاصی برای این کاربر |

</div>

`Claims` اختیاری است و بیرساین‌های قدیمی‌تر آن را نادیده می‌گیرند. هر `ClaimType` باید از قبل با `SendRolesAsync` ثبت شده باشد، وگرنه بی‌سروصدا نادیده گرفته می‌شود. **Claimهایی که کاربر دارد و در این فهرست نیستند، باطل می‌شوند.**

### ⛔ نقش کاربر را نمی‌فرستید — و این عمدی است

از نسخهٔ **6.0.0** فیلد `RoleSourcePrimaryKeys` از `UserRequest` **حذف شده** است.

نقش‌ها به‌صورت یک کاتالوگ با `RoleRequest` ثبت می‌شوند و **بیرساین تصمیم می‌گیرد چه کسی کدام نقش را دارد**. نسخهٔ نقش‌های کاربر در پایگاه دادهٔ شما یک *کَش* است که در هر ورود تازه می‌شود؛ پس فرستادن آن به بیرساین یعنی اجازه دادن به یک کَش کهنه که یک تخصیص مرکزی را باطل کند. در عمل، ارسال کاربری که هنوز نقشی در نرم‌افزار شما نداشت، همهٔ نقش‌هایی را که مدیر بیرساین به او داده بود پاک می‌کرد.

اگر روی نسخهٔ ۵ یا پایین‌تر بودید و این فیلد را پر می‌کردید، [[Changelog and Migration]] را بخوانید.

## APIهای چارت سازمانی

اسکوپ: `get_chart_data_scope`

<div dir="ltr">

| متد | برمی‌گرداند | نوع داده |
| --- | --- | --- |
| `GetDepartmentTreeAsync()` | درخت واحدهای سازمانی | `DepartmentApiDto` |
| `GetDepartmentTreeWithDetailsAsync()` | همان، با جزئیات بیشتر | `DepartmentTreeApiDto` |
| `GetPositionsByDepartmentAsync()` | جایگاه‌ها به تفکیک واحد | `List<PositionApiDto>` |
| `GetUserPositionsByDepartmentAsync()` | انتساب کاربران به جایگاه‌ها | `List<UserPositionApiDto>` |
| `GetActiveAssignmentsByDepartmentAsync()` | فقط انتساب‌های فعال | `List<UserPositionApiDto>` |
| `GetUsersFromParentToLeafAsync()` | کاربران از واحد والد تا برگ | `List<UserPositionApiDto>` |
| `GetActiveUsersFromParentToLeafAsync()` | همان، فقط فعال‌ها | `List<UserPositionApiDto>` |

</div>

> برخلاف دو متد بالا، این متدها `EnsureSuccessStatusCode()` صدا می‌زنند: شکست HTTP به‌صورت `HttpRequestException` پرتاب می‌شود، نه `IsSuccess = false`. آن را در `try/catch` بگیرید.

اگر به‌جای خواندن دوره‌ای، به دریافت **تغییرات** چارت نیاز دارید، [[Webhooks]] گزینهٔ بهتری است.

## عیب‌یابی توکن

`GetAccessTokenAsync(scope)` عمومی است و برای تشخیص مشکل مفید:

<div dir="ltr">

```csharp
var token = await _idsService.GetAccessTokenAsync("send_roles_to_ids_scope");
```

</div>

اگر اسکوپ به Client داده نشده باشد یا اصلاً روی آن بیرساین وجود نداشته باشد، Token Endpoint یک `400` ساده برمی‌گرداند. از نسخهٔ **5.2.0** بسته این پاسخ را طبق RFC 6749 §5.2 می‌خواند و `error` و `error_description` واقعی را در پیام استثنا می‌آورد، به‌جای «Response status code does not indicate success» که علت را پنهان می‌کرد.

</div>
