# بنية مشروع Respect Master — المرحلة الأولى

```text
respect-master/
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── discord/
│   │   │   │   │   ├── login/route.ts
│   │   │   │   │   └── callback/route.ts
│   │   │   │   ├── logout/route.ts
│   │   │   │   └── me/route.ts
│   │   │   ├── admin/
│   │   │   │   ├── roles/route.ts
│   │   │   │   └── audit/route.ts
│   │   │   └── bootstrap/owner/route.ts
│   │   ├── dashboard/page.tsx
│   │   ├── login/page.tsx
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── lib/
│   │   ├── audit.ts
│   │   ├── discord.ts
│   │   ├── env.ts
│   │   ├── prisma.ts
│   │   ├── rbac.ts
│   │   ├── security.ts
│   │   └── session.ts
│   └── middleware.ts
├── .env.example
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
```

## حدود الثقة

- `middleware.ts`: فحص تنقل أولي لوجود Cookie فقط، وليس مصدراً لاتخاذ قرار الصلاحيات.
- `lib/session.ts`: التحقق من الجلسة في قاعدة البيانات وحساب المستوى والصلاحيات.
- `lib/rbac.ts`: بوابة التفويض التي يجب أن تستدعيها كل واجهة API محمية.
- `api/*`: التحقق الفعلي قبل إرجاع بيانات الإدارة أو تنفيذ التغيير.
- `lib/discord.ts`: جميع اتصالات Discord السرية من الخادم فقط.
