# Respect Master — Phase 1

منصة إدارية Full-Stack لسيرفر FiveM، تعتمد على Next.js App Router وTypeScript وPostgreSQL وPrisma، مع Discord OAuth2 وجلب الرتب الفعلية باستخدام Bot API.

> هذه حزمة المرحلة الأولى: البنية، قاعدة البيانات، المصادقة، الجلسات، ومكوّن RBAC. لا تحتوي على لوحات الإدارة التشغيلية للمرحلة الثانية.

## 1) المتطلبات

- Node.js 20.9 أو أحدث
- PostgreSQL 15 أو أحدث، أو قاعدة PostgreSQL مُدارة مثل Supabase
- Discord Application وDiscord Bot موجود في السيرفر المستهدف
- صلاحية `Server Members Intent` مفعلة في Discord Developer Portal للبوت إذا كانت مطلوبة بحسب إعدادات البوت

## 2) إعداد Discord

1. افتح Discord Developer Portal وأنشئ Application.
2. من OAuth2 أضف Redirect URL مطابقاً تماماً لقيمة `DISCORD_REDIRECT_URI`، محلياً:
   `http://localhost:3000/api/auth/discord/callback`
3. انسخ Application ID إلى `DISCORD_CLIENT_ID`.
4. أنشئ/انسخ Client Secret إلى `DISCORD_CLIENT_SECRET`.
5. أنشئ Bot من تبويب Bot، وأضفه إلى السيرفر المستهدف.
6. انسخ Bot Token إلى `DISCORD_BOT_TOKEN`.
7. انسخ Server ID إلى `DISCORD_GUILD_ID`.
8. فعّل Developer Mode في Discord، ثم انسخ Discord User ID لحساب المؤسس الأول إلى `INITIAL_OWNER_DISCORD_ID`.
9. لا تضع أي سر داخل متغير يبدأ بـ `NEXT_PUBLIC_`.

يحتاج البوت إلى أن يكون عضواً في السيرفر، وأن يستطيع قراءة بيانات الأعضاء. طلب `GET /guilds/{guild_id}/members/{user_id}` يتم بتوثيق Bot Token من الخادم.

## 3) متغيرات البيئة

انسخ `.env.example` إلى `.env` ثم املأ القيم:

| المتغير | الوصف |
|---|---|
| `DATABASE_URL` | رابط PostgreSQL |
| `DISCORD_CLIENT_ID` | Application ID |
| `DISCORD_CLIENT_SECRET` | OAuth2 Client Secret |
| `DISCORD_BOT_TOKEN` | Bot Token |
| `DISCORD_REDIRECT_URI` | رابط Callback المسجل في Discord |
| `DISCORD_GUILD_ID` | Discord Server ID |
| `SESSION_SECRET` | سر عشوائي لا يقل عن 32 حرفاً |
| `INITIAL_OWNER_DISCORD_ID` | Discord User ID للمؤسس الأول |
| `APP_URL` | أصل الموقع |
| `SESSION_TTL_DAYS` | مدة الجلسة بالأيام، افتراضياً 7 |

إنشاء سر جلسة:
```bash
openssl rand -base64 48
```

## 4) تشغيل المشروع

```bash
npm install
cp .env.example .env
# عدّل .env قبل المتابعة
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

افتح `http://localhost:3000`.

## 5) إعداد أول مؤسس وربط Role IDs

يتيح `INITIAL_OWNER_DISCORD_ID` للمؤسس المحدد الدخول الأولي بعد نجاح OAuth والتحقق من عضويته في السيرفر، حتى قبل إعداد أي Role ID داخل قاعدة البيانات.

بعد دخول المؤسس، تُضاف معرفات الرتب الحقيقية في جدول `discord_roles` (سيتم توفير واجهة الإدارة في المرحلة التالية). مثال SQL لربط رتبة مالك فعلية:

```sql
INSERT INTO discord_roles
  (discord_role_id, name, admin_level, permissions, is_enabled, created_at, updated_at)
VALUES
  ('PUT_REAL_DISCORD_ROLE_ID_HERE',
   'Owner',
   'FOUNDER',
   ARRAY['ROLE_MANAGEMENT','USER_MANAGEMENT','SYSTEM_SETTINGS','AUDIT_READ']::"PermissionKey"[],
   true, NOW(), NOW());
```

استبدل القيمة بمعرف رتبة حقيقي من سيرفرك. لا تستخدم أسماء الرتب لتحديد الصلاحيات؛ الاسم وصفي فقط، بينما القرار مبني على Discord Role ID.

ملاحظة: بعد إدخال Role ID، يجب أن يكون المستخدم حاملاً لهذه الرتبة في Discord حتى تُزامن له عند تسجيل الدخول التالي.

## 6) مسارات المرحلة الأولى

| المسار | الوظيفة |
|---|---|
| `GET /api/auth/discord/login` | بدء OAuth2 مع state |
| `GET /api/auth/discord/callback` | تبادل code، التحقق من العضوية، مزامنة الرتب، إنشاء الجلسة |
| `POST /api/auth/logout` | إبطال الجلسة |
| `GET /api/auth/me` | بيانات المستخدم وصلاحياته الحالية |
| `GET /api/admin/roles` | قراءة ربط الرتب للمؤسسين فقط |
| `POST /api/admin/roles` | إنشاء/تحديث Role ID للمؤسسين فقط |
| `GET /api/admin/audit` | قراءة سجل التدقيق للمؤسسين فقط |

## 7) آلية الحماية

- OAuth2 state عشوائي ومتحقق منه عبر Cookie من نوع HttpOnly.
- لا يتم الاحتفاظ بـ Discord Access Token بعد جلب هوية المستخدم.
- يتم جلب رتب العضو من Discord Bot API حصراً على الخادم.
- تتم مزامنة الرتب الموجودة مسبقاً في جدول `discord_roles` فقط؛ الرتب غير المعروفة لا تمنح أي صلاحية.
- تُخزن بصمة SHA-256 لرمز الجلسة في قاعدة البيانات، بينما تحفظ قيمة الرمز في Cookie من نوع HttpOnly وSecure في الإنتاج.
- يتم فحص الجلسة والصلاحيات داخل Route Handler، وليس عبر إخفاء عناصر الواجهة فقط.
- يتم اختيار أعلى مستوى إداري، مع دمج الصلاحيات المستقلة من جميع الرتب.
- سجل التدقيق لا يوفّر عمليات تعديل أو حذف عبر API.

## 8) ملاحظات إنتاجية مهمة قبل الإطلاق

1. استخدم HTTPS في الإنتاج واضبط `APP_URL` وRedirect URI على النطاق النهائي.
2. خزّن الأسرار في Secret Manager لدى مزود الاستضافة، وليس في Git.
3. امنع مستخدم قاعدة البيانات الخاص بالتطبيق من تعديل/حذف جدول `audit_logs` في الإنتاج، واستخدم صلاحيات DB منفصلة أو Trigger لمنع UPDATE/DELETE؛ حماية التطبيق وحدها لا تجعل السجل غير قابل للتلاعب من مسؤول قاعدة البيانات.
4. أضف Rate Limiting على مسارات OAuth وواجهات الإدارة قبل الإطلاق العام.
5. اضبط سياسة تدوير الأسرار، نسخ PostgreSQL الاحتياطية، ومراقبة أخطاء Discord.
6. لا تعتبر `INITIAL_OWNER_DISCORD_ID` بديلاً دائماً عن Role IDs؛ أزله بعد إنشاء وتأكيد صلاحيات المؤسسين الفعلية.
7. اختبر تسجيل الدخول بحساب مؤسس، وحساب بلا رتبة، وحساب غير عضو في السيرفر، وحالة توقف البوت أو فقدانه صلاحية قراءة العضو.

## 9) رفع المشروع إلى GitHub

أنشئ مستودعاً فارغاً باسم `respect-master` في حساب GitHub، ثم من مجلد المشروع:

```bash
git init
git add .
git commit -m "feat: bootstrap Respect Master phase one"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/respect-master.git
git push -u origin main
```

تأكد أن `.env` غير مضاف إلى Git؛ ملف `.gitignore` يستثنيه.

## 10) حدود هذه المرحلة

- لا توجد بيانات تجريبية أو حسابات وهمية.
- لم يتم بناء لوحات التقارير والرقابة والمهام وTX بعد؛ هذه ضمن المرحلة الثانية.
- تسجيل الخروج يسجل خروج الجلسة الحالية فقط، ويترك الجلسات الأخرى مستقلة.
- حالة المستخدم `isActive` تبقى مفعلة إذا كان لديه جلسة أخرى صالحة.
- واجهة ربط Role IDs الحالية عبر API محمية؛ واجهة المؤسسين المرئية ستأتي في المرحلة التالية.
