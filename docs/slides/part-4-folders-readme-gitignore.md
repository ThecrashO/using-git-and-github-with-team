# အပိုင်း ၄ — Project folder ဖွဲ့စည်းပုံ၊ README နဲ့ .gitignore

[← အပိုင်း ၃](part-3-branch-and-pull-request.md) · [📖 Slide စာရင်း](README.md) · [အပိုင်း ၅ →](part-5-naming.md)

Project ကို ဘယ်လို စီရင် conflict နည်းမလဲ၊ team ထဲ လူသစ် ဝင်လာရင် ဘာကို အရင် ဖတ်ရမလဲ၊ ဘယ်ဖိုင်တွေကို GitHub ပေါ် ဘယ်တော့မှ မတင်ရလဲ ဆိုတာကို ဒီအပိုင်းမှာ ကြည့်ပါမယ်။

| Slide | ခေါင်းစဉ် |
|---|---|
| [16](#slide-16) | Folder သေချာဖွဲ့ရင် ဘာကောင်းလဲ |
| [17](#slide-17) | Folder ဖွဲ့စည်းပုံ ဥပမာ |
| [18](#slide-18) | README.md — Project ရဲ့ လမ်းညွှန် |
| [19](#slide-19) | .gitignore နဲ့ .env |

---

<a id="slide-16"></a>

## Slide 16 — Folder သေချာဖွဲ့ရင် ဘာကောင်းလဲ

![Slide 16 — Folder သေချာဖွဲ့ရင် ဘာကောင်းလဲ](images/slide-16.png)

### ရှင်းပြချက်

Folder ဖွဲ့စည်းပုံက **conflict နဲ့ တိုက်ရိုက် ဆိုင်ပါတယ်**။

ဖိုင်အားလုံးကို folder တစ်ခုတည်းထဲ ပုံထားရင်၊ ဒါမှမဟုတ် **ဖိုင်ကြီး တစ်ဖိုင်ထဲမှာ code အကုန် ရေးရင်** လူတိုင်း အဲဒီဖိုင်ကိုပဲ ပြင်ရတော့ conflict အမြဲ တက်ပါတယ်။ ဖိုင်သေးသေးလေးတွေ ခွဲပြီး folder နေရာတကျ ထားရင် တစ်ယောက်က login ပိုင်း၊ တစ်ယောက်က profile ပိုင်း သီးသန့် ပြင်လို့ ရပါတယ်။

| ကောင်းတာ | ဘာကြောင့်လဲ |
|---|---|
| **ဖိုင်ရှာရ လွယ်တယ်** | Folder နာမည် ကြည့်တာနဲ့ ဘာဖိုင်တွေ ရှိလဲ ချက်ချင်း သိတယ် |
| **Conflict နည်းတယ်** | တစ်ယောက်တစ်နေရာ ခွဲပြင်လို့ ဖိုင်တူကို မထိမိဘူး |
| **Project ကြီးလာလည်း မရှုပ်ဘူး** | ဖိုင် ရာနဲ့ချီ ဖြစ်လာလည်း နေရာတကျ ရှိနေတယ် |

> **စည်းမျဉ်း တစ်ခုတည်း —** ဖိုင်ကို **သူ့အလုပ်အလိုက်** (ဘာလုပ်လဲ) folder ထဲ ထည့်ပါ။ UI အပိုင်းလေးတွေက `components/` ထဲ၊ စာမျက်နှာတွေက `pages/` ထဲ။

### မှတ်ထားရန်

- **ဖိုင်ကြီး တစ်ဖိုင် = conflict အမြဲ**၊ ဖိုင်သေးသေး ခွဲ = conflict နည်း
- ဖိုင်ကို **အလုပ်အလိုက်** folder ထဲ ထည့်

---

<a id="slide-17"></a>

## Slide 17 — Folder ဖွဲ့စည်းပုံ ဥပမာ

![Slide 17 — Folder ဖွဲ့စည်းပုံ ဥပမာ](images/slide-17.png)

### ရှင်းပြချက်

Web project တစ်ခုအတွက် ရိုးရှင်းတဲ့ ဥပမာပါ။

```
my-project/
├── README.md
├── .gitignore
├── docs/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── utils/
│   └── assets/
└── tests/
```

| Folder / ဖိုင် | ဘာထည့်လဲ |
|---|---|
| `README.md` | Project အကြောင်း၊ run နည်း ([Slide 18](#slide-18)) |
| `.gitignore` | Git ထဲ မထည့်ရမယ့် ဖိုင်စာရင်း — `node_modules/`၊ `.env` ([Slide 19](#slide-19)) |
| `docs/` | စာရွက်စာတမ်းများ |
| `src/` | **Code အားလုံး** ဒီထဲမှာ |
| `src/components/` | ပြန်သုံးလို့ရတဲ့ UI အပိုင်းလေးတွေ (button၊ navbar) |
| `src/pages/` | စာမျက်နှာ တစ်ခုချင်း (home၊ login) |
| `src/services/` | API ဒါမှမဟုတ် database နဲ့ ချိတ်တဲ့ code |
| `src/utils/` | နေရာတိုင်းမှာ သုံးတဲ့ helper function |
| `src/assets/` | ပုံ၊ font၊ CSS |
| `tests/` | Test ဖိုင်များ |

Project ရဲ့ **အပြင်ဘက်ဆုံး folder** မှာ `README.md` နဲ့ `.gitignore` ရှိရပါမယ်။ Code အားလုံးကို `src/` ထဲ ထည့်ပြီး အလုပ်အလိုက် ခွဲထားပါတယ်။

React၊ Laravel၊ Flutter စတဲ့ framework ပေါ် မူတည်ပြီး folder နာမည်တွေ နည်းနည်း ကွဲနိုင်ပါတယ်။ **အရေးကြီးတာက team တစ်ခုလုံး ပုံစံတူ သုံးဖို့ပါ။**

> 💡 ဒီ folder ပုံစံအတိုင်း ဆောက်ထားတဲ့ project အစစ်ကို [git-team-practice](https://github.com/ThecrashO/git-team-practice) repo မှာ ကြည့်လို့ ရပါတယ်။

### မှတ်ထားရန်

- **README + .gitignore** က အပြင်ဆုံးမှာ၊ **code အားလုံး** က `src/` ထဲမှာ
- Framework အလိုက် ကွဲနိုင်တယ် — **team တစ်ခုလုံး ပုံစံတူ** ဖြစ်ဖို့ အရေးကြီးတယ်

---

<a id="slide-18"></a>

## Slide 18 — README.md — Project ရဲ့ လမ်းညွှန်

![Slide 18 — README.md — Project ရဲ့ လမ်းညွှန်](images/slide-18.png)

### ရှင်းပြချက်

GitHub မှာ repo ကို ဖွင့်လိုက်တာနဲ့ ဖိုင်စာရင်းရဲ့ အောက်မှာ **README ကို အလိုလို ပြပေးပါတယ်**။ ဒါကြောင့် လူတိုင်း အရင်ဆုံး မြင်ရတဲ့ ဖိုင်ပါ။

> **စည်းမှတ် —** Team ထဲ လူသစ် ဝင်လာရင် **ဘယ်သူ့ကိုမှ မမေးဘဲ README ကို ဖတ်ရုံနဲ့** project ကို run နိုင်ရမယ်။

**README ဥပမာ —**

```markdown
# Shop App
Online ဈေးဆိုင် website (React + Node.js)

## Setup
1. git clone <repo-url>
2. npm install
3. .env.example ကို .env အဖြစ် copy ကူး
4. npm run dev

## Team rules
- Branch: feature/..., fix/...
- Commit: feat: ..., fix: ...
```

**ဘာတွေ ထည့်မလဲ —**

| အပိုင်း | ဥပမာ |
|---|---|
| Project က ဘာလဲ | တစ်ကြောင်းနဲ့ ရှင်းပြ |
| Run နည်း | Clone ကနေ `npm run dev` ထိ အဆင့်လိုက် |
| လိုအပ်တာ | Node version၊ `.env` ထဲ လိုတဲ့ key နာမည်တွေ |
| Team စည်းမျဉ်း | Branch၊ commit၊ naming |
| Folder ဖွဲ့စည်းပုံ | ဘာ ဘယ်မှာ ရှိလဲ |

**Markdown အခြေခံ —** `.md` ဆိုတာ Markdown ဖိုင်ပါ။

| ရေးပုံ | ဖြစ်လာတာ |
|---|---|
| `# ခေါင်းစဉ်` | ခေါင်းစဉ်ကြီး |
| `## ခေါင်းစဉ်` | ခေါင်းစဉ်ငယ် |
| `- စာ` | Bullet စာရင်း |
| `1. စာ` | နံပါတ်စဉ် စာရင်း |
| `` `code` `` | Code |

> ⚠️ Setup နည်း ပြောင်းသွားရင် **အဲဒီ Pull Request ထဲမှာပဲ README ကိုပါ တစ်ခါတည်း ပြင်ပါ** — မဟုတ်ရင် README က အဟောင်း ဖြစ်ကျန်ခဲ့ပါမယ်။

### မှတ်ထားရန်

- README = **project ရဲ့ လမ်းညွှန်**၊ GitHub မှာ အရင်ဆုံး မြင်ရတယ်
- လူသစ်က **မမေးဘဲ run နိုင်** ရမယ်
- Setup ပြောင်းရင် README ကိုပါ ပြင်

---

<a id="slide-19"></a>

## Slide 19 — .gitignore နဲ့ .env

![Slide 19 — .gitignore နဲ့ .env](images/slide-19.png)

### ရှင်းပြချက်

**`.gitignore` — Git ထဲ မထည့်ရမယ့် ဖိုင်စာရင်း**

`.gitignore` က Git ကို **"ဒီဖိုင်တွေကို မကြည့်နဲ့"** လို့ ပြောတဲ့ ဖိုင်ပါ။ Project ရဲ့ အပြင်ဘက်ဆုံး folder မှာ ထားရပါတယ်။

```gitignore
# npm install နဲ့ ပြန်ထုတ်လို့ရတယ်
node_modules/

# Password နဲ့ key
.env

# Build output
dist/

# Log ဖိုင်
*.log
```

> ⚠️ **Comment ကို သီးသန့် စာကြောင်းမှာ ရေးပါ။** Slide ပုံထဲမှာ comment ကို pattern နဲ့ တစ်ကြောင်းတည်း ရေးပြထားပေမဲ့ `.gitignore` မှာ `#` က **စာကြောင်းရဲ့ အစမှာ ရှိမှ** comment ဖြစ်ပါတယ်။ `node_modules/   # ...` လို ရေးရင် Git က စာကြောင်း တစ်ခုလုံးကို ဖိုင်နာမည်အဖြစ် ယူလို့ `node_modules/` ကို ignore **မလုပ်တော့ပါဘူး**။

| Pattern | အဓိပ္ပာယ် |
|---|---|
| `node_modules/` | နောက်ဆုံးက `/` = **folder** — `npm install` နဲ့ ပြန်ထုတ်လို့ရပြီး အရမ်းကြီးလို့ မတင်ဘူး |
| `.env` | Password နဲ့ key ပါတဲ့ ဖိုင် |
| `dist/` | Build output — `npm run build` နဲ့ ပြန်ထုတ်လို့ ရတယ် |
| `*.log` | `*` = ဘာမဆို — `.log` နဲ့ ဆုံးတဲ့ ဖိုင်အားလုံး |

GitHub မှာ repo အသစ် ဖွင့်တဲ့အခါ **Add .gitignore** ကနေ Node၊ Python စတဲ့ template ကို ရွေးလို့ ရပါတယ် — အစကနေ ကိုယ်တိုင် ရေးစရာ မလိုပါဘူး။

**Commit လုပ်ပြီးသား ဖိုင်ဆိုရင် —**

`.gitignore` က **commit မလုပ်ရသေးတဲ့** ဖိုင်တွေကိုပဲ ignore လုပ်ပါတယ်။ အရင် commit လုပ်ပြီးသား ဖိုင်ဆိုရင် `.gitignore` ထဲ ထည့်ရုံနဲ့ မပျောက်ပါဘူး — Git ထဲကနေ အရင် ထုတ်ပြီး commit ပြန်လုပ်ရပါမယ်:

```bash
git rm --cached .env
git commit -m "chore: stop tracking .env"
```

`--cached` ကြောင့် ဖိုင်က **Git ထဲကပဲ ထွက်သွားပြီး ကိုယ့်စက်ထဲမှာ ကျန်ပါတယ်**။

**`.env` — Password နဲ့ secret key ထားတဲ့ ဖိုင်**

```
DB_PASSWORD=your-password
API_KEY=your-api-key
```

Database password၊ API key လို လျှို့ဝှက်ချက်တွေကို code ထဲ တိုက်ရိုက် မရေးဘဲ `.env` ထဲမှာ ထားပါတယ်။

- **`.env` ကို GitHub ပေါ် ဘယ်တော့မှ မတင်ရ။** တင်မိရင် တခြားသူတွေ ယူသုံးနိုင်တယ်။ Public repo ဆိုရင် key ရှာတဲ့ bot တွေက မိနစ်ပိုင်းအတွင်း ရှာတွေ့တတ်တယ်။
- **တင်မိရင် password နဲ့ key တွေကို ချက်ချင်း ပြောင်းပါ။** နောက်မှ ဖိုင်ကို ဖျက်လိုက်လည်း Git history ထဲမှာ ကျန်နေသေးလို့ပါ။
- **`.env.example` ကို တင်ပါ။** Key နာမည်တွေပဲ ပါပြီး တကယ့် တန်ဖိုး မပါရ — team က ဘယ် key တွေ လိုလဲ သိအောင်ပါ။ တကယ့် တန်ဖိုးတွေကို လုံခြုံတဲ့ နည်းနဲ့ သီးသန့် ပေးပါ။

```
# .env.example
DB_PASSWORD=
API_KEY=
```

### မှတ်ထားရန်

- `.gitignore` ထဲမှာ **`node_modules/`၊ `.env`၊ `dist/`** — comment ကို **သီးသန့် စာကြောင်း** မှာ
- **`.env` ကို ဘယ်တော့မှ မတင်ရ**၊ `.env.example` ကို တင်
- Commit ပြီးသား ဖိုင်ကို ignore လုပ်ချင်ရင် **`git rm --cached`**

---

[← အပိုင်း ၃](part-3-branch-and-pull-request.md) · [📖 Slide စာရင်း](README.md) · [အပိုင်း ၅ — နာမည်ပေးနည်း →](part-5-naming.md)
