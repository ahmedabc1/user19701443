# ArPatch

إطار Xposed يعمل **بدون روت**: يحقن مكتبة Xposed داخل APK التطبيق المستهدف بدلًا من تعديل النظام.
A rootless Xposed framework that patches the target APK instead of the system.

> ArPatch مبني على [LSPatch (نسخة JingMatrix)](https://github.com/JingMatrix/LSPatch)، وهو بدوره مبني على [LSPosed / Vector](https://github.com/JingMatrix/Vector).
> ArPatch is a fork of JingMatrix/LSPatch. All credit for the core goes to the LSPatch, LSPosed and Vector authors.

## ما الجديد مقارنة بـ LSPatch v1.2

| | التغيير |
|---|---|
| 🛠 #140 | محاذاة المكتبات الأصلية (native libs) على **16KB** داخل التطبيق المرقّع، وربط ELF بـ `max-page-size=16384`، لإصلاح الكراش على أجهزة أندرويد 15+ ذات صفحات الذاكرة 16KB |
| 🛠 #138 | تجاوز رقم الإصدار (`--version-code`) صار يُطبَّق على **كل** ملفات الـ split APKs، فلم يعد التثبيت يفشل بـ `INSTALL_FAILED_INVALID_APK` |
| ✨ #119 | إعداد **"المثبّت"** في الصفحة الرئيسية: اختيار اسم المثبّت الذي يُسجَّل عند التثبيت الصامت عبر Shizuku (مثل `com.android.vending`) |
| 🎨 | هوية جديدة: الاسم ArPatch، والحزمة `io.github.arpatch.manager`، وفحص التحديثات من مستودعك أنت |
| 🌍 | الواجهة العربية مكتملة، ومعها النصوص الجديدة |

## التغيير لاسمك الخاص

كل الهوية في ثلاثة أسطر في أعلى `build.gradle.kts`:

```kotlin
val brandName by extra("ArPatch")
val brandRepo by extra("YOUR_GITHUB_USER/ArPatch")   // لفحص التحديثات
val defaultManagerPackageName by extra("io.github.arpatch.manager")
```

وإذا غيّرت اسم الحزمة، غيّره أيضًا في `share/java/src/main/java/org/lsposed/lspatch/share/Constants.java`.

## البناء

**من GitHub (الأسهل):** ارفع المشروع إلى مستودع جديد. سيبني GitHub Actions تلقائيًا ملفَّي الـ APK والـ jar، وتجدهما في تبويب Actions تحت Artifacts. ولإصدار نسخة رسمية: `git tag v1.0 && git push --tags`.

**توقيع ثابت (مهم):** أضف أسرار المستودع `KEY_STORE` (ملف jks بترميز base64) و`KEY_STORE_PASSWORD` و`ALIAS` و`KEY_PASSWORD`. بدونها يُوقَّع بمفتاح debug، وسيتعذّر تحديث التطبيق فوق نسخة سابقة.

**محليًا:** تحتاج JDK 21 وAndroid SDK 37 وNDK `29.0.13113456` وCMake 4.x:

```bash
git clone --recurse-submodules <repo>
./gradlew buildRelease      # النتيجة في out/release/
```

## الاستخدام

- **عبر التطبيق:** ثبّت `manager-*.apk` واتبع الواجهة.
- **عبر الكمبيوتر:** `java -jar lspatch-*.jar --manager target.apk`

## الترخيص

GPL-3.0، مثل المشروع الأصلي. أي نسخة توزّعها يجب أن تنشر كودها المصدري بالترخيص نفسه.
