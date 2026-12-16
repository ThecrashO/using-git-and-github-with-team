# အပိုင်း ၁ — Git နဲ့ GitHub အခြေခံ

[📖 Slide စာရင်း](README.md) · [အပိုင်း ၂ →](part-2-merge-conflict.md)

Team နဲ့ အလုပ်မလုပ်ခင် Git နဲ့ GitHub က ဘာလဲ၊ ဖိုင်တစ်ခု ကိုယ့်စက်ကနေ GitHub ပေါ် ဘယ်လို ရောက်သွားလဲ၊ ပထမဆုံးအကြိမ် ဘာ setup လုပ်ရမလဲ ဆိုတာကို ဒီအပိုင်းမှာ ကြည့်ပါမယ်။

| Slide | ခေါင်းစဉ် |
|---|---|
| [1](#slide-01) | Team နဲ့ Project အတူတူ ရေးမယ် |
| [2](#slide-02) | Git နဲ့ GitHub ဘာကွာလဲ |
| [3](#slide-03) | သိထားရမယ့် စကားလုံး ၈ လုံး |
| [4](#slide-04) | ဖိုင်တစ်ခု GitHub ပေါ် ရောက်သွားပုံ |
| [5](#slide-05) | ပထမဆုံးအကြိမ် Setup လုပ်နည်း |

---

<a id="slide-01"></a>

## Slide 1 — Team နဲ့ Project အတူတူ ရေးမယ်

![Slide 1 — Team နဲ့ Project အတူတူ ရေးမယ်](images/slide-01.png)

### ရှင်းပြချက်

ဒီသင်ခန်းစာက team လိုက် project တစ်ခုကို အတူတူ ရေးတဲ့အခါ ပြဿနာ မတက်အောင် သိထားရမယ့် အခြေခံ စည်းမျဉ်းတွေကို အပိုင်း ၅ ပိုင်း ခွဲပြီး ပြောထားတာပါ။

1. **Git နဲ့ GitHub အခြေခံ** — Git ဆိုတာ ဘာလဲ၊ command တွေ ဘယ်လို အလုပ်လုပ်လဲ
2. **Merge conflict** — conflict ဆိုတာ ဘာလဲ၊ ဘာကြောင့် တက်တာလဲ
3. **Branch နဲ့ Pull Request** — conflict မတက်အောင် ဘယ်လို အလုပ်လုပ်မလဲ၊ merge နဲ့ rebase ဘာကွာလဲ
4. **Folder၊ README၊ .gitignore** — project ကို ဘယ်လို စီမလဲ၊ ဘာတွေ GitHub ပေါ် မတင်ရလဲ
5. **နာမည်ပေးနည်း** — ဖိုင်၊ branch၊ commit message တွေကို ဘယ်လို နာမည်ပေးမလဲ

ညာဘက်က ပုံလေးကို သေချာကြည့်ပါ။ **အပြာရောင် မျဉ်း** က project ရဲ့ အဓိက code ရှိတဲ့ `main` branch ပါ။ **လိမ္မော်ရောင် မျဉ်း** က `main` ကနေ ခွဲထွက်သွားပြီး အလုပ်ပြီးတော့ ပြန်ပေါင်း (merge) တဲ့ branch ပါ။ စက်ဝိုင်းလေး တစ်ခုစီက commit (save point) တစ်ခုစီပါ။

ဒီပုံက သင်ခန်းစာ တစ်ခုလုံးရဲ့ အနှစ်ချုပ်ပါပဲ — **`main` ကို တိုက်ရိုက် မပြင်ဘဲ branch ခွဲပြီး ရေး၊ ပြီးမှ ပြန်ပေါင်း**။ ဒီပုံကို နောက် slide တွေမှာ ခဏခဏ ပြန်တွေ့ရပါမယ်။

### မှတ်ထားရန်

- Team နဲ့ ရေးရင် code ရေးတတ်ရုံနဲ့ မလုံလောက်ဘူး — **အတူတူ အလုပ်လုပ်တဲ့ စည်းမျဉ်း** လိုတယ်
- `main` + branch + merge ဆိုတဲ့ ပုံကို မှတ်ထားပါ

---

<a id="slide-02"></a>

## Slide 2 — Git နဲ့ GitHub ဘာကွာလဲ

![Slide 2 — Git နဲ့ GitHub ဘာကွာလဲ](images/slide-02.png)

### ရှင်းပြချက်

လူအများစုက Git နဲ့ GitHub ကို တစ်ခုတည်းလို့ ထင်ကြပါတယ်။ တကယ်တော့ **နှစ်ခု ကွဲပါတယ်**။

| | Git | GitHub |
|---|---|---|
| ဘာလဲ | ကိုယ့်ကွန်ပျူတာထဲမှာ install လုပ်ပြီး သုံးတဲ့ **program** | Git repo တွေကို online မှာ သိမ်းထားတဲ့ **website** |
| ဘာလုပ်ပေးလဲ | Code ကို ပြင်တိုင်း save point (commit) မှတ်ထားပေးတယ်၊ မှားရင် အရင် version ကို ပြန်သွားလို့ရတယ် | Team နဲ့ code share လုပ်တယ်၊ Pull Request နဲ့ code review လုပ်တယ် |
| Internet | **မလိုဘူး** — commit လုပ်တာ၊ history ကြည့်တာကို offline လုပ်လို့ရတယ် | **လိုတယ်** — push၊ pull လုပ်မှ internet သုံးတယ် |

**ဥပမာ —** Git က ဓာတ်ပုံရိုက်တဲ့ **ကင်မရာ**၊ GitHub က ဓာတ်ပုံတွေ တင်ပြီး မိတ်ဆွေတွေနဲ့ share တဲ့ **online album** လိုပါပဲ။ ကင်မရာနဲ့ ရိုက်ထားရုံနဲ့ တခြားသူ မမြင်ရသေးဘူး — album ပေါ် တင်မှ မြင်ရတယ်။ Git နဲ့ commit လုပ်ထားရုံနဲ့ team က မမြင်ရသေးဘူး — GitHub ပေါ် push လုပ်မှ မြင်ရတယ်။

GitLab၊ Bitbucket ဆိုတာတွေကလည်း GitHub လို Git repo သိမ်းတဲ့ website တွေပါပဲ။ Git ကို သုံးတတ်ရင် ဘယ် website မှာမဆို အတူတူပါပဲ။

### မှတ်ထားရန်

- **Git = program (ကိုယ့်စက်)**၊ **GitHub = website (online)**
- Commit က ကိုယ့်စက်ထဲမှာပဲ ရှိသေးတယ် — push လုပ်မှ team ဆီ ရောက်တယ်

---

<a id="slide-03"></a>

## Slide 3 — သိထားရမယ့် စကားလုံး ၈ လုံး

![Slide 3 — သိထားရမယ့် စကားလုံး ၈ လုံး](images/slide-03.png)

### ရှင်းပြချက်

ဒီ စကားလုံး ၈ လုံးကို သိရင် Git အကြောင်း ပြောတဲ့အခါ အကုန် နားလည်ပါပြီ။

| စကားလုံး | အဓိပ္ပာယ် | နှိုင်းယှဉ်ချက် |
|---|---|---|
| **Repository** (repo) | Project ဖိုင်တွေနဲ့ history အားလုံး သိမ်းထားတဲ့ folder | Project folder |
| **Commit** | ပြင်ဆင်ချက်တွေကို save point တစ်ခုအဖြစ် မှတ်ထားတာ | Game မှာ save လုပ်သလို |
| **Branch** | `main` ကို မထိဘဲ သီးသန့် ရေးလို့ရတဲ့ လမ်းခွဲ | လမ်းခွဲ |
| **Merge** | Branch နှစ်ခုကို တစ်ခုတည်း ဖြစ်အောင် ပြန်ပေါင်းတာ | လမ်းခွဲကို ပြန်ဆုံ |
| **Clone** | GitHub ပေါ်က repo ကို ကိုယ့်စက်ထဲ **ပထမဆုံးအကြိမ်** ကူးယူတာ | Download |
| **Push** | ကိုယ့် commit တွေကို GitHub ပေါ် တင်တာ | အပေါ်ကို ပို့ ⬆ |
| **Pull** | GitHub ပေါ်က နောက်ဆုံး code ကို ကိုယ့်စက်ထဲ ဆွဲယူတာ | အောက်ကို ဆွဲ ⬇ |
| **Pull Request** (PR) | "ကျွန်တော့် branch ကို ကြည့်ပြီး `main` ထဲ ပေါင်းပေးပါ" လို့ GitHub ပေါ်မှာ တောင်းဆိုတာ | ခွင့်တောင်းစာ |

> ⚠️ **Pull နဲ့ Pull Request က နာမည် ဆင်ပေမဲ့ လုံးဝ မတူပါဘူး။**
> - `git pull` — GitHub က code ကို **ကိုယ့်စက်ထဲ ဆွဲယူတဲ့ command**
> - Pull Request — GitHub **website ပေါ်မှာ** `main` ထဲ ပေါင်းခွင့် တောင်းတာ

### မှတ်ထားရန်

- **Push ⬆ = ကိုယ့်စက် → GitHub**၊ **Pull ⬇ = GitHub → ကိုယ့်စက်**
- Clone က တစ်ခါပဲ လုပ်တယ်၊ နောက်ပိုင်း pull နဲ့ update လုပ်တယ်

---

<a id="slide-04"></a>

## Slide 4 — ဖိုင်တစ်ခု GitHub ပေါ် ရောက်သွားပုံ

![Slide 4 — ဖိုင်တစ်ခု GitHub ပေါ် ရောက်သွားပုံ](images/slide-04.png)

### ရှင်းပြချက်

ဖိုင်တစ်ခု ကိုယ့်စက်ကနေ GitHub ပေါ် ရောက်ဖို့ **command ၃ ခု** သုံးရပါတယ်။

```
ကိုယ့် Folder ──git add──▶ Staging ──git commit──▶ Local repo ──git push──▶ GitHub

ကိုယ့် Folder ◀──────────────────── git pull ──────────────────────────── GitHub
```

| နေရာ | ဘာလဲ |
|---|---|
| **ကိုယ့် Folder** | ဖိုင်တွေကို ပြင်နေတဲ့ နေရာ |
| **Staging** | `git add` နဲ့ commit ထဲ ထည့်မယ့် ဖိုင်တွေကို ရွေးထားတဲ့ နေရာ |
| **Local repo** | `git commit` နဲ့ ကိုယ့်စက်ထဲမှာ save point အဖြစ် မှတ်ပြီးသား |
| **GitHub** | `git push` လုပ်ပြီးမှ team အားလုံး မြင်ရတဲ့ online repo |

**ပါဆယ်ပို့တာနဲ့ နှိုင်းယှဉ်ရင် —**

- `git add` — ပို့မယ့် ပစ္စည်းတွေကို ရွေးပြီး **box ထဲ ထည့်** တာ
- `git commit` — box ကို ပိတ်ပြီး "ဘာပါလဲ" **label ကပ်** တာ
- `git push` — **စာတိုက်ကို ပို့** လိုက်တာ

```bash
git add src/pages/home.js
git commit -m "feat: add home page title"
git push
```

**ဘာလို့ `git add` ကို သီးသန့် လုပ်ရလဲ?** — ဖိုင် ၅ ဖိုင် ပြင်ထားပေမဲ့ ၂ ဖိုင်ကပဲ ဒီအလုပ်နဲ့ ဆိုင်ရင် အဲဒီ ၂ ဖိုင်ကိုပဲ ရွေးပြီး commit လုပ်လို့ ရအောင်ပါ။

ပြောင်းပြန်အနေနဲ့ `git pull` က တခြားသူတွေ GitHub ပေါ် တင်ထားတဲ့ နောက်ဆုံး code ကို ကိုယ့် folder ထဲ ဆွဲယူတာပါ။

### မှတ်ထားရန်

- **Commit လုပ်ရုံနဲ့ team က မမြင်ရသေးဘူး** — push လုပ်မှ GitHub ပေါ် ရောက်တယ် (beginner တွေ အမေ့ဆုံး အချက်)
- `add` → `commit` → `push` အစဉ်လိုက်

---

<a id="slide-05"></a>

## Slide 5 — ပထမဆုံးအကြိမ် Setup လုပ်နည်း

![Slide 5 — ပထမဆုံးအကြိမ် Setup လုပ်နည်း](images/slide-05.png)

### ရှင်းပြချက်

**အဆင့် ၀ — Git ကို install လုပ်ပါ**

[git-scm.com](https://git-scm.com/downloads) ကနေ download လုပ်ပြီး install လုပ်ပါ။ Install ဖြစ်မဖြစ် terminal မှာ စစ်ပါ:

```bash
git --version
```

GitHub account ကို [github.com](https://github.com) မှာ အခမဲ့ ဖွင့်လို့ ရပါတယ်။

**အဆင့် ၁ — ကိုယ့်နာမည်နဲ့ email သတ်မှတ် (တစ်ခါပဲ)**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Commit တိုင်းမှာ **ဘယ်သူ ရေးလဲ** ဆိုတာ ဒီနာမည်နဲ့ ပေါ်ပါတယ်။ Email ကို **GitHub account ဖွင့်ထားတဲ့ email နဲ့ တူအောင်** ထားပါ — ဒါမှ GitHub ပေါ်မှာ ကိုယ့် commit တွေက ကိုယ့် profile နဲ့ ချိတ်ပြီး ပေါ်ပါမယ်။ `--global` က ဒီကွန်ပျူတာမှာ project အားလုံးအတွက် တစ်ခါတည်း သတ်မှတ်တာပါ။

**အဆင့် ၂ — Team repo ကို ကိုယ့်စက်ထဲ ကူးယူ**

```bash
git clone https://github.com/team/project.git
cd project
```

Repo link ကို GitHub page ရဲ့ **အစိမ်းရောင် Code ခလုတ်** ကို နှိပ်ရင် ရပါတယ်။ `cd project` က ကူးယူလိုက်တဲ့ folder ထဲ ဝင်တာပါ။

**အဆင့် ၃ — အခြေအနေ စစ်ချင်ရင်**

```bash
git status            # ဘာဖိုင်တွေ ပြင်ထားလဲ၊ ဘယ် branch ပေါ်မှာ ရှိလဲ
git log --oneline     # commit history ကို တိုတိုလေး ပြ
```

`git status` က အသုံးအဝင်ဆုံး command ပါ — **ဘာလုပ်ရမလဲ မသေချာရင် `git status` ကို အရင် run ပါ**။

**Command line မကျွမ်းသေးရင် —** [VS Code](https://code.visualstudio.com) ဒါမှမဟုတ် [GitHub Desktop](https://desktop.github.com) မှာ ခလုတ်နှိပ်ပြီး သုံးလို့ရပါတယ်။ နောက်ကွယ်မှာ ဒီ command တွေပဲ run တာပါ။

### မှတ်ထားရန်

- `git config` က **တစ်ခါပဲ** လုပ်ရတယ်၊ email ကို GitHub email နဲ့ တူအောင်ထား
- `git clone` က **repo တစ်ခုကို တစ်ခါပဲ** လုပ်ရတယ်
- မသေချာရင် **`git status`**

---

[📖 Slide စာရင်း](README.md) · [အပိုင်း ၂ — Merge conflict →](part-2-merge-conflict.md)
