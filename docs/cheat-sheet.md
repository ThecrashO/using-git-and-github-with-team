# Git Cheat Sheet — Team နဲ့ Git သုံးနည်း

Command တစ်ခုခု မေ့သွားရင် ဒီစာမျက်နှာကို ပြန်ကြည့်ပါ။ ကွင်းထဲက slide နံပါတ်က [slide ဖိုင်](../slides/using-git-and-github-with-team.pptx) ထဲက နံပါတ်ပါ။

[← README ကို ပြန်သွား](../README.md)

---

## 📖 သိထားရမယ့် စကားလုံး ၈ လုံး (slide 3)

| စကားလုံး | အဓိပ္ပာယ် |
|---|---|
| **Repository (repo)** | Project ဖိုင်တွေနဲ့ history အားလုံး သိမ်းထားတဲ့ folder |
| **Commit** | ပြင်ဆင်ချက်တွေကို save point တစ်ခုအဖြစ် မှတ်ထားတာ |
| **Branch** | main ကို မထိဘဲ သီးသန့် ရေးလို့ရတဲ့ လမ်းခွဲ |
| **Merge** | Branch နှစ်ခုကို တစ်ခုတည်း ဖြစ်အောင် ပြန်ပေါင်းတာ |
| **Clone** | GitHub ပေါ်က repo ကို ကိုယ့်စက်ထဲ ကူးယူတာ |
| **Push** | ကိုယ့် commit တွေကို GitHub ပေါ် တင်တာ |
| **Pull** | GitHub ပေါ်က နောက်ဆုံး code ကို ကိုယ့်စက်ထဲ ဆွဲယူတာ |
| **Pull Request (PR)** | "ကျွန်တော့် branch ကို main ထဲ ပေါင်းပေးပါ" လို့ GitHub ပေါ်မှာ တောင်းဆိုတာ |

> ⚠️ `git pull` နဲ့ **Pull Request** က နာမည်ဆင်ပေမဲ့ လုံးဝ မတူပါဘူး။ `git pull` က code ကို ကိုယ့်စက်ထဲ ဆွဲယူတာ၊ Pull Request က GitHub ပေါ်မှာ main ထဲ ပေါင်းခွင့် တောင်းတာပါ။

---

## ⚙️ ပထမဆုံး တစ်ခါပဲ — Setup (slide 5)

```bash
# Git install ဖြစ်မဖြစ် စစ်
git --version

# ကိုယ့်နာမည်နဲ့ email (ကွန်ပျူတာ တစ်လုံးမှာ တစ်ခါပဲ)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"   # GitHub account ဖွင့်ထားတဲ့ email နဲ့ တူအောင်

# git pull လုပ်ရင် merge နဲ့ ပေါင်းဖို့ (Mac/Linux မှာ မဖြစ်မနေ run ပါ၊ Windows မှာ run ထားလည်း ရတယ်)
git config --global pull.rebase false

# Team repo ကို ကိုယ့်စက်ထဲ ကူးယူ (project တစ်ခုမှာ တစ်ခါ)
git clone https://github.com/team/project.git
cd project
```

> 💡 Repo link ကို GitHub repo စာမျက်နှာရဲ့ အစိမ်းရောင် **`<> Code`** ခလုတ်မှာ ရပါတယ်။

---

## 🔍 အခြေအနေ စစ် — မသေချာတိုင်း run ပါ

ဒီ command တွေက **ဘာမှ မပြောင်းပါဘူး**၊ ကြည့်ရုံပဲ ကြည့်တာမို့ ကြိုက်သလောက် run လို့ ရပါတယ်။

```bash
git status          # အခု ဘာဖြစ်နေလဲ — ဘယ် branch ပေါ် ရောက်နေလဲ၊ ဘာဖိုင် ပြင်ထားလဲ
git log --oneline   # အရင်က ဘာ commit တွေ လုပ်ခဲ့လဲ
git branch          # branch စာရင်း (* ပါတာက အခု ရောက်နေတဲ့ branch)
```

---

## 🔁 နေ့စဉ် အလုပ်လုပ်ပုံ (slide 11–12)

### 🆕 အလုပ်အသစ် စမယ်

```bash
# 1. main ကို update လုပ်
git switch main
git pull origin main

# 2. ကိုယ့်အလုပ်အတွက် branch အသစ် ခွဲ
git switch -c feature/login-page

# 3. ရေးပြီးရင် — ပြင်ဆင်ချက် တစ်ခု ပြီးတိုင်း (တစ်နေ့ အကြိမ်ကြိမ်)
git status                         # မထည့်ချင်တဲ့ ဖိုင် (.env စသည်) မပါဘူးလား အရင် စစ်
git add .
git commit -m "feat: add login form"

# 4. Push မလုပ်ခင် — main ရဲ့ code အသစ်ကို ကိုယ့် branch ထဲ ယူ
git pull origin main               # conflict ရှိရင် ဒီမှာ ကိုယ့်စက်ထဲ အရင် ဖြေရှင်း

# 5. GitHub ပေါ် တင် (ဒီ branch အတွက် ပထမဆုံးအကြိမ်)
git push -u origin feature/login-page
```

ပြီးရင် GitHub website မှာ **Pull Request** ဖွင့်ပါ — အောက်က **📬 Pull Request** အပိုင်းမှာ ကြည့်ပါ။

### 🔁 မနေ့က အလုပ်ကို ဆက်လုပ်မယ်

```bash
git switch feature/login-page      # -c မပါ — ရှိပြီးသား branch ကို သွားတာ
git pull origin main               # တခြားသူတွေ ပေါင်းထားတာ ယူ
# ... ရေး → git add → git commit ...
git push                           # ဒုတိယအကြိမ်ကစပြီး -u မလို
```

### Commit၊ Push၊ PR — ဘယ်လောက် ခဏခဏ

| လုပ်ရပ် | ဘာလဲ | ဘယ်လောက် ခဏခဏ |
|---|---|---|
| **Commit** | ကိုယ့်စက်ထဲမှာ save point လုပ်တာ | ပြင်ဆင်ချက် တစ်ခု ပြီးတိုင်း |
| **Push** | ကိုယ့် branch ကို GitHub ပေါ် တင်တာ (main ကို မထိဘူး) | တစ်နေ့ အနည်းဆုံး တစ်ခါ |
| **Pull Request** | main ထဲ ပေါင်းခွင့် တောင်းတာ | **အလုပ်တစ်ခုလုံး ပြီးမှ တစ်ခါပဲ** |

> 💡 Git version အဟောင်းမှာ `git switch -c` အစား **`git checkout -b`**၊ `git switch` အစား **`git checkout`** ကို သုံးပါ။

---

## 📬 Pull Request — GitHub website ပေါ်မှာ (slide 13)

PR က **Git command မဟုတ်ပါဘူး**။ GitHub website ပေါ်မှာ ခလုတ်နှိပ်ပြီး ဖွင့်တာပါ။

1. Branch ကို push လုပ်ပြီး GitHub repo ကို ဖွင့်
2. **Compare & pull request** ကို နှိပ် (မပေါ်ရင် **Pull requests** tab → **New pull request**)
3. **base: main ← compare: feature/login-page** ဖြစ်လား စစ်
4. Title နဲ့ ဘာလုပ်ထားလဲ ရေး
5. ညာဘက်က **Reviewers** မှာ reviewer ရွေးပြီး **Create pull request**

**ဖွင့်ပြီးရင်:** Review → ပြင်ခိုင်းရင် ပြင်ပြီး push ထပ် → Approve → Merge → Branch ဖျက်

> 💡 Reviewer က ပြင်ခိုင်းရင် **PR အသစ် ဖွင့်စရာ မလိုပါဘူး**။ ကိုယ့် branch မှာ ပြင်၊ commit၊ `git push` လုပ်ရုံပါပဲ — ရှိပြီးသား PR ထဲကို အလိုလို ဝင်သွားပါတယ်။

**PR description ပုံစံ:**

```markdown
Title: feat: add login form

## ဘာလုပ်ထားလဲ
- Login form နဲ့ validation ထည့်ထားတယ်

## စစ်နည်း
- /login ကို ဖွင့်ပြီး ဝင်ကြည့်ပါ

## Screenshot
(UI ပြင်ရင် ပုံ ထည့်ပါ)
```

**Merge ပြီးရင် ကိုယ့်စက်မှာ:**

```bash
git switch main
git pull origin main
git branch -d feature/login-page   # ကိုယ့်စက်ထဲက branch ကို ဖျက်
```

---

## ⚔️ Conflict တက်ရင် (slide 6–8၊ 14)

**Conflict ဆိုတာ** — လူနှစ်ယောက်က **ဖိုင်တူ၊ စာကြောင်းတူ** ကို မတူအောင် ပြင်ပြီး ပေါင်းတဲ့အခါ Git က "ဘယ်ဟာ ယူရမလဲ" လို့ လူကို မေးတာပါ။ **Error မဟုတ်ပါဘူး။**

**ဖိုင်ထဲမှာ ဒီလို မြင်ရမယ်:**

```
<<<<<<< HEAD
title = "Welcome"          ← ကိုယ့် code
=======
title = "Hello"            ← ဝင်လာတဲ့ code
>>>>>>> feature/home-page
```

**ဖြေရှင်းနည်း ၅ ဆင့်:**

1. မကြောက်ပါနဲ့ — code တွေ မပျောက်သေးဘူး
2. `git status` နဲ့ conflict ဖြစ်တဲ့ ဖိုင်ကို ရှာ (`both modified` လို့ ပြတယ်)
3. ဖိုင်ဖွင့်ပြီး ဘယ် code ထားမလဲ ဆုံးဖြတ် — **မသေချာရင် ရေးခဲ့တဲ့သူကို မေး**
4. `<<<<<<<`၊ `=======`၊ `>>>>>>>` marker ၃ မျိုးလုံးကို ဖျက်
5. App ကို run ကြည့်ပြီးမှ add + commit

```bash
git status
#  both modified: src/pages/home.js

git add src/pages/home.js
git commit -m "fix: resolve conflict"
```

> 💡 **VS Code** မှာ conflict နေရာပေါ်မှာ **Accept Current** (ကိုယ့်ဟာ) / **Accept Incoming** (ဝင်လာတဲ့ဟာ) / **Accept Both** (နှစ်ခုလုံး) ခလုတ်တွေ ပေါ်လာပါတယ်။

> 💡 ဖြေရှင်းရင်း ရှုပ်သွားလို့ အစကနေ ပြန်စချင်ရင် `git merge --abort` ကို run ပါ — merge မလုပ်ခင် အခြေအနေကို ပြန်ရောက်ပါတယ်။

---

## 🧭 Conflict မတက်အောင် စည်းမျဉ်း ၅ ချက် (slide 9–10)

> ⭐ **The Golden Rule — main branch ပေါ်မှာ တိုက်ရိုက် မရေးပါနဲ့။ အလုပ်တစ်ခု = branch တစ်ခု။**

| # | စည်းမျဉ်း | ဘာကို ကာကွယ်လဲ |
|---|---|---|
| 1 | အလုပ်တစ်ခု = branch တစ်ခု | main ပေါ်မှာ အားလုံး တိုက်ရိုက် ရေးတာ |
| 2 | မရေးခင် pull အရင်လုပ် | Pull မလုပ်ဘဲ ကြာကြာ ရေးတာ (ကြာလေ ကွာလေ) |
| 3 | Commit သေးသေး၊ မကြာခဏ | Commit တစ်ခုထဲ အများကြီး ထည့်တာ |
| 4 | ဘယ်ဖိုင် ဘယ်သူ ပြင်မလဲ team ကို ကြိုပြော | ဖိုင်တူ၊ နေရာတူကို နှစ်ယောက် ပြင်တာ |
| 5 | Pull Request နဲ့မှ merge လုပ် | မှားတဲ့ code main ထဲ ရောက်တာ |

---

## 🔀 merge နဲ့ rebase (slide 15)

| | `git merge main` | `git rebase main` |
|---|---|---|
| ဘာလုပ်လဲ | ပေါင်းပြီး merge commit အသစ် ထည့်တယ် | ကိုယ့် commit တွေကို main ရဲ့ နောက်ကို ရွှေ့တယ် |
| ကောင်းတာ | History အမှန်အတိုင်း ကျန်ပြီး လုံခြုံတယ် | History တစ်ကြောင်းတည်း သန့်တယ် |
| သတိ | Merge commit တွေ များရင် history ရှုပ်တယ် | Commit ID အသစ် ဖြစ်သွားလို့ အများသုံး branch မှာ ပြဿနာ ဖြစ်တယ် |

> ⚠️ **Team စည်းမျဉ်း — မသေချာရင် merge ကို သုံးပါ။ main လို အများသုံး branch ကို ဘယ်တော့မှ rebase မလုပ်ရ။**

---

## 🙈 .gitignore နဲ့ .env (slide 19)

**.gitignore** — Git ထဲ မထည့်ရမယ့် ဖိုင်စာရင်း။ Project ရဲ့ အပြင်ဘက်ဆုံး folder မှာ ထားပါ။

```gitignore
node_modules/   # npm install နဲ့ ပြန်ထုတ်လို့ ရတယ်
.env            # password, key
dist/           # build output
*.log           # log ဖိုင်
```

**.env** — Password နဲ့ secret key ထားတဲ့ ဖိုင်

```
DB_PASSWORD=your-password
API_KEY=your-api-key
```

- ⚠️ **.env ကို GitHub ပေါ် ဘယ်တော့မှ မတင်ရ။** တင်မိရင် password နဲ့ key တွေကို **ချက်ချင်း ပြောင်းပါ** — ဖိုင်ကို နောက်မှ ဖျက်လည်း Git history ထဲမှာ ကျန်နေလို့ပါ။
- ✅ **.env.example** ကို တင်ပါ — key နာမည်တွေပဲ ပါပြီး တကယ့် တန်ဖိုး မပါရ။
- Commit လုပ်ပြီးသား ဖိုင်ဆိုရင် .gitignore ထဲ ထည့်ရုံနဲ့ မပျောက်ဘူး — Git ထဲကနေ အရင် ထုတ်ရမယ်:

```bash
git rm --cached .env      # Git ထဲကပဲ ထုတ်တာ၊ ကိုယ့်စက်ထဲက ဖိုင် ကျန်တယ်
git commit -m "chore: stop tracking .env"
```

---

## 🏷️ နာမည်ပေးနည်း (slide 20–23)

### ဖိုင်နဲ့ folder

| ပုံစံ | ဥပမာ | ဘယ်မှာ သုံးလဲ |
|---|---|---|
| kebab-case | `user-profile/` · `login-form.css` | Folder၊ CSS၊ ပုံဖိုင် |
| PascalCase | `UserProfile.jsx` | React / Vue component |
| camelCase | `getUserName()` | JavaScript variable၊ function |
| snake_case | `user_profile.py` | Python ဖိုင်၊ database column |
| UPPER_SNAKE_CASE | `API_BASE_URL` | Constant၊ .env variable |

**စည်းမျဉ်း:** Space မထည့်ရ · English နဲ့ပဲ ပေး · ဖတ်တာနဲ့ ဘာလဲ သိရမယ် · Team တစ်ခုလုံး ပုံစံတူ

| ❌ မကောင်း | ဘာလို့လဲ |
|---|---|
| `New Folder (2)/` | ဘာလဲ မသိ |
| `final_final_v3.js` | ဘယ်ဟာ နောက်ဆုံးလဲ |
| `test123.js` | ဘာ test လဲ |
| `ဓာတ်ပုံ အသစ်.png` | Space + မြန်မာစာ |

### Branch — `type/short-description`

| type | ဘယ်အချိန် သုံးလဲ | ဥပမာ |
|---|---|---|
| `feature/` | Feature အသစ် ထည့်တဲ့အခါ | `feature/login-page` |
| `fix/` | Bug ပြင်တဲ့အခါ | `fix/navbar-overlap` |
| `docs/` | စာရွက်စာတမ်း ပြင်တဲ့အခါ | `docs/update-readme` |
| `refactor/` | အလုပ်လုပ်ပုံ မပြောင်းဘဲ code ပြန်စီတဲ့အခါ | `refactor/api-service` |

စာလုံးအသေးပဲ · စကားလုံးကြား `-` ခံ · တိုတိုနဲ့ ရှင်းရှင်း

### Commit message — `type: ဘာလုပ်လိုက်လဲ`

| ✅ ကောင်း | ❌ မကောင်း |
|---|---|
| `feat: add login form` | `update` — ဘာကို update လဲ |
| `fix: correct total price` | `fix bug` — ဘယ် bug လဲ |
| `docs: update setup steps` | `asdf` — အဓိပ္ပာယ် မရှိ |
| `refactor: split api service` | `final changes` — ဘာပြောင်းလဲ မသိ |

`feat` = feature အသစ် · `fix` = bug ပြင် · `docs` = စာရွက်စာတမ်း · `refactor` = code ပြန်စီ · `test` = test ထည့်

---

## 🩹 မှားသွားရင် ဘာလုပ်မလဲ

| ဖြစ်တာ | ပြင်နည်း |
|---|---|
| Branch မခွဲဘဲ main ပေါ်မှာ ပြင်မိတယ် (commit မလုပ်ရသေး) | `git switch -c feature/နာမည်` — ပြင်ထားတာတွေ branch အသစ်ထဲ ပါသွားတယ် |
| main ပေါ်မှာ commit လုပ်မိပြီ (push မလုပ်ရသေး) | **Push မလုပ်ပါနဲ့** — team ထဲက ကျွမ်းတဲ့သူကို ကူခိုင်းပါ |
| Commit message မှားရေးမိ (push မလုပ်ရသေး) | `git commit --amend -m "message အမှန်"` |
| `fatal: not a git repository` | Project folder ထဲ မရောက်သေးလို့ — `cd project` |
| `a branch named '...' already exists` | Branch ရှိပြီးသား — `-c` မပါဘဲ `git switch branch-name` |
| `git push` လုပ်တော့ `rejected` | GitHub ပေါ်မှာ ကိုယ့်ဆီ မရှိသေးတဲ့ commit ရှိလို့ — `git pull` အရင်လုပ်ပြီး push ပြန်လုပ် |
| `Need to specify how to reconcile divergent branches` | `git config --global pull.rebase false` ကို တစ်ခါ run ပြီး pull ပြန်လုပ် |
| `git switch` ရိုက်တော့ error | Git version အဟောင်း — `git checkout -b` / `git checkout` ကို သုံး |
| `.env` ကို push မိသွားပြီ | Password နဲ့ key ကို **ချက်ချင်း ပြောင်း** → `git rm --cached .env` → `.gitignore` ထဲ ထည့် → commit |

---

## ✅ Team Checklist (slide 24)

**Code မရေးခင်**

- [ ] README ကို ဖတ်ပြီး project ကို run ကြည့်ပြီးပြီ
- [ ] .gitignore ထဲမှာ .env ပါတာ စစ်ပြီးပြီ
- [ ] main ကနေ `git pull` လုပ်ပြီးပြီ
- [ ] ကိုယ့်အလုပ်အတွက် branch အသစ် ခွဲပြီးပြီ
- [ ] ဘယ်ဖိုင် ပြင်မလဲ team ကို ပြောပြီးပြီ

**Push မလုပ်ခင်**

- [ ] ဖိုင်ကို မှန်တဲ့ folder ထဲ ထည့်ထားတယ်
- [ ] ဖိုင်နဲ့ branch နာမည် စည်းမျဉ်းအတိုင်း ပေးထားတယ်
- [ ] Commit message က `feat:` / `fix:` နဲ့ ရှင်းတယ်
- [ ] .env၊ node_modules မပါဘူး
- [ ] main ကို ပြန် pull ပြီး conflict မရှိတော့ဘူး

**Push ပြီးရင်**

- [ ] Pull Request မှာ ဘာလုပ်ထားလဲ ရေးပြီး reviewer ရွေးတယ်
- [ ] Review ရမှ merge လုပ်တယ်၊ main ကို rebase မလုပ်ဘူး

---

[← README ကို ပြန်သွား](../README.md) · [လေ့ကျင့်ခန်း →](practice-guide.md)
