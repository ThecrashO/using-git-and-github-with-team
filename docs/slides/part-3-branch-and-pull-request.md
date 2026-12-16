# အပိုင်း ၃ — Conflict မတက်အောင် branch နဲ့ Pull Request သုံးနည်း

[← အပိုင်း ၂](part-2-merge-conflict.md) · [📖 Slide စာရင်း](README.md) · [အပိုင်း ၄ →](part-4-folders-readme-gitignore.md)

အပိုင်း ၂ မှာ conflict ဘာကြောင့် တက်လဲ သိခဲ့ပြီ။ ဒီအပိုင်းမှာ branch နဲ့ Pull Request ကို သုံးပြီး conflict မတက်အောင် ဘယ်လို အလုပ်လုပ်မလဲ၊ တက်လာရင် ဘယ်လို ဖြေရှင်းမလဲ၊ merge နဲ့ rebase ဘာကွာလဲ ဆိုတာ ကြည့်ပါမယ်။ **ဒီသင်ခန်းစာရဲ့ အရေးအကြီးဆုံး အပိုင်းပါ။**

| Slide | ခေါင်းစဉ် |
|---|---|
| [9](#slide-09) | The Golden Rule — main branch ပေါ်မှာ တိုက်ရိုက် မရေးပါနဲ့ |
| [10](#slide-10) | Conflict မတက်အောင် စည်းမျဉ်း ၅ ချက် |
| [11](#slide-11) | Branch နဲ့ အလုပ်လုပ်ပုံ |
| [12](#slide-12) | နေ့စဉ် သုံးမယ့် command များ |
| [13](#slide-13) | Pull Request (PR) ဖွင့်နည်း |
| [14](#slide-14) | Conflict တက်ပြီ — ဘယ်လို ဖြေရှင်းမလဲ |
| [15](#slide-15) | git merge နဲ့ git rebase |

---

<a id="slide-09"></a>

## Slide 9 — The Golden Rule

![Slide 9 — main branch ပေါ်မှာ တိုက်ရိုက် မရေးပါနဲ့](images/slide-09.png)

### ရှင်းပြချက်

ဒီ slide တစ်ခုတည်းကို မှတ်မိရင်တောင် ပြဿနာ တစ်ဝက်လောက် လျော့သွားပါမယ်။

> **`main` branch ပေါ်မှာ တိုက်ရိုက် မရေးပါနဲ့။ အလုပ်တစ်ခု = branch တစ်ခု။**

`main` branch ထဲမှာ **အမြဲ အလုပ်လုပ်တဲ့ code** ပဲ ရှိရပါမယ်။ ကိုယ့်အလုပ် တစ်ခုချင်းစီအတွက် branch သီးသန့် ခွဲပြီး ရေးပါ:

| အလုပ် | Branch |
|---|---|
| Login page လုပ်မယ် | `feature/login-page` |
| Navbar bug ပြင်မယ် | `fix/navbar-overlap` |
| README ပြင်မယ် | `docs/update-readme` |

ရေးပြီးရင် Pull Request နဲ့ `main` ထဲ ပေါင်းပါ။ ဒါဆို တစ်ယောက်ရဲ့ **မပြီးသေးတဲ့ code** က တခြားသူကို မထိခိုက်တော့ပါဘူး။

**ဥပမာ —** `main` က ဆိုင်ရဲ့ မှန်ပြတိုက်ထဲ ပြထားတဲ့ ပစ္စည်းလိုပါပဲ — ဝယ်သူ (user) မြင်ရတာမို့ အမြဲ ကောင်းနေရမယ်။ Branch က နောက်ဖေးက အလုပ်ရုံ — ပြင်ဆင်ပြီး အဆင်သင့်ဖြစ်မှ မှန်ပြတိုက်ထဲ ထည့်တယ်။

### မှတ်ထားရန်

- **`main` = အမြဲ အလုပ်လုပ်တဲ့ code**
- **အလုပ်တစ်ခု = branch တစ်ခု**၊ ပြီးမှ Pull Request နဲ့ ပေါင်း

---

<a id="slide-10"></a>

## Slide 10 — Conflict မတက်အောင် စည်းမျဉ်း ၅ ချက်

![Slide 10 — Conflict မတက်အောင် စည်းမျဉ်း ၅ ချက်](images/slide-10.png)

### ရှင်းပြချက်

ဒီ ၅ ချက်က [Slide 8](part-2-merge-conflict.md#slide-08) ရဲ့ အကြောင်းရင်း ၄ ချက်ကို တိုက်ရိုက် ဖြေရှင်းတာပါ။

| # | စည်းမျဉ်း | ဘာလုပ်ရမလဲ | ဘာကို ကာကွယ်လဲ |
|---|---|---|---|
| ၁ | **အလုပ်တစ်ခု = branch တစ်ခု** | Login page လုပ်မယ်ဆို `feature/login-page` ဆိုပြီး branch သီးသန့် ခွဲ | တစ်ယောက်ရဲ့ code က တခြားသူကို မထိတော့ဘူး |
| ၂ | **မရေးခင် pull အရင်လုပ်** | နေ့တိုင်း အလုပ်မစခင် `main` ကနေ နောက်ဆုံး code ကို ယူ | ကိုယ့် code က အမြဲ နောက်ဆုံး version ပေါ်မှာ ရှိနေမယ် |
| ၃ | **Commit သေးသေး၊ မကြာခဏ** | ပြင်ဆင်ချက် တစ်ခုပြီးတိုင်း commit တစ်ခု | Conflict တက်လည်း ပြင်ရလွယ်တယ် |
| ၄ | **ဘယ်ဖိုင် ဘယ်သူပြင်မလဲ ကြိုပြော** | Group chat ထဲမှာ "`header.js` ကို ကျွန်တော် ပြင်နေတယ်" လို့ ပြော | နှစ်ယောက် တစ်ပြိုင်နက် မပြင်မိတော့ဘူး |
| ၅ | **Pull Request နဲ့မှ merge လုပ်** | တစ်ယောက်ယောက် review လုပ်ပြီးမှ `main` ထဲ ထည့် | မှားတဲ့ code `main` ထဲ မရောက်တော့ဘူး |

> 💡 **စည်းမျဉ်း ၄ က အလွယ်ဆုံးနဲ့ အထိရောက်ဆုံးပါ။** Code တစ်ကြောင်းမှ ရေးစရာ မလိုဘဲ chat မှာ တစ်ကြောင်း ပြောရုံနဲ့ conflict အများစုကို ကာကွယ်နိုင်ပါတယ်။

### မှတ်ထားရန်

- **Branch ခွဲ၊ pull အရင်၊ commit သေး၊ ကြိုပြော၊ PR နဲ့ ပေါင်း**
- ၅ ချက်လုံး အကျင့်ဖြစ်ရင် conflict အများစု မတက်တော့ဘူး

---

<a id="slide-11"></a>

## Slide 11 — Branch နဲ့ အလုပ်လုပ်ပုံ

![Slide 11 — Branch နဲ့ အလုပ်လုပ်ပုံ](images/slide-11.png)

### ရှင်းပြချက်

ပုံမှာ **အပြာရောင် မျဉ်း** က `main` branch၊ **လိမ္မော်ရောင် မျဉ်း** က ကိုယ့် feature branch ပါ။

| အဆင့် | ဘာလုပ်လဲ | Command |
|---|---|---|
| ၁ · Branch ခွဲ | `main` ကနေ `feature/login` ဆိုပြီး branch ခွဲ | `git switch -c feature/login` |
| ၂ · Commit | Branch ပေါ်မှာ code ရေးပြီး commit အသေးလေးတွေ လုပ် | `git commit -m "feat: ..."` |
| ၃ · Push | Branch ကို GitHub ပေါ် တင်ပြီး Pull Request ဖွင့် | `git push -u origin feature/login` |
| ၄ · PR → Review → Merge | Team ထဲက တစ်ယောက်က review လုပ်၊ OK ဆိုမှ `main` ထဲ merge | GitHub website ပေါ်မှာ လုပ်တယ် |

**ပုံရဲ့ အလယ်က အပြာ စက်ဝိုင်းလေးကို သတိထားကြည့်ပါ။** ကိုယ် branch ပေါ်မှာ ရေးနေတုန်း တခြားသူတွေကလည်း `main` ထဲ code ပေါင်းထားနိုင်ပါတယ်။ ဒါကြောင့် **PR မဖွင့်ခင် `main` ကို ပြန် pull လုပ်ပြီး** conflict ရှိမရှိ ကိုယ့်စက်မှာ အရင် စစ်ပါ:

```bash
git pull origin main     # feature branch ပေါ်မှာ ရပ်ပြီး run
```

> 💡 `git switch -c` က Git version အသစ်တွေမှာ ရပါတယ်။ Version အဟောင်းမှာ `git checkout -b feature/login` ကို သုံးပါ — အလုပ်လုပ်ပုံ အတူတူပါပဲ။

### မှတ်ထားရန်

- **Branch ခွဲ → commit → push → PR → review → merge**
- PR မဖွင့်ခင် `main` ကို ပြန် pull ပြီး conflict ကို ကိုယ့်ဘက်မှာ အရင် ဖြေရှင်း

---

<a id="slide-12"></a>

## Slide 12 — နေ့စဉ် သုံးမယ့် command များ

![Slide 12 — နေ့စဉ် သုံးမယ့် command များ](images/slide-12.png)

### ရှင်းပြချက်

ဒါက **နေ့တိုင်း** လုပ်ရမယ့် အစီအစဉ်ပါ။

```bash
# ၁ · အလုပ်မစခင် main ကို update လုပ်
git switch main
git pull origin main

# ၂ · ကိုယ့်အလုပ်အတွက် branch အသစ် ခွဲ
git switch -c feature/login-page

# ၃ · ရေးပြီးရင် ဖိုင်ရွေး၊ ပြီးရင် commit
git status
git add .
git commit -m "feat: add login form"

# ၄ · GitHub ကို ပို့ပြီး Pull Request ဖွင့်
git push -u origin feature/login-page
```

**Command တစ်ခုချင်း —**

| Command | ဘာလုပ်လဲ |
|---|---|
| `git switch main` | `main` branch ကို ပြောင်း |
| `git pull origin main` | တခြားသူတွေ ပေါင်းထားတဲ့ နောက်ဆုံး code ကို GitHub ကနေ ယူ |
| `git switch -c feature/login-page` | Branch အသစ် ဆောက်ပြီး အဲဒီကို ပြောင်း (`-c` = **create**) |
| `git add .` | ပြင်ထားတဲ့ ဖိုင် **အားလုံး** ကို ရွေး (`.` = လက်ရှိ folder တစ်ခုလုံး) |
| `git commit -m "..."` | Save point မှတ် (`-m` = **message**) |
| `git push -u origin feature/login-page` | Branch ကို GitHub ပေါ် တင် (`-u` = **upstream** ချိတ်) |

**သတိထားရမယ့် အချက် ၃ ချက် —**

1. **`git add .` မလုပ်ခင် `git status` ကို အမြဲ ကြည့်ပါ။** `git add .` က ဖိုင်အားလုံးကို ထည့်တာမို့ `.env` လို မထည့်ရမယ့် ဖိုင် ပါသွားနိုင်တယ်။
2. **`-u origin` ကို ပထမဆုံးအကြိမ်ပဲ ထည့်ရတယ်။** Branch ကို GitHub နဲ့ ချိတ်ပြီးသွားရင် နောက်ပိုင်း `git push` ပဲ ရိုက်ရင် ရပြီ။
3. **PR မဖွင့်ခင် feature branch ပေါ်မှာ `git pull origin main` ကို run ပါ။** `main` ရဲ့ code အသစ်တွေကို ကိုယ့် branch ထဲ ပေါင်းပေးတာမို့ conflict ရှိရင် GitHub ပေါ် မရောက်ခင် ကိုယ့်စက်မှာ အရင် ဖြေရှင်းလို့ ရတယ်။

> 💡 Git version အဟောင်းမှာ `git switch -c` အစား `git checkout -b` ကို သုံးပါ။

### မှတ်ထားရန်

- **Pull → branch → add → commit → push** — နေ့တိုင်း ဒီအစဉ်
- `git add .` မလုပ်ခင် **`git status`**

---

<a id="slide-13"></a>

## Slide 13 — Pull Request (PR) ဖွင့်နည်း

![Slide 13 — Pull Request (PR) ဖွင့်နည်း](images/slide-13.png)

### ရှင်းပြချက်

Pull Request (PR) ဆိုတာ **"ကျွန်တော့် branch ကို `main` ထဲ ပေါင်းပေးပါ"** လို့ GitHub ပေါ်မှာ တောင်းဆိုတာပါ။

**GitHub ပေါ်မှာ ဖွင့်တဲ့ အဆင့် —**

1. Branch ကို push လုပ်ပြီး GitHub repo စာမျက်နှာကို ဖွင့်ပါ
2. အဝါရောင် **Compare & pull request** ခလုတ်ကို နှိပ်ပါ
3. **base: `main` ← compare: `feature/login`** ဖြစ်လား စစ်ပါ (ကိုယ့် branch ကို `main` ထဲ ပေါင်းမှာ)
4. Title နဲ့ ဘာလုပ်ထားလဲ ရေးပါ
5. ညာဘက် sidebar ကနေ **Reviewer** ရွေးပြီး **Create pull request** ကို နှိပ်ပါ

**PR description ဥပမာ —**

```markdown
Title: feat: add login form

## ဘာလုပ်ထားလဲ
- Login form နဲ့ validation ထည့်ထားတယ်

## စစ်နည်း
- /login ကို ဖွင့်ပြီး ဝင်ကြည့်ပါ

## Screenshot
(ပုံ ထည့်ရန်)
```

Title ကို commit message ပုံစံအတိုင်း ရေးပါ။ Description မှာ **ဘာလုပ်ထားလဲ၊ ဘယ်လို စစ်ရမလဲ** ရေးပြီး UI ပြင်ရင် screenshot ထည့်ပါ — review လုပ်တဲ့သူ အလွယ်တကူ နားလည်ဖို့ပါ။

**PR ဖွင့်ပြီးရင် —**

```
Review → (ပြင်ခိုင်းရင် ပြင်ပြီး push ထပ်) → Approve → Merge → Branch ဖျက်
```

- Reviewer က ပြင်ခိုင်းရင် **PR အသစ် ဖွင့်စရာ မလိုပါဘူး** — branch ထဲမှာ ပြင်ပြီး push ထပ်လုပ်ရင် PR က အလိုလို update ဖြစ်တယ်
- **Approve ရပြီးမှ Merge** လုပ်ပါ။ ကိုယ့် PR ကို ကိုယ်တိုင် approve လုပ်လို့ မရပါဘူး
- Merge ပြီးရင် branch ကို ဖျက်ပါ (**Delete branch** ခလုတ်)
- GitHub က **"This branch has conflicts that must be resolved"** လို့ ပြရင် merge မလုပ်ခင် conflict ကို အရင် ဖြေရှင်းရပါမယ် ([Slide 14](#slide-14))

### မှတ်ထားရန်

- **base: `main` ← compare: ကိုယ့် branch**
- Description မှာ **ဘာလုပ်လဲ + ဘယ်လို စစ်မလဲ**
- **PR သေးလေ** review လုပ်ရ လွယ်လေ၊ conflict နည်းလေ

---

<a id="slide-14"></a>

## Slide 14 — Conflict တက်ပြီ — ဘယ်လို ဖြေရှင်းမလဲ

![Slide 14 — Conflict တက်ပြီ — ဘယ်လို ဖြေရှင်းမလဲ](images/slide-14.png)

### ရှင်းပြချက်

**အဆင့် ၅ ဆင့် —**

1. **မကြောက်ပါနဲ့** — code တွေ မပျောက်သေးပါဘူး
2. **`git status` နဲ့ conflict ဖြစ်တဲ့ ဖိုင်ကို ရှာ** — `both modified` လို့ ပြတဲ့ ဖိုင်တွေပါ
3. **ဖိုင်ဖွင့်ပြီး ဘယ် code ထားမလဲ ဆုံးဖြတ်** — တခြားသူရဲ့ code ကို နားမလည်ရင် ကိုယ့်သဘောနဲ့ မဖျက်ပါနဲ့၊ **ရေးခဲ့တဲ့သူကို မေးပါ**
4. **`<<<<<<<` `=======` `>>>>>>>` marker တွေကို ဖျက်**
5. **App ကို run ကြည့်ပြီးမှ add + commit**

```bash
# ၂ · ဘယ်ဖိုင်လဲ ရှာ
git status
#   both modified:   src/pages/home.js

# ၅ · ပြင်ပြီးရင်
git add src/pages/home.js
git commit -m "fix: resolve conflict"
```

**VS Code သုံးရင် —** Conflict နေရာမှာ ခလုတ် ၃ ခု ပေါ်လာပါတယ်:

| ခလုတ် | ဘာကို ထားလဲ |
|---|---|
| **Accept Current Change** | ကိုယ့်ဟာ (`HEAD` ဘက်) |
| **Accept Incoming Change** | ဝင်လာတဲ့ဟာ |
| **Accept Both Changes** | နှစ်ခုလုံး |

ခလုတ်ကို နှိပ်လိုက်ရင် marker တွေကိုပါ အလိုလို ဖျက်ပေးပါတယ်။

**အစကနေ ပြန်စချင်ရင် —** ဖြေရှင်းရင်း ရှုပ်သွားရင် ဒီ command နဲ့ merge မလုပ်ခင် အခြေအနေကို ပြန်ရောက်ပါတယ်:

```bash
git merge --abort
```

### မှတ်ထားရန်

- **`git status` → ဖိုင်ဖွင့် → ရွေး → marker ဖျက် → run စစ် → add + commit**
- မသေချာရင် **ရေးခဲ့တဲ့သူကို မေး**၊ ရှုပ်သွားရင် **`git merge --abort`**

---

<a id="slide-15"></a>

## Slide 15 — git merge နဲ့ git rebase

![Slide 15 — git merge နဲ့ git rebase](images/slide-15.png)

### ရှင်းပြချက်

ကိုယ့် branch ပေါ်မှာ အလုပ်လုပ်နေတုန်း `main` ထဲကို တခြားသူတွေရဲ့ code အသစ်တွေ ရောက်လာတတ်ပါတယ်။ အဲဒီ code အသစ်ကို ကိုယ့် branch ထဲ ယူဖို့ **နည်း ၂ မျိုး** ရှိပါတယ် — **merge** နဲ့ **rebase**။ နှစ်ခုလုံးကို **ကိုယ့် feature branch ပေါ်မှာ ရပ်ပြီး** run ရပါတယ်။

```bash
# ကိုယ့်စက်ထဲက main ကို အရင် နောက်ဆုံး ဖြစ်အောင်
git switch main
git pull origin main
git switch feature/login

# နည်း ၁ — merge
git merge main

# နည်း ၂ — rebase
git rebase main
```

| | `git merge main` | `git rebase main` |
|---|---|---|
| ဘာလုပ်လဲ | `main` ရဲ့ commit တွေကို ကိုယ့် branch ထဲ ပေါင်းပြီး **merge commit အသစ်** တစ်ခု ထည့်တယ် | ကိုယ့် commit တွေကို ခဏ ဖယ်ပြီး `main` ရဲ့ နောက်ဆုံး commit **နောက်မှာ တစ်ခုချင်း ပြန်စီ** တယ် |
| History | ဖြစ်ခဲ့တဲ့အတိုင်း ကျန်တယ် | မျဉ်း တစ်ကြောင်းတည်း သန့်သွားတယ် |
| ကောင်းတာ | **လုံခြုံတယ်** — ဘာမှ မပျောက်ဘူး | History ကြည့်ရ ရှင်းတယ် |
| သတိ | Merge commit များရင် history ရှုပ်တယ် | Commit တွေက **ID အသစ်** ဖြစ်သွားတယ် |

ပုံရဲ့ rebase ဘက်မှာ **မီးခိုးရောင် အစက်လေးတွေ** က ကိုယ့် commit တွေရဲ့ မူလ နေရာပါ — rebase လုပ်ပြီးတော့ `main` ရဲ့ နောက်ကို ရွှေ့သွားတယ်။

**ဘာလို့ `main` ကို rebase မလုပ်ရတာလဲ?** — Rebase လုပ်ရင် commit တွေက ID အသစ်နဲ့ ပြန်ဖြစ်လာပါတယ်။ တခြားသူတွေ သုံးနေတဲ့ branch ကို rebase လုပ်ရင် သူတို့ဆီက history နဲ့ မကိုက်တော့ဘဲ အကုန် ရှုပ်ကုန်ပါတယ်။

> **Team စည်းမျဉ်း —** မသေချာရင် **merge** ကို သုံးပါ။ `main` လို အများသုံး branch ကို **ဘယ်တော့မှ rebase မလုပ်ရ**။ Rebase ကို ကိုယ်တစ်ယောက်တည်း သုံးတဲ့ branch မှာပဲ သုံးပါ။

**Rebase ကို သုံးမယ်ဆိုရင် သိထားရမယ့် command —**

| အခြေအနေ | Command |
|---|---|
| Push ပြီးသား ကိုယ့် branch ကို rebase လုပ်ပြီး ပြန် push | `git push --force-with-lease` |
| Rebase လုပ်တုန်း conflict ဖြေရှင်းပြီးရင် | `git add <ဖိုင်>` → `git rebase --continue` |
| Rebase ကို ရပ်ပြီး မူလအတိုင်း ပြန်ချင်ရင် | `git rebase --abort` |

> 💡 Rebase လုပ်နေတုန်း conflict တက်ရင် **Current** နဲ့ **Incoming** က merge နဲ့ ပြောင်းပြန် ဖြစ်တတ်ပါတယ် — Current က `main` ဘက်၊ Incoming က ကိုယ့် commit ဖြစ်နေပါမယ်။ ဒါကလည်း beginner တွေ merge ကို သုံးသင့်တဲ့ အကြောင်းရင်း တစ်ခုပါ။

### မှတ်ထားရန်

- **Merge = လုံခြုံ**၊ **Rebase = history သန့်** ဒါပေမဲ့ commit ID ပြောင်း
- **`main` ကို ဘယ်တော့မှ rebase မလုပ်ရ**
- Beginner team ဆိုရင် **merge** က အလွယ်ဆုံးနဲ့ အလုံခြုံဆုံး

---

[← အပိုင်း ၂](part-2-merge-conflict.md) · [📖 Slide စာရင်း](README.md) · [အပိုင်း ၄ — Folder၊ README၊ .gitignore →](part-4-folders-readme-gitignore.md)
