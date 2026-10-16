<div dir="rtl">

# عیب‌یابی

خطاهای رایج، به‌ترتیب مرحله‌ای که در آن ظاهر می‌شوند. ستون «علت واقعی» مهم است: بیشتر این خطاها چیزی را نشان می‌دهند که علت آن نیست.

## هنگام ورود

<div dir="ltr">

| نشانه | علت واقعی | راه‌حل |
| --- | --- | --- |
| `invalid_redirect_uri` پیش از نمایش صفحهٔ ورود | آدرس ثبت‌شده در بیرساین کاراکتربه‌کاراکتر با تنظیمات شما یکی نیست — معمولاً یک `/` اضافه | مقایسهٔ دقیق `RedirectUri` با آنچه ثبت شده. [[BirSign Prerequisites]] |
| `invalid_client` **پس از** ورود کاربر | `ClientSecret` اشتباه است، یا Secret به Client دیگری تعلق دارد | هر دو مقدار را از مدیر بیرساین بگیرید |
| Token Endpoint یک `400` ساده می‌دهد | اسکوپ به Client داده نشده یا روی آن بیرساین وجود ندارد | از نسخهٔ 5.2.0 پیام استثنا `error` و `error_description` واقعی را می‌آورد |
| **هیچ‌کس** نمی‌تواند وارد شود، بلافاصله پس از اضافه کردن یک اسکوپ | اسکوپی که Client مجاز به آن نیست، نادیده گرفته نمی‌شود — کل درخواست رد می‌شود | آن اسکوپ (معمولاً `address`) را بردارید تا مدیر بیرساین آن را اضافه کند |
| **هیچ‌کس** نمی‌تواند وارد شود، بدون پیام روشن | رکورد `Software` وجود ندارد یا به Client Id درست متصل نیست | [[BirSign Prerequisites]] بخش ۴ |
| `Correlation failed` در Callback | کوکی `correlation` نوشته شده ولی برنگشته | سه علت رایج در ادامه |
| مسیر Callback به‌جای JSON یک صفحهٔ HTML می‌گیرد | Proxy یا Fallback‌ِ SPA درخواست را بلعیده و به `index.html` فرستاده | مسیرها را زیر پیشوندی بگذارید که Proxy به برنامه می‌فرستد |
| ورود موفق است اما کاربر در صفحهٔ بعد خارج است | `AddBirSignAuthentication` بدون `signInScheme` صدا زده شده و Schemeهای پیش‌فرض را بازنویسی کرده | `signInScheme: IdentityConstants.ExternalScheme`. [[Advanced Configuration (NetCore)]] |
| `AuthenticationException … PartialChain` روی لینوکس | گواهی `Authority` از یک CA داخلی است و ‪.‬NET روی لینوکس صادرکننده را از AIA نمی‌گیرد | آن CA را در Trust Store سرور نصب کنید |

</div>

### سه علت `Correlation failed`

۱. **`localhost` در برابر `127.0.0.1`.** از نظر مرورگر دو Origin متفاوت‌اند، هرچند به یک سوکت می‌رسند. اگر تنظیمات یکی را بگوید و مرورگر روی دیگری باشد، کوکی برنمی‌گردد. یکی را انتخاب کنید و همه‌جا همان را بنویسید.

۲. **ناهماهنگی HTTP/HTTPS پشت Proxy.** کوکی‌های `correlation` و `nonce` با `SecurePolicy = SameAsRequest` نوشته می‌شوند. اگر Kestrel درخواست را HTTPS ببیند ولی مرورگر روی HTTP باشد، کوکی `Secure` نوشته می‌شود و هرگز برنمی‌گردد. [[Advanced Configuration (NetCore)]].

۳. **تغییر کلیدهای Data Protection بین Redirect و Callback.** این کوکی‌ها رمزنگاری‌شده‌اند. اگر Key Ring در همین فاصله عوض شود — مثلاً چون در حافظه است و برنامه Restart شده — کوکی دیگر قابل رمزگشایی نیست. Key Ring را روی یک مسیر پایدار بنشانید.

## پس از ورود

<div dir="ltr">

| نشانه | علت واقعی | راه‌حل |
| --- | --- | --- |
| کاربر وارد می‌شود اما **هیچ نقشی ندارد** | در `optionsConfigurator` یک `OpenIdConnectEvents` تازه اختصاص داده‌اید و `OnTokenValidated` بسته از بین رفته | به Delegate موجود زنجیر کنید، جایگزینش نکنید |
| همان نشانه، بدون دست‌کاری `Events` | رکورد `Software` نیست، یا کاربر واقعاً نقشی ندارد | [[Claims Reference]] بخش «وقتی هیچ نقشی نمی‌آید» |
| `[Authorize(Roles = "...")]` ناگهان کار نمی‌کند | مدیر بیرساین نام نمایشی نقش را تغییر داده | روی `SourcePrimaryKey` تطبیق دهید، نه نام: `identity.GetBirSignRoles()` |
| Claim اختصاصی هرگز برنمی‌گردد | نوع آن با `SendRolesAsync` ثبت نشده — بیرساین بی‌سروصدا نادیده می‌گیرد | `ClaimType` را با یک `const` مشترک در هر دو سمت یکی کنید |
| `MPH_gender` با هیچ مقداری مطابقت نمی‌کند | مقدار `UnSpesified` است (با همین املا)، نه `Unspecified` | [[Claims Reference]] |
| `RegisterUri` مقدار `null` دارد | نسخهٔ پیش از 5.0.0: تا اولین Challenge مقداردهی نمی‌شد | به 5.0.0 یا بالاتر ارتقا دهید |

</div>

## هنگام خروج

<div dir="ltr">

| نشانه | علت واقعی | راه‌حل |
| --- | --- | --- |
| یک `400` و بلافاصله یک `200` روی Endpoint خروج | **رفتار طبیعی.** بیرساین دو اعلان می‌فرستد و اولی Claim نوع `events` ندارد | کاری نکنید. بررسی را حذف نکنید |
| خروج از سامانهٔ دیگر، نشست اینجا را نمی‌بندد | فقط Front-Channel ثبت شده، یا بیرساین به Endpoint شما دسترسی ندارد | Back-Channel را ثبت کنید و مسیر شبکه را باز کنید |
| Front-Channel اجرا نمی‌شود | مرورگر `<iframe>` را به‌خاطر `X-Frame-Options: SAMEORIGIN` مسدود کرده | از Back-Channel استفاده کنید |
| نشست‌های باطل‌شده پس از Restart دوباره معتبر می‌شوند | علامت ابطال در `IMemoryCache` درون‌فرآیندی است | `UpdateSecurityStampAsync` یا یک انبار مشترک |
| کاربر از بیرساین خارج می‌شود ولی کوکی محلی می‌ماند | فقط `SignOut(BirSign)` صدا زده شده | ابتدا `SignOutAsync` کوکی محلی، سپس `SignOut` بیرساین |

</div>

## APIهای مدیریتی

<div dir="ltr">

| نشانه | علت واقعی | راه‌حل |
| --- | --- | --- |
| فراخوانی موفق به‌نظر می‌رسد ولی چیزی ثبت نشده | بیرساین برای شکست هم **HTTP 200** می‌دهد | همیشه `result.IsSuccess` را بخوانید، نه کد HTTP |
| `Error = "SoftwareForClientNotFound"` | رکورد `Software` به این Client Id متصل نیست | [[BirSign Prerequisites]] |
| `Error = "ClientNotFound"` | `ClientId` در بیرساین وجود ندارد | مقدار را بررسی کنید |
| `Error = "NoRolesInRequest"` | فهرست `Roles` خالی یا `null` بوده | محافظ عمدی است: جلوی پاک شدن کل کاتالوگ را می‌گیرد |
| نقش‌هایی که نفرستادید **حذف شده‌اند** | `SendRoles` یک همگام‌سازی کامل و مخرب است | همیشه فهرست کامل را بفرستید |
| ثبت کاربر رد می‌شود | رایانامهٔ تکراری، یا کد ملی/تاریخ تولدی که ثبت احوال تأیید نمی‌کند | [[Management APIs]] |
| کاربر ساخته شد ولی نمی‌تواند وارد شود | `PhoneNumberConfirmed` را `false` گذاشته‌اید؛ بازیابی رمز کانال تأییدشده می‌خواهد | پرچم را فقط بر اساس بررسی واقعی خودتان `true` کنید |
| فیلدهایی که نفرستادید **خالی شده‌اند** | `Register` یک Upsert است و فیلد غایب را پاک می‌کند | همیشه `Email` و `PhoneNumber` کامل را بفرستید |
| نام کاربر همانی نیست که فرستادید | نام از ثبت احوال می‌آید، نه از Payload | فیلدهای نام را فقط‌خواندنی کنید |
| APIهای چارت استثنا پرتاب می‌کنند | برخلاف دو متد دیگر، این‌ها `EnsureSuccessStatusCode()` صدا می‌زنند | در `try/catch` بگیرید |

</div>

## Webhookها

<div dir="ltr">

| نشانه | علت واقعی | راه‌حل |
| --- | --- | --- |
| Webhook بعد از تغییر ارسال‌کننده پاسخ `401` می‌دهد | نسخهٔ قبلی گیرنده هنوز با Secret قدیمی HMAC را اجباری کرده است | گیرنده را ارتقا دهید یا موقتاً فقط تنظیم Secret وب‌هوک را از نسخهٔ قدیمی حذف کنید؛ `BirSign:ClientSecret` را حذف نکنید |
| خطای دائمی `4xx` دوباره ارسال نمی‌شود | رویداد در Durable Queue به Dead Letter منتقل شده | پس از رفع علت، از داشبورد Webhook Deliveries گزینهٔ Replay را بزنید |
| Endpoint وجود ندارد (`404`) | Middleware فقط وقتی نصب می‌شود که `webhookHandler` غیر `null` باشد | Handler را پاس دهید |
| `Cannot resolve scoped service from root provider` | `serviceProvider` رویداد، Root Provider است | داخل Handler `CreateScope()` بسازید |
| تلاش دوم با خطای کلید تکراری شکست می‌خورد | رویداد پس از `500` دوباره فرستاده شده | Handler را Idempotent بنویسید |
| `[Authorize]` روی مسیر Webhook اثر ندارد | Middleware پیش از `UseAuthentication` در خط لوله است | با محدودیت شبکه یا هدر محرمانه محافظت کنید |

</div>

## هنگام نصب و ساخت (‪.‬NET Framework)

<div dir="ltr">

| نشانه | علت واقعی | راه‌حل |
| --- | --- | --- |
| `UseBirSignAuthentication` شناخته نمی‌شود | تا نسخهٔ ۶.۰.۰ فایل `.nuspec` فقط `SharedKernel` را اعلام می‌کرد؛ بسته‌های OWIN نصب نمی‌شدند | `Microsoft.Owin.Security.OpenIdConnect`، `Microsoft.Owin.Host.SystemWeb` و `Microsoft.IdentityModel.Protocols.OpenIdConnect` را نصب کنید |
| در زمان اجرا `FileNotFoundException` روی یکی از اسمبلی‌های `Microsoft.IdentityModel.*` | ناسازگاری نسخه بین بسته و پروژه | نسخه‌های آزموده‌شده: OWIN **4.2.3** و IdentityModel **8.22.0**. `bindingRedirect`های `Web.config` را بررسی کنید |
| خطای «claim of type ... was not present» هنگام ارسال فرم | `AntiForgeryConfig.UniqueClaimTypeIdentifier` بازنویسی شده | تنظیم خودتان را **بعد از** `UseBirSignAuthentication` بگذارید |

</div>

## ابزارهای تشخیص

**چه Claimهایی واقعاً رسیده؟**

<div dir="ltr">

```csharp
[Authorize]
public IActionResult WhoAmI() => Json(User.Claims.Select(c => new { c.Type, c.Value }));
```

</div>

**آیا سرور اصلاً به بیرساین می‌رسد؟**

<div dir="ltr">

```bash
curl -sS https://sso.urmia.ir/.well-known/openid-configuration | head -c 200
```

</div>

این را از **همان ماشین یا Container** که برنامه روی آن اجرا می‌شود بزنید، نه از رایانهٔ خودتان. تفاوت DNS و Trust Store بین این دو، منشأ خطاهایی است که در محیط توسعه دیده نمی‌شوند.

**آیا Client و Secret درست‌اند؟**

<div dir="ltr">

```csharp
var token = await _idsService.GetAccessTokenAsync("send_roles_to_ids_scope");
```

</div>

اگر این کار کند، مشکل از اعتبارنامه نیست.

</div>
