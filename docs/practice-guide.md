# လေ့ကျင့်ခန်း — Practice Guide

Slide 25 ရဲ့ လေ့ကျင့်ခန်းကို တစ်ဆင့်ချင်း လုပ်နည်းပါ။ **ပြောရုံနဲ့ မမှတ်မိဘူး၊ ကိုယ်တိုင် လုပ်ကြည့်မှ မှတ်မိမယ်။**

ဒီလေ့ကျင့်ခန်းမှာ team တစ်ခုလို အလုပ်လုပ်ပုံ အပြည့်အစုံကို စမ်းရပါမယ်:

```
Clone  →  Branch ခွဲ  →  ဖိုင်ထည့်ပြီး Commit  →  Push  →  Pull Request  →  Review  →  Merge
```

[← README ကို ပြန်သွား](../README.md) · [Cheat sheet](cheat-sheet.md)

---

## ✅ မစခင် စစ်ပါ

- [ ] Git install ပြီးပြီ — terminal မှာ `git --version` ရိုက်ရင် version ပေါ်တယ်
- [ ] GitHub account ရှိပြီ
- [ ] ကိုယ့်နာမည်နဲ့ email သတ်မှတ်ပြီးပြီ:
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  git config --global pull.rebase false
  ```
- [ ] Practice repo မှာ ကိုယ့်ကို **collaborator** အဖြစ် ထည့်ထားပြီး invitation ကို **Accept** လုပ်ပြီးပြီ (GitHub က email နဲ့ ပို့ပါတယ်)
- [ ] (Optional) VS Code install ပြီးပြီ

> 📌 **Practice repo link ကို class မှာ ဆရာ ပေးပါမယ်။** အောက်က `<repo-url>` နေရာမှာ အဲဒီ link ကို၊ `<repo-name>` နေရာမှာ repo နာမည်ကို ထည့်ပါ။

> 📌 **`your-name` နေရာမှာ ကိုယ့်နာမည်ကို ထည့်ပါ** — English စာလုံးအသေး၊ စကားလုံးကြား `-` ခံပြီး ရေးပါ။ ဥပမာ `aung-aung`၊ `su-su-hlaing`

---

## အဆင့် ၁ — Repo ကို clone လုပ်ပါ

```bash
git clone <repo-url>
cd <repo-name>
git status
```

✅ **ဒီလို ပေါ်ရင် မှန်ပါတယ်:**

```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

---

## အဆင့် ၂ — ကိုယ့်နာမည်နဲ့ branch ခွဲပါ

```bash
git switch -c docs/add-your-name
```

ဥပမာ — `git switch -c docs/add-aung-aung`

✅ **ဒီလို ပေါ်ရင် မှန်ပါတယ်:**

```
Switched to a new branch 'docs/add-aung-aung'
```

> 💡 ဘာလို့ `docs/` နဲ့ စလဲ — ဒီအလုပ်က code မဟုတ်ဘဲ စာရွက်စာတမ်း ထည့်တာမို့ပါ (slide 22)။

---

## အဆင့် ၃ — ဖိုင်တစ်ခု ထည့်ပြီး commit လုပ်ပါ

**1.** VS Code မှာ project folder ကို ဖွင့်ပါ:

```bash
code .
```

**2.** `members` folder ထဲမှာ ကိုယ့်နာမည်နဲ့ ဖိုင်အသစ် ဆောက်ပါ — ဥပမာ `members/aung-aung.md`
(`members` folder မရှိသေးရင် အရင် ဆောက်ပါ)

**3.** ဖိုင်ထဲမှာ ဒီလို ရေးပြီး save ပါ:

```markdown
# Aung Aung

- GitHub: your-github-username
- ဒီနေ့ သင်ခဲ့တာထဲက အကြိုက်ဆုံး: ...
```

**4.** Terminal ကို ပြန်သွားပြီး:

```bash
git status
```

🔴 အနီရောင်နဲ့ `members/` ပဲ ပေါ်ရမယ်။ **တခြားဖိုင် ပါနေရင် မ add ပါနဲ့** — ဆရာကို မေးပါ။

```bash
git add .
git status
```

🟢 အစိမ်းရောင် ဖြစ်သွားရင် commit လုပ်ပါ:

```bash
git commit -m "docs: add aung-aung"
```

✅ **ဒီလို ပေါ်ရင် မှန်ပါတယ်:**

```
[docs/add-aung-aung a1b2c3d] docs: add aung-aung
 1 file changed, 4 insertions(+)
 create mode 100644 members/aung-aung.md
```

> 💡 Windows မှာ `LF will be replaced by CRLF` ဆိုတဲ့ warning ပေါ်လာနိုင်ပါတယ်။ **Error မဟုတ်ပါဘူး**၊ ဆက်လုပ်ပါ။

---

## အဆင့် ၄ — Push လုပ်ပြီး Pull Request ဖွင့်ပါ

**1.** Push မလုပ်ခင် တခြားသူတွေ ပေါင်းထားတဲ့ code ကို အရင် ယူပါ:

```bash
git pull origin main
```

**2.** ကိုယ့် branch ကို GitHub ပေါ် တင်ပါ:

```bash
git push -u origin docs/add-aung-aung
```

ပထမဆုံးအကြိမ် push လုပ်ရင် GitHub login window ပေါ်လာနိုင်ပါတယ် — **browser နဲ့ sign in** လုပ်ပါ။

Output ရဲ့ အဆုံးမှာ PR ဖွင့်ဖို့ link ပါလာပါမယ်:

```
remote: Create a pull request for 'docs/add-aung-aung' on GitHub by visiting:
remote:      https://github.com/.../pull/new/docs/add-aung-aung
```

**3.** GitHub မှာ Pull Request ဖွင့်ပါ:

1. အပေါ်က link ကို နှိပ်ပါ (ဒါမှမဟုတ် repo စာမျက်နှာက **Compare & pull request** ကို နှိပ်ပါ)
2. **base: main ← compare: docs/add-aung-aung** ဖြစ်လား စစ်ပါ
3. Title — `docs: add aung-aung`
4. Description မှာ ဘာလုပ်ထားလဲ ရေးပါ:
   ```markdown
   ## ဘာလုပ်ထားလဲ
   - members/ folder ထဲမှာ ကိုယ့်နာမည်နဲ့ ဖိုင် ထည့်ထားတယ်

   ## စစ်နည်း
   - Files changed မှာ members/aung-aung.md ကို ကြည့်ပါ
   ```
5. ညာဘက်က **Reviewers** မှာ ဘေးက သူငယ်ချင်း တစ်ယောက်ကို ရွေးပါ
6. **Create pull request** ကို နှိပ်ပါ

---

## အဆင့် ၅ — Review လုပ်ပြီး merge လုပ်ပါ

**Reviewer လုပ်ရမှာ:**

1. PR ကို ဖွင့်ပြီး **Files changed** tab ကို နှိပ်ပါ
2. ပြောင်းထားတာကို ဖတ်ပါ — 🟢 အစိမ်း = ထည့်တာ၊ 🔴 အနီ = ဖျက်တာ
3. ပြင်စေချင်တာ ရှိရင် စာကြောင်းဘေးက **+** ကို နှိပ်ပြီး comment ရေးပါ
4. OK ဆိုရင် **Review changes → Approve → Submit review**

**PR ဖွင့်တဲ့သူ လုပ်ရမှာ:**

- ပြင်ခိုင်းရင် — ကိုယ့် branch မှာ ပြင်ပြီး `git add` → `git commit` → `git push`။ **PR အသစ် ဖွင့်စရာ မလိုပါဘူး**၊ ရှိပြီးသား PR ထဲ အလိုလို ဝင်သွားပါတယ်။
- Approve ရပြီးရင် ဆရာ ပြောတဲ့အတိုင်း **Merge pull request** ကို နှိပ်ပြီး **Delete branch** ကို နှိပ်ပါ။

**Merge ပြီးရင် ကိုယ့်စက်မှာ:**

```bash
git switch main
git pull origin main
git branch -d docs/add-aung-aung
```

`members/` folder ထဲမှာ ကိုယ့်ဖိုင်ရော တခြားသူတွေရဲ့ ဖိုင်တွေပါ ရောက်လာပါလိမ့်မယ်။ 🎉

> 💡 **ဘာလို့ conflict မတက်တာလဲ?** လူတိုင်း `members/` folder ထဲမှာ **ကိုယ့်ဖိုင် သီးသန့်** ထည့်တာမို့ ဖိုင်တူကို ဘယ်သူမှ မထိလို့ပါ။ Folder သေချာ ဖွဲ့ရင် conflict နည်းတယ် ဆိုတာ ဒါပါပဲ (slide 16)။

---

## ⭐ Bonus — Conflict ကို ကိုယ်တိုင် ဖြေရှင်းကြည့်ပါ

**၂ ယောက် တွဲလုပ်ပါ** — A နဲ့ B လို့ ခေါ်ပါမယ်။ ဒီတစ်ခါ **ဖိုင်တူ၊ စာကြောင်းတူ** ကို ရည်ရွယ်ပြီး ပြင်မှာပါ။

**1. နှစ်ယောက်လုံး** main ကို update လုပ်ပြီး branch ခွဲပါ:

```bash
git switch main
git pull origin main
git switch -c docs/readme-title-your-name
```

**2. နှစ်ယောက်လုံး** `README.md` ရဲ့ **ပထမဆုံး စာကြောင်း** ကို ပြင်ပါ — **မတူအောင်** ပြင်ပါ:

- A: `# Team Practice — A ပြင်တာ`
- B: `# Team Practice — B ပြင်တာ`

**3. နှစ်ယောက်လုံး** commit၊ push လုပ်ပြီး PR ဖွင့်ပါ:

```bash
git add README.md
git commit -m "docs: update readme title"
git push -u origin docs/readme-title-your-name
```

**4.** **A ရဲ့ PR ကို အရင် merge** လုပ်ပါ။

**5.** အခု **B** ရဲ့ PR မှာ **"This branch has conflicts that must be resolved"** လို့ ပေါ်လာပါပြီ။ B က ကိုယ့်စက်မှာ ဖြေရှင်းပါ:

```bash
git pull origin main
# CONFLICT (content): Merge conflict in README.md
```

**6.** B က `README.md` ကို ဖွင့်ပါ — ဒီလို မြင်ရပါမယ်:

```
<<<<<<< HEAD
# Team Practice — B ပြင်တာ
=======
# Team Practice — A ပြင်တာ
>>>>>>> ...
```

**7.** A နဲ့ **တိုင်ပင်ပြီး** ဘယ်ဟာ ထားမလဲ ဆုံးဖြတ်ပါ။ မှန်တဲ့ စာကြောင်းကိုပဲ ချန်ပြီး **marker ၃ ကြောင်းလုံး ဖျက်** ပါ။
(VS Code မှာ **Accept Current / Accept Incoming / Accept Both** ခလုတ်ကို နှိပ်လည်း ရပါတယ်)

**8.** ဖြေရှင်းပြီးရင်:

```bash
git add README.md
git commit -m "fix: resolve readme conflict"
git push
```

✅ GitHub မှာ B ရဲ့ PR ကို ပြန်ကြည့်ပါ — conflict ပျောက်သွားပြီး merge လုပ်လို့ ရပါပြီ။

> 💡 ရှုပ်သွားလို့ အစကနေ ပြန်စချင်ရင် commit မလုပ်ခင် `git merge --abort` ကို run ပါ။

---

## 🆘 ပြဿနာ တက်ရင်

| Error / ဖြစ်တာ | ဖြေရှင်းနည်း |
|---|---|
| `fatal: not a git repository` | Project folder ထဲ မရောက်သေးလို့ — `cd <repo-name>` |
| `You appear to have cloned an empty repository` | Repo ထဲမှာ ဘာမှ မရှိသေးလို့ — ဆရာကို ပြောပါ |
| `Permission ... denied` ဒါမှမဟုတ် `403` | Collaborator invitation ကို accept မလုပ်ရသေးလို့ — GitHub email ကို စစ်ပါ |
| Push လုပ်တော့ login window ပေါ်လာတယ် | Browser နဲ့ sign in လုပ်ပါ |
| `Need to specify how to reconcile divergent branches` | `git config --global pull.rebase false` ကို run ပြီး pull ပြန်လုပ်ပါ |
| `a branch named '...' already exists` | Branch ရှိပြီးသား — `-c` မပါဘဲ `git switch branch-name` |
| `git switch` ရိုက်တော့ error | Git version အဟောင်း — `git switch -c` အစား `git checkout -b` ကို သုံးပါ |
| GitHub မှာ **Compare & pull request** ခလုတ် မပေါ်ဘူး | **Pull requests** tab → **New pull request** → compare မှာ ကိုယ့် branch ကို ရွေးပါ |

ဒီမှာ မပါတဲ့ ပြဿနာဆိုရင် [cheat sheet](cheat-sheet.md) ရဲ့ **မှားသွားရင် ဘာလုပ်မလဲ** အပိုင်းကို ကြည့်ပါ။

---

[← README ကို ပြန်သွား](../README.md) · [Cheat sheet](cheat-sheet.md)
