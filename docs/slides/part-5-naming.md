# အပိုင်း ၅ — ဖိုင်၊ branch၊ commit နာမည်ပေးနည်း

[← အပိုင်း ၄](part-4-folders-readme-gitignore.md) · [📖 Slide စာရင်း](README.md) · [အနှစ်ချုပ် →](summary-and-practice.md)

နာမည်ကောင်းကောင်း ပေးထားရင် ဖိုင်ကို ဖွင့်မကြည့်ဘဲ ဘာလဲ သိတယ်၊ branch စာရင်းကို ကြည့်ရုံနဲ့ ဘယ်သူ ဘာလုပ်နေလဲ သိတယ်၊ history ကို ဖတ်ရုံနဲ့ ဘာဖြစ်ခဲ့လဲ သိတယ်။ ဒီအပိုင်းမှာ ဖိုင်၊ branch၊ commit message နာမည်ပေးနည်းကို ကြည့်ပါမယ်။

| Slide | ခေါင်းစဉ် |
|---|---|
| [20](#slide-20) | ဖိုင်နဲ့ Folder နာမည်ပေးနည်း |
| [21](#slide-21) | နာမည် မကောင်း / ကောင်း |
| [22](#slide-22) | Branch နာမည်ပေးနည်း |
| [23](#slide-23) | Commit message ရေးနည်း |

---

<a id="slide-20"></a>

## Slide 20 — ဖိုင်နဲ့ Folder နာမည်ပေးနည်း

![Slide 20 — ဖိုင်နဲ့ Folder နာမည်ပေးနည်း](images/slide-20.png)

### ရှင်းပြချက်

နာမည်ပေးပုံ **၅ မျိုး** ရှိပါတယ်။ စကားလုံး နှစ်လုံး "user profile" ကို နမူနာ ယူကြည့်ရအောင်:

| ပုံစံ | ရေးပုံ | ဥပမာ | ဘယ်မှာ သုံးလဲ |
|---|---|---|---|
| **kebab-case** | စကားလုံးကြား **dash (`-`)** ခံ | `user-profile/` · `login-form.css` | Folder၊ CSS၊ ပုံဖိုင် |
| **PascalCase** | စကားလုံးတိုင်း **စာလုံးကြီး** နဲ့ စ | `UserProfile.jsx` | React / Vue component |
| **camelCase** | ပထမစကားလုံး အသေး၊ နောက်တွေ **အကြီး** နဲ့ စ | `getUserName()` | JavaScript variable၊ function |
| **snake_case** | စကားလုံးကြား **underscore (`_`)** ခံ | `user_profile.py` | Python ဖိုင်၊ database column |
| **UPPER_SNAKE_CASE** | အကုန် **စာလုံးကြီး** + underscore | `API_BASE_URL` | Constant၊ `.env` variable |

**စည်းမျဉ်း ၄ ချက် —**

- **Space မထည့်ရ** — `login form.js` ❌ → `login-form.js` ✅
- **English နဲ့ပဲ ပေး** — မြန်မာစာ ဖိုင်နာမည်က တချို့ tool နဲ့ server တွေမှာ ပြဿနာ ဖြစ်တတ်တယ်
- **ဖတ်တာနဲ့ ဘာလဲ သိရမယ်** — `file1.js` ❌ → `price-calculator.js` ✅
- **Team တစ်ခုလုံး ပုံစံတူ** — ဘယ်ပုံစံ သုံးမလဲ team က ရွေးပြီး README ထဲ ရေးထားပါ

Programming language တစ်ခုချင်းမှာ ဓလေ့ ကွဲနိုင်ပါတယ်။ အရေးကြီးဆုံးက **team တစ်ခုလုံး ပုံစံတူ သုံးဖို့** ပါ။

### မှတ်ထားရန်

- **Folder/ဖိုင် = kebab-case**၊ **Component = PascalCase**၊ **JS function = camelCase**၊ **Python = snake_case**၊ **.env = UPPER_SNAKE_CASE**
- Space မထည့်၊ English နဲ့ပဲ၊ team တစ်ခုလုံး ပုံစံတူ

---

<a id="slide-21"></a>

## Slide 21 — နာမည် မကောင်း / ကောင်း

![Slide 21 — နာမည် မကောင်း / ကောင်း](images/slide-21.png)

### ရှင်းပြချက်

| ❌ မကောင်း | ဘာလို့ မကောင်းလဲ | ✅ ကောင်း |
|---|---|---|
| `New Folder (2)/` | ထဲမှာ ဘာရှိလဲ ဖွင့်မကြည့်ရင် မသိဘူး | `user-profile/` |
| `final_final_v3.js` | ဘယ်ဟာ နောက်ဆုံးလဲ မသိဘူး | `login-form.js` |
| `test123.js` | ဘာကို test လုပ်တာလဲ မသိဘူး | `price-calculator.test.js` |
| `ဓာတ်ပုံ အသစ်.png` | Space + မြန်မာစာ | `logo-dark.png` |
| `Login Form.JS` | Space + အကြီးအသေး ရော | `LoginForm.jsx` |

**ဘာလို့ ပြဿနာ ဖြစ်လဲ —**

- **Version ကို နာမည်ထဲ မထည့်ပါနဲ့** (`v2`၊ `final`၊ `new`) — ဒါက Git မသုံးခင် အကျင့်ပါ။ Git က history ကို မှတ်ပေးပြီးသားမို့ မလိုတော့ပါဘူး။
- **Space ပါရင်** command line မှာ နာမည်ကို `"..."` နဲ့ ပိတ်ရတယ်၊ URL မှာ `%20` ဖြစ်သွားတယ်။
- **မြန်မာစာ ပါရင်** တချို့ tool နဲ့ server တွေမှာ ဖိုင်ရှာမတွေ့တာ၊ စာလုံး ပျက်တာ ဖြစ်တတ်တယ်။
- **အကြီးအသေး ရောရင်** Windows မှာ `login.js` နဲ့ `Login.js` ကို ဖိုင်တူလို့ ယူပေမဲ့ Linux server မှာ ဖိုင်နှစ်ခု ကွဲတယ် — ကိုယ့်စက်မှာ အလုပ်လုပ်ပြီး server ပေါ်ရောက်မှ "file not found" error တက်တတ်တယ်။

> **စည်းမှတ် —** နာမည် ကြည့်တာနဲ့ ဖိုင်ထဲမှာ ဘာရှိလဲ သိရမယ်။

### မှတ်ထားရန်

- **Version (v2၊ final) ကို နာမည်ထဲ မထည့်ရ** — Git က မှတ်ပေးပြီးသား
- **စာလုံးအသေး + dash + English** က အလုံခြုံဆုံး

---

<a id="slide-22"></a>

## Slide 22 — Branch နာမည်ပေးနည်း

![Slide 22 — Branch နာမည်ပေးနည်း](images/slide-22.png)

### ရှင်းပြချက်

Branch နာမည်ကို ဒီပုံစံနဲ့ ပေးပါ:

```
type/short-description
```

ရှေ့က **type** က ဘာအမျိုးအစား အလုပ်လဲ ပြပြီး နောက်က အပိုင်းက ဘာလုပ်နေလဲ တိုတိုလေး ရေးတာပါ။

| Type | ဘယ်အချိန် သုံးလဲ | ဥပမာ |
|---|---|---|
| `feature/` | Feature အသစ် ထည့်တဲ့အခါ | `feature/login-page` |
| `fix/` | Bug ပြင်တဲ့အခါ | `fix/navbar-overlap` |
| `docs/` | စာရွက်စာတမ်း ပြင်တဲ့အခါ | `docs/update-readme` |
| `refactor/` | အလုပ်လုပ်ပုံ မပြောင်းဘဲ code ပြန်စီတဲ့အခါ | `refactor/api-service` |

**စည်းမျဉ်း —** စာလုံးအသေးပဲ · စကားလုံးကြား `-` ခံ · တိုတိုနဲ့ ရှင်းရှင်း

ဒီလို ပေးထားရင် GitHub ပေါ်မှာ branch စာရင်းကို ကြည့်ရုံနဲ့ **ဘယ်သူ ဘာလုပ်နေလဲ** သိနိုင်ပါတယ်။

**မပေးရမယ့် နာမည်တွေ —** `test`၊ `my-branch`၊ `aung-new`၊ `asdf` — ဘာလုပ်နေလဲ ဘယ်သူမှ မသိပါဘူး။

**Branch ဆောက်တဲ့ command —**

```bash
git switch -c feature/login-page
```

> 💡 Branch က **`/`** (`feature/login-page`)၊ commit message က **`:`** (`feat: add login form`) သုံးပါတယ်။ Branch မှာ `feature/`၊ commit မှာ `feat:` လို့ တိုပြီး ရေးတာကိုလည်း သတိထားပါ။

### မှတ်ထားရန်

- **`type/short-description`** — `feature/`၊ `fix/`၊ `docs/`၊ `refactor/`
- စာလုံးအသေး၊ dash ခံ၊ တိုတိုရှင်းရှင်း

---

<a id="slide-23"></a>

## Slide 23 — Commit message ရေးနည်း

![Slide 23 — Commit message ရေးနည်း](images/slide-23.png)

### ရှင်းပြချက်

Commit message က **"ဒီ commit မှာ ဘာလုပ်လိုက်လဲ"** ဆိုတာကို ရှင်းပြတာပါ။ ဒီပုံစံနဲ့ ရေးပါ:

```
type: ဘာလုပ်လိုက်လဲ
```

ဒီပုံစံကို **Conventional Commits** လို့ ခေါ်ပါတယ်။

| ✅ ကောင်း | ❌ မကောင်း | ဘာလို့ မကောင်းလဲ |
|---|---|---|
| `feat: add login form` | `update` | ဘာကို update လဲ |
| `fix: correct total price` | `fix bug` | ဘယ် bug လဲ |
| `docs: update setup steps` | `asdf` | အဓိပ္ပာယ် မရှိ |
| `refactor: split api service` | `final changes` | ဘာပြောင်းလဲ မသိ |

**Type များ —**

| Type | အဓိပ္ပာယ် |
|---|---|
| `feat` | Feature အသစ် |
| `fix` | Bug ပြင် |
| `docs` | စာရွက်စာတမ်း |
| `refactor` | အလုပ်လုပ်ပုံ မပြောင်းဘဲ code ပြန်စီ |
| `test` | Test ထည့် |
| `chore` | Setting၊ package လို ထိန်းသိမ်းရေး အလုပ် |

**ရေးနည်း အကြံ —**

- Message ကို English လို `add`၊ `fix`၊ `update`၊ `remove` လို **ကြိယာ** နဲ့ စပြီး တိုတိုရှင်းရှင်း ရေးတာ ဓလေ့ပါ
- **Commit တစ်ခု = အလုပ်တစ်ခု** — ဒါဆို message ရေးရတာလည်း လွယ်တယ်
- "update"၊ "fix bug" လို message တွေဆိုရင် တစ်လကြာလို့ history ပြန်ကြည့်တဲ့အခါ ဘာလုပ်ခဲ့လဲ ဘယ်သူမှ မသိတော့ပါဘူး

ကောင်းကောင်း ရေးထားရင် `git log --oneline` က ဒီလို ဖတ်လို့ကောင်းပါတယ်:

```
c876b30 docs: add README and practice tasks
197425d test: add tests for price utils
3b91d06 feat: add product list and shopping cart
e50f3a1 chore: set up Vite project with Vitest
```

### မှတ်ထားရန်

- **`type: ဘာလုပ်လိုက်လဲ`** — `feat:`၊ `fix:`၊ `docs:`၊ `refactor:`၊ `test:`
- **Commit တစ်ခု = အလုပ်တစ်ခု**
- `update`၊ `fix bug`၊ `asdf` ❌

---

[← အပိုင်း ၄](part-4-folders-readme-gitignore.md) · [📖 Slide စာရင်း](README.md) · [အနှစ်ချုပ်နဲ့ လေ့ကျင့်ခန်း →](summary-and-practice.md)
