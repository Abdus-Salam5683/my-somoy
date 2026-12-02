# সময় (Shomoy)

কাজের তালিকা, অভ্যাস, ফোকাস টাইমার, টাইম ব্লক, নোট আর আয়-ব্যয়ের হিসাব, সাথে সাবস্ক্রিপশন আর অ্যাডমিন প্যানেল।

**ওয়েবসাইট আর সার্ভার (API) একই ফোল্ডারে।** একটা Git রিপো, একটা Vercel প্রজেক্ট, এক সেট Environment Variable। ওয়েবসাইট আর সার্ভারকে আলাদা করে জোড়া দিতে হয় না, তাই `API_URL` লাগে না, আর `CLIENT_URL`-ও সাধারণত লাগে না।

## ফোল্ডারের গঠন

```
shomoy/
├── app/                    ← পেজগুলো (Next.js)
│   ├── (app)/              ← আজ, কাজ, অভ্যাস, ফোকাস, নোট, টাকা, বিশ্লেষণ, প্ল্যান, সেটিংস, অ্যাডমিন
│   ├── api/[...path]/      ← সব /api/... রিকোয়েস্ট এখানে আসে, তারপর server/ ফোল্ডারে যায়
│   └── auth/               ← অ্যাপ থেকে লগইন
├── components/             ← স্ক্রিনের অংশগুলো (React)
├── lib/                    ← ব্রাউজারের লজিক: স্টোর, তারিখ, ভাষা
├── server/                 ← ব্যাকএন্ড
│   ├── app.ts              ← লগইন, সেশন, সিডিউল, নোট, কাজ, অভ্যাস…
│   ├── routes/             ← আয়-ব্যয়, পেমেন্ট ও কুপন, অ্যাডমিন, বিশ্লেষণ
│   ├── repo/               ← MongoDB (আর টেস্টের জন্য মেমোরি স্টোর)
│   ├── plans.ts            ← Free/Pro সীমা, রোল আর অনুমতি
│   ├── schemas.ts          ← ইনপুট যাচাই (zod)
│   ├── mini-express.ts     ← ছোট রাউটার, যেটা API-কে Next.js-এর ভেতরে চালায়
│   └── instance.ts         ← ডাটাবেস সংযোগ (একবারই হয়)
├── test/                   ← সার্ভারের ৩০টি টেস্ট
├── public/                 ← আইকন, ফন্ট
├── .env.example            ← কোন কোন মান লাগবে
└── package.json            ← একটাই
```

## নিজের কম্পিউটারে চালানো

```bash
npm install
cp .env.example .env.local      # Windows: copy .env.example .env.local
npm run dev
```

ব্রাউজারে খুলুন **http://localhost:3000**। সার্ভার আলাদা করে চালাতে হয় না, এটা ওয়েবসাইটের সাথেই চলে।

- `.env.local`-এ `MONGODB_URI` খালি রাখলে ডেটা মেমোরিতে থাকে, যা রিস্টার্ট দিলে মুছে যায়। শুধু পরীক্ষার জন্য।
- Google ছাড়া পরীক্ষা করতে `.env.local`-এ `ALLOW_DEV_LOGIN=true` দিন। এই সুবিধা শুধু লোকালে কাজ করে।

| কমান্ড | কাজ |
|---|---|
| `npm run dev` | ডেভেলপমেন্ট (http://localhost:3000) |
| `npm run build` | লাইভের জন্য বিল্ড |
| `npm start` | বিল্ড করা সংস্করণ চালানো |
| `npm test` | সার্ভারের ৩০টি টেস্ট |
| `npm run typecheck` | TypeScript যাচাই |

## Vercel-এ লাইভ করা

1. ফোল্ডারটা GitHub-এ একটা রিপোতে পুশ করুন।
2. Vercel → **Add New → Project** → রিপোটা বেছে নিন। Framework হবে **Next.js** (নিজে থেকেই ধরে)। বাকি সব যেমন আছে রাখুন।
3. **Environment Variables**-এ যোগ করুন:

   | নাম | উদাহরণ |
   |---|---|
   | `MONGODB_URI` | `mongodb+srv://shomoyadmin:Pass1234@cluster0.mwvgh.mongodb.net/shomoyDB?retryWrites=true&w=majority` |
   | `GOOGLE_CLIENT_ID` | `690959272455-xxxx.apps.googleusercontent.com` |
   | `JWT_SECRET` | লম্বা এলোমেলো লেখা (নিচের কমান্ড দিয়ে বানান) |
   | `SUPER_ADMIN_EMAILS` | `abdus.salam06111997@gmail.com` |
   | `API_RATE_LIMIT` | `600` (ঐচ্ছিক) |

   `JWT_SECRET` বানাতে: `node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"`

4. **Deploy** চাপুন।
5. **MongoDB Atlas → Network Access → Add IP Address → `0.0.0.0/0`** দিন, কারণ Vercel-এর IP নির্দিষ্ট নয়।
6. **Google Cloud Console → Credentials → আপনার Client ID → Authorized JavaScript origins**-এ যোগ করুন:
   - `http://localhost:3000`
   - `https://আপনার-প্রজেক্ট.vercel.app`
   - নিজের ডোমেইন থাকলে সেটাও, যেমন `https://shomoy.com.bd`

**পরীক্ষা:** খুলুন `https://আপনার-প্রজেক্ট.vercel.app/api/health`
- `{"ok":true,"store":"mongo"}` দেখালে সব ঠিক আছে।
- কোনো সমস্যা থাকলে `reason` (কারণ) আর `fix` (কী করবেন) লেখা আসবে। ওয়েবসাইট তখনও খোলে।

> Environment Variable বদলালে **Deployments → ⋯ → Redeploy** দিতে হয়।
> আগের আলাদা `shomoy-server` আর ওয়েবসাইটের Vercel প্রজেক্টগুলো এখন আর লাগবে না, মুছে দিতে পারেন।

## প্রথম সুপার অ্যাডমিন

`SUPER_ADMIN_EMAILS`-এ যে Gmail দিয়েছেন, সেটা দিয়ে লগইন করুন। নামের পাশে 👑 দেখাবে, আর সাইডবারে "অ্যাডমিন" অংশ আসবে। তারপর **অ্যাডমিন → ব্যবসার সেটিংস**-এ bKash/Nagad নম্বর, দাম, ফ্রি ট্রায়ালের দিন আর ঘোষণা দিন।

## অন্য কোথাও চালানো (Render, Railway, VPS)

এটা একটা সাধারণ Next.js প্রজেক্ট:
- **Build:** `npm install && npm run build`
- **Start:** `npm start`
- Environment Variable একই।
# my-somoy
