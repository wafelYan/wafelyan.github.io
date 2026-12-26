# Web3 — هوية DID لـ Wafel Yan (did:web)

حزمة جاهزة لنشر هوية لامركزية مجانية، بدون بطاقة.

## ما تم إنجازه

- توليد زوج مفاتيح **Ed25519** (مفتاح عام + مفتاح خاص).
- إنشاء **DID**:
  `did:web:wafelyan.github.io`
- إنشاء وثيقة DID: `.well-known/did.json`
- إنشاء صفحة الملف الشخصي: `index.html`
- إنشاء ملف تعطيل Jekyll: `.nojekyll` (حتى تُنشر الملفات المخفية).

## الملفات

| الملف | الوظيفة |
|---|---|
| `.well-known/did.json` | وثيقة DID (المفتاح العام + طرق التحقق) |
| `index.html` | صفحة الملف الشخصي |
| `.nojekyll` | يجعل GitHub Pages ينشر المجلد كما هو |
| `keys/public-key.txt` | المفتاح العام + DID + بصمة المفتاح |

## النشر على GitHub Pages (مجاني، بدون بطاقة)

1. أنشئ حساب GitHub باسم المستخدم **`wafelyan`** بالضبط.
2. أنشئ مستودعاً (Repository) عاماً اسمه **`wafelyan.github.io`**.
3. ارفع الملفات:
   - `index.html`
   - `.nojekyll`
   - `.well-known/did.json`
4. من **Settings → Pages**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `/ (root)`
   - Save
5. انتظر 1–3 دقائق، ثم افتح:
   `https://wafelyan.github.io/.well-known/did.json`

إذا ظهرت الوثيقة، فالهوية اللامركزية جاهزة.

## هوية Nostr (مرتبطة بالـ DID)

- `npub`: `npub1auyfk236w7tmktsqdrn9tq4dw0ywhrqqxtpns5cjcqukrmd5txmq3arrkz`
- المفتاح العام (hex): `ef089b2a3a7797bb2e0068e65582ad73c8eb8c0032c3385312c03961edb459b6`
- عنوان NIP-05: `wafel@wafelyan.github.io` (ملف `.well-known/nostr.json`)
- الملفات: `.well-known/nostr.json`، `nostr/profile-event.json` (ملف التعريف موقّع).

## التحقق

- رابط وثيقة DID:
  `https://wafelyan.github.io/.well-known/did.json`
- ملف NIP-05:
  `https://wafelyan.github.io/.well-known/nostr.json`
- DID:
  `did:web:wafelyan.github.io`
- بصمة المفتاح العام:
  `z6MkqJUj4L7ECLqJXW73CBf5TKeSivCywx12qqSK6fT4zTcg`

## أمان مهم

- احفظ المفتاحين الخاصين في مكانين آمنين.
- لا تشاركهما في محادثة أو منشور عام.
- هذان المفتاحان يحكمان هويتك. من يملكهما يستطيع التوقيع باسمك.

## حدود هذه الهوية

- هذا **DID** يثبت أنك تملك المفتاح الخاص. لا يثبت أن Wafel Yan شخص حقيقي.
- لا يُستخدم للبنوك أو الحكومة أو التوصيل الموثّق.
- الشهادات (VCs) التالية ستكون **تصريحاً ذاتياً** ما لم تصدرها جهة موثوقة.
