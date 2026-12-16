# အနှစ်ချုပ် — Team Checklist နဲ့ လေ့ကျင့်ခန်း

[← အပိုင်း ၅](part-5-naming.md) · [📖 Slide စာရင်း](README.md)

သင်ခဲ့တာ အားလုံးကို checklist တစ်ခုနဲ့ ပြန်ချုပ်ပြီး ကိုယ်တိုင် လုပ်ကြည့်ရမယ့် လေ့ကျင့်ခန်းနဲ့ အဆုံးသတ်ပါမယ်။

| Slide | ခေါင်းစဉ် |
|---|---|
| [24](#slide-24) | Team Checklist |
| [25](#slide-25) | လေ့ကျင့်ခန်း — အခု စမ်းကြည့်ရအောင် |

---

<a id="slide-24"></a>

## Slide 24 — Team Checklist

![Slide 24 — Team Checklist](images/slide-24.png)

### ရှင်းပြချက်

သင်ခဲ့တာ အားလုံးကို **အချိန် ၃ ခု** ခွဲပြီး ၁၂ ချက်နဲ့ ချုပ်ထားပါတယ်။ တစ်ခါတည်း ၁၂ ချက် စစ်စရာ မလိုပါဘူး — **အဲဒီအချိန် ရောက်မှ** အဲဒီ အပိုင်းကို စစ်ရုံပါပဲ။

```
Code မရေးခင် (၅)  →  [ code ရေး ]  →  Push မလုပ်ခင် (၅)  →  [ push ]  →  Push ပြီးရင် (၂)
```

**🟢 Code မရေးခင်**

- [ ] README ကို ဖတ်ပြီး project ကို run ကြည့်ပြီးပြီ — [Slide 18](part-4-folders-readme-gitignore.md#slide-18)
- [ ] `.gitignore` ထဲမှာ `.env` ပါတာ စစ်ပြီးပြီ — [Slide 19](part-4-folders-readme-gitignore.md#slide-19)
- [ ] `main` ကနေ `git pull` လုပ်ပြီးပြီ — [Slide 12](part-3-branch-and-pull-request.md#slide-12)
- [ ] ကိုယ့်အလုပ်အတွက် branch အသစ် ခွဲပြီးပြီ — [Slide 9](part-3-branch-and-pull-request.md#slide-09)၊ [22](part-5-naming.md#slide-22)
- [ ] ဘယ်ဖိုင် ပြင်မလဲ team ကို ပြောပြီးပြီ — [Slide 10](part-3-branch-and-pull-request.md#slide-10)

**🟢 Push မလုပ်ခင်**

- [ ] ဖိုင်ကို မှန်တဲ့ folder ထဲ ထည့်ထားတယ် — [Slide 16–17](part-4-folders-readme-gitignore.md#slide-16)
- [ ] ဖိုင်နဲ့ branch နာမည် စည်းမျဉ်းအတိုင်း ပေးထားတယ် — [Slide 20–22](part-5-naming.md#slide-20)
- [ ] Commit message က `feat:` / `fix:` နဲ့ ရှင်းတယ် — [Slide 23](part-5-naming.md#slide-23)
- [ ] `.env`၊ `node_modules` မပါဘူး — [Slide 19](part-4-folders-readme-gitignore.md#slide-19)
- [ ] `main` ကို ပြန် pull ပြီး conflict မရှိတော့ဘူး — [Slide 12](part-3-branch-and-pull-request.md#slide-12)၊ [14](part-3-branch-and-pull-request.md#slide-14)

**🟢 Push ပြီးရင်**

- [ ] Pull Request မှာ ဘာလုပ်ထားလဲ ရေးပြီး reviewer ရွေးတယ် — [Slide 13](part-3-branch-and-pull-request.md#slide-13)
- [ ] Review ရမှ merge လုပ်တယ်၊ `main` ကို rebase မလုပ်ဘူး — [Slide 13](part-3-branch-and-pull-request.md#slide-13)၊ [15](part-3-branch-and-pull-request.md#slide-15)

သတိထားမိလား — ၁၂ ချက်ထဲက **အများစုက conflict ကို ကာကွယ်တာ** ပါ။ ဒီ checklist က "conflict မတက်အောင် ဘယ်လို လုပ်မလဲ" ဆိုတဲ့ မေးခွန်းရဲ့ အဖြေပါပဲ။

**Command တစ်ခုတည်းနဲ့ အများကြီး စစ်လို့ ရတယ် —**

```bash
git status
```

`git add .` မလုပ်ခင် `git status` ကို အမြဲ run ရင် ဖိုင် နေရာ မှန်လား၊ နာမည် မှန်လား၊ `.env` ဒါမှမဟုတ် `node_modules` ပါနေလား ဆိုတာ တစ်ခါတည်း မြင်ရပါတယ်။

**ဒီ checklist ကို ဘယ်မှာ ထားမလဲ —**

- Team ရဲ့ **group chat** မှာ pin ထားပါ
- Project ရဲ့ **README** ထဲမှာ ထည့်ထားပါ
- ဒီ repo ရဲ့ [cheat sheet](../cheat-sheet.md) ထဲမှာလည်း ပါပါတယ်

**၂ ပတ်လောက်** ဒီ checklist ကို ကြည့်ပြီး လုပ်ရင် အကျင့် ဖြစ်သွားပြီး နောက်ပိုင်း ကြည့်စရာတောင် မလိုတော့ပါဘူး။

### မှတ်ထားရန်

- **အချိန် ၃ ခု** — code မရေးခင် (pull + branch)၊ push မလုပ်ခင် (status + pull)၊ push ပြီးရင် (PR + review)
- **`git add .` မလုပ်ခင် `git status`**
- မှတ်စရာ မလို — **ဘေးမှာ ထားပြီး ကြည့်**၊ ၂ ပတ်ဆို အကျင့် ဖြစ်မယ်

---

<a id="slide-25"></a>

## Slide 25 — လေ့ကျင့်ခန်း — အခု စမ်းကြည့်ရအောင်

![Slide 25 — လေ့ကျင့်ခန်း — အခု စမ်းကြည့်ရအောင်](images/slide-25.png)

### ရှင်းပြချက်

**ပြောရုံနဲ့ မမှတ်မိဘူး — ကိုယ်တိုင် လုပ်ကြည့်မှ မှတ်မိမယ်။** သင်ခဲ့တာ အားလုံးကို တကယ့် GitHub repo ပေါ်မှာ clone ကနေ Pull Request merge ဖြစ်တဲ့အထိ လုပ်ကြည့်ပါမယ်။

**အဆင့် ၄ ဆင့် —**

```bash
# ၁ · Team repo ကို clone လုပ်
git clone <repo-url>
cd <repo-folder>

# ၂ · ကိုယ့်နာမည်နဲ့ branch ခွဲ
git switch -c docs/add-your-name

# ၃ · members/your-name.md ဖိုင် ထည့်ပြီး commit လုပ်
git add members/your-name.md
git commit -m "docs: add your-name"

# ၄ · Push လုပ်ပြီး Pull Request ဖွင့်
git push -u origin docs/add-your-name
```

`your-name` နေရာမှာ ကိုယ့်နာမည်ကို kebab-case နဲ့ ထည့်ပါ — ဥပမာ `docs/add-aung-aung`၊ `members/aung-aung.md`။

ပြီးရင် GitHub ပေါ်မှာ Pull Request ဖွင့်ပြီး ဘာလုပ်ထားလဲ ရေးပါ၊ team ထဲက တစ်ယောက်ကို review ခိုင်းပါ။

**ဘာလို့ conflict မတက်တာလဲ?** — လူတိုင်း `members/` folder ထဲမှာ **ဖိုင် မတူ** တာကို ထည့်တာမို့ အယောက် ၂၀ တစ်ပြိုင်နက် လုပ်လည်း conflict မတက်ပါဘူး။ ဒါက [Slide 16](part-4-folders-readme-gitignore.md#slide-16) ရဲ့ "folder သေချာဖွဲ့ရင် conflict နည်းတယ်" ဆိုတာကို ကိုယ်တိုင် တွေ့ရတာပါ။

**Bonus —** README ရဲ့ စာကြောင်း တစ်ကြောင်းတည်းကို နှစ်ယောက် ပြင်ကြည့်ပါ။ Conflict တကယ် တက်လာမှာမို့ [Slide 14](part-3-branch-and-pull-request.md#slide-14) အတိုင်း အတူတူ ဖြေရှင်းကြည့်ပါ။

**လေ့ကျင့်ဖို့ repo နဲ့ guide —**

| | Link |
|---|---|
| လေ့ကျင့်ခန်း repo (Team Shop project) | [github.com/ThecrashO/git-team-practice](https://github.com/ThecrashO/git-team-practice) |
| Task ၅ ခု အသေးစိတ် (bug ပြင်၊ dark mode၊ refactor၊ conflict) | [git-team-practice — docs/practice-tasks.md](https://github.com/ThecrashO/git-team-practice/blob/main/docs/practice-tasks.md) |
| တစ်ဆင့်ချင်း လုပ်နည်း | [practice-guide.md](../practice-guide.md) |

### မှတ်ထားရန်

- **Clone → branch → commit → push → Pull Request → review → merge** ကို တစ်ခါ ကိုယ်တိုင် လုပ်ကြည့်ပါ
- ဖိုင်ကွဲရင် conflict မတက်ဘူး၊ နေရာတူ ပြင်ရင် တက်တယ် — **Bonus နဲ့ ကိုယ်တိုင် စမ်းကြည့်**

---

[← အပိုင်း ၅](part-5-naming.md) · [📖 Slide စာရင်း](README.md) · [🏠 Repo ပင်မ စာမျက်နှာ](../../README.md)
