# 🎮 سيرفر ماينكرافت على GitHub

سيرفر **PaperMC** (الأداء الأفضل) يعمل داخل Docker ويشتغل تلقائياً عبر **GitHub Actions**.

| | GitHub Hosted | Self-Hosted |
|---|---|---|
| التكلفة | مجاني في مستودع **Public** | تكلفة سيرفر VPS صغير |
| مدة التشغيل | 6 ساعات كحد أقصى لكل تشغيل | حتى 5 أيام لكل تشغيل (أو دائم) |
| يحتاج نفق playit.gg | ✅ نعم | ❌ لا (يفتح المنفذ مباشرة) |
| الخريطة تُحفظ | في Cache (تبقى بين التشغيلات) | على القرص بشكل دائم |

> ⚠️ **نقطة مهمة**: سيرفرات GitHub المجانية (Hosted) **لا تقبل اتصالات واردة** من اللاعبين.
> لذلك نستخدم نفق **playit.gg** لتحويل المنفذ 25565 إلى عنوان عام يراه اللاعبون.

---

## 📁 محتويات المستودع

```
.
├── .github/workflows/
│   ├── minecraft-github-hosted.yml   ← سيرفر على متشغّل GitHub (6 ساعات)
│   └── minecraft-self-hosted.yml     ← سيرفر دائم على جهازك/VPS
├── compose.yaml                     ← إعدادات Docker (السيرفر + نفق playit)
├── server.properties                 ← إعدادات اللعبة
├── eula.txt                          ← الموافقة على رخصة Minecraft
├── plugins/                          ← ضع هنا ملفات الإضافات (.jar)
├── .env.example                     ← متغيرات البيئة (انسخها إلى .env)
└── .gitignore
```

---

## ⚡ التشغيل السريع (5 خطوات)

الخطوات الكاملة بالتفصيل موجودة في **[دليل-التشغيل.md](دليل-التشغيل.md)**.

### 1) أنشئ المستودع
```
github.com → New repository → Name: minecraft-server → Public → Create
```

### 2) ارفع الملفات
ارفع كل محتويات هذا المجلد إلى المستودع (زر `Add file → Upload files`).
تأكد أن `.github/workflows/minecraft-github-hosted.yml` مرفوع.

### 3) أنشئ حساب playit.gg (مرة واحدة فقط)
1. سجّل في <https://playit.gg>
2. من القائمة → **Agents** → **Add Agent** → اختر **Docker**
3. **انسخ الـ SECRET KEY** (يُعرض مرة واحدة فقط)

### 4) أضف المفتاح في GitHub
```
المستودع → Settings → Secrets and variables → Actions → New repository secret
Name:  PLAYIT_SECRET_KEY
Value: المفتاح الذي نسخته
```

### 5) شغّل السيرفر
```
المستودع → Actions → "Minecraft Server (GitHub Hosted)" → Run workflow → Run
```
بعد ٢–٣ دقائق سيظهر في سجل التشغيل **العنوان العام** الذي تعطيه للاعبين.

---

## 🔗 كيف ينضم اللاعبون

1. افتح اللعبة → **Multiplayer** → **Direct Connection**
2. الصق العنوان الظاهر في سجل التشغيل (مثل `xyz-abc.joinmc.link`)
3. اضغط **Join Server**

> اللعبة المستخدمة: **Minecraft Java Edition** (وليس Bedrock).

---

## ⚙️ تغيير الإعدادات

| ماذا تريد؟ | كيف؟ |
|---|---|
| إصدار ماينكرافت | غيّر `MC_VERSION` في `.env` (مثل `26.3` أو `1.21.11`) |
| حجم الرام | غيّر `MC_MEMORY` (مثل `4G`، `8G`) |
| عدد اللاعبين | غيّر `MC_MAX_PLAYERS` |
| الصعوبة | غيّر `MC_DIFFICULTY` (`easy`/`normal`/`hard`) |
| قائمة بيضاء | `MC_ENABLE_WHITELIST=TRUE` + `MC_WHITELIST=Steve,Alex` |
| الإضافات (Plugins) | ضع ملفات `.jar` داخل مجلد `plugins/` في المستودع |
| إعدادات متقدمة | عدّل `server.properties` |

> ملاحظة: التعديل على `.env` داخل GitHub يتم من `Settings → Secrets and variables → Actions`
> كـ **Repository variables**، أو من ملف `.env` في المستودع مباشرة.

---

## 🔌 إضافة Plugins

ضع ملف `.jar` داخل مجلد `plugins/` **في المستودع** (وليس `data/` — لأن `data/` محفوظ في الكاش).
مجلد `plugins/` مُربوط بالحاوية، فتُنسخ محتوياته إلى مجلد plugins داخل السيرفر عند كل تشغيل.

أعد تشغيل الـ Workflow بعد الرفع لتطبيق الإضافة.

> ⚠️ الإضافة يجب أن تكون متوافقة مع Paper/Bukkit. إذا كان اسمها يحتوي رقماً
> (مثل `EssentialsX-2.20.1`) فهي تتطلب API بنفس الرقم — وإلا لن تعمل.

---

## 🧹 حذف الخريطة والبدء من جديد

```
المستودع → Actions → اختر الكاش mc-world-* → Delete
```
أو من داخل التشغيل: اضغط **Cancel run** ثم احذف الكاش من `Actions → Caches`.

---

## 🆘 حل المشاكل

| المشكلة | السبب | الحل |
|---|---|---|
| `PLAYIT_SECRET_KEY is missing` | المفتاح غير موجود | أعد الخطوة 4 |
| `Secret key invalid` | مفتاح خاطئ أو منسوخ ناقص | أنشئ Agent جديداً في playit.gg |
| السيرفر يتوقف بعد 6 ساعات | حد GitHub Hosted | استخدم Self-Hosted أو شغّل التشغيل التلقائي كل يوم |
| `Connection timed out` | النفق لم يجهز | انتظر دقيقة أو تحقق من سجل `mc-tunnel` |
| `Unsupported version` | إصدار غير موجود | تحقق من <https://fill.papermc.io/v3/projects/paper> |

---

## 📄 المصادر

- [PaperMC API](https://fill.papermc.io/v3/projects/paper) — قائمة الإصدارات
- [itzg/docker-minecraft-server](https://github.com/itzg/docker-minecraft-server) — صورة Docker
- [itzg/docker-minecraft-server docs](https://docker-minecraft-server.readthedocs.io/) — كل متغيرات البيئة
- [playit.gg](https://playit.gg) — خدمة النفق
- [GitHub Actions limits](https://docs.github.com/en/actions/reference/limits) — الحدود الرسمية
- [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) — مواصفات الأجهزة
