# Using Git & GitHub with Team

**Team နဲ့ Git သုံးနည်း** — Team လိုက် project အတူတူ ရေးတဲ့အခါ merge conflict မတက်အောင် ဘယ်လို လုပ်မလဲ၊ folder ကို ဘယ်လို ဖွဲ့မလဲ၊ နာမည်တွေကို ဘယ်လို ပေးမလဲ ဆိုတဲ့ အခြေခံ သင်ခန်းစာ။

အတန်းပြီးသွားရင်လည်း ဒီ repo မှာ slide တွေ၊ command တွေနဲ့ လေ့ကျင့်ခန်းကို ပြန်ကြည့်လို့ ရပါတယ်။

---

## 📦 ဒီ repo ထဲမှာ ဘာတွေ ပါလဲ

| ဖိုင် | ဘာပါလဲ | ဘယ်အချိန် သုံးမလဲ |
|---|---|---|
| [slides/using-git-and-github-with-team.pptx](slides/using-git-and-github-with-team.pptx) | Slide ၂၅ ခု၊ slide တိုင်းမှာ ရှင်းလင်းချက် (speaker notes) ပါ | သင်ခန်းစာ အပြည့်အစုံ ပြန်ကြည့်ချင်ရင် |
| [docs/cheat-sheet.md](docs/cheat-sheet.md) | Command တွေ၊ စည်းမျဉ်းတွေ၊ မှားရင် ပြင်နည်း | Command တစ်ခုခု မေ့သွားရင် |
| [docs/practice-guide.md](docs/practice-guide.md) | လေ့ကျင့်ခန်းကို တစ်ဆင့်ချင်း လုပ်နည်း | Clone → branch → commit → PR ကို ကိုယ်တိုင် လုပ်ကြည့်ချင်ရင် |

### 📥 Slide ကို ဘယ်လို ဖွင့်မလဲ

GitHub က PowerPoint ဖိုင်ကို browser ထဲမှာ တိုက်ရိုက် မပြပေးပါဘူး။

1. [slides/using-git-and-github-with-team.pptx](slides/using-git-and-github-with-team.pptx) ကို နှိပ်ပါ
2. ညာဘက်အပေါ်က **Download raw file** (⬇) ခလုတ်ကို နှိပ်ပါ
3. PowerPoint၊ Keynote ဒါမှမဟုတ် Google Slides နဲ့ ဖွင့်ပါ

> 💡 Slide တစ်ခုချင်းရဲ့ အောက်က **Notes** ထဲမှာ အသေးစိတ် ရှင်းလင်းချက် ပါပါတယ်။ PowerPoint မှာ **View → Notes** နဲ့ ဖွင့်ကြည့်ပါ။

---

## 🗺️ သင်ခန်းစာ အပိုင်း ၅ ပိုင်း

### အပိုင်း ၁ — Git နဲ့ GitHub အခြေခံ

| Slide | ခေါင်းစဉ် |
|---|---|
| 1 | Team နဲ့ Project အတူတူ ရေးမယ် |
| 2 | Git နဲ့ GitHub ဘာကွာလဲ |
| 3 | သိထားရမယ့် စကားလုံး ၈ လုံး |
| 4 | ဖိုင်တစ်ခု GitHub ပေါ် ရောက်သွားပုံ |
| 5 | ပထမဆုံးအကြိမ် Setup လုပ်နည်း |

### အပိုင်း ၂ — Merge conflict ဆိုတာ ဘာလဲ၊ ဘာကြောင့် တက်တာလဲ

| Slide | ခေါင်းစဉ် |
|---|---|
| 6 | Merge conflict ဆိုတာ ဘာလဲ |
| 7 | Conflict တက်ရင် ဖိုင်ထဲမှာ ဒီလို မြင်ရမယ် |
| 8 | Conflict ဘာကြောင့် တက်တာလဲ |

### အပိုင်း ၃ — Conflict မတက်အောင် branch နဲ့ Pull Request သုံးနည်း

| Slide | ခေါင်းစဉ် |
|---|---|
| 9 | The Golden Rule — main branch ပေါ်မှာ တိုက်ရိုက် မရေးပါနဲ့ |
| 10 | Conflict မတက်အောင် စည်းမျဉ်း ၅ ချက် |
| 11 | Branch နဲ့ အလုပ်လုပ်ပုံ |
| 12 | နေ့စဉ် သုံးမယ့် command များ |
| 13 | Pull Request (PR) ဖွင့်နည်း |
| 14 | Conflict တက်ပြီ — ဘယ်လို ဖြေရှင်းမလဲ |
| 15 | git merge နဲ့ git rebase |

### အပိုင်း ၄ — Project folder ဖွဲ့စည်းပုံ၊ README နဲ့ .gitignore

| Slide | ခေါင်းစဉ် |
|---|---|
| 16 | Folder သေချာဖွဲ့ရင် ဘာကောင်းလဲ |
| 17 | Folder ဖွဲ့စည်းပုံ ဥပမာ |
| 18 | README.md — Project ရဲ့ လမ်းညွှန် |
| 19 | .gitignore နဲ့ .env |

### အပိုင်း ၅ — ဖိုင်၊ branch၊ commit နာမည်ပေးနည်း

| Slide | ခေါင်းစဉ် |
|---|---|
| 20 | ဖိုင်နဲ့ Folder နာမည်ပေးနည်း |
| 21 | နာမည် မကောင်း / ကောင်း |
| 22 | Branch နာမည်ပေးနည်း |
| 23 | Commit message ရေးနည်း |

### အနှစ်ချုပ်

| Slide | ခေါင်းစဉ် |
|---|---|
| 24 | Team Checklist |
| 25 | လေ့ကျင့်ခန်း — အခု စမ်းကြည့်ရအောင် |

---

## 🛠️ အတန်း မတက်ခင် ပြင်ဆင်ထားရမယ့် အရာ

- [ ] **Git** ကို install လုပ်ပါ — <https://git-scm.com/downloads>
- [ ] **GitHub account** ဖွင့်ပါ (အခမဲ့) — <https://github.com>
- [ ] Install ဖြစ်မဖြစ် terminal မှာ စစ်ပါ:
  ```bash
  git --version
  ```
- [ ] (Optional) **VS Code** — <https://code.visualstudio.com>
- [ ] (Optional) Command မကျွမ်းသေးရင် **GitHub Desktop** — <https://desktop.github.com>

---

## 🗂️ ဒီ repo ရဲ့ ဖွဲ့စည်းပုံ

```
using-git-and-github-with-team/
├── README.md              ← အခု ဖတ်နေတဲ့ ဖိုင်
├── .gitignore
├── slides/
│   └── using-git-and-github-with-team.pptx
└── docs/
    ├── cheat-sheet.md
    └── practice-guide.md
```

> 💡 ဒီ repo ကိုယ်တိုင်က သင်ခန်းစာထဲက စည်းမျဉ်းတွေအတိုင်း ဖွဲ့ထားပါတယ်:
> - ဖိုင်အမျိုးအစားအလိုက် folder ခွဲထားတယ် (slide 16–17)
> - README နဲ့ .gitignore ပါတယ် (slide 18–19)
> - ဖိုင်နဲ့ folder နာမည်တွေကို English၊ စာလုံးအသေး၊ kebab-case နဲ့ ပေးထားတယ် (slide 20–21)
> - Commit message တွေကို `docs: ...` ပုံစံနဲ့ ရေးထားတယ် (slide 23) — **Commits** ကို နှိပ်ပြီး ကြည့်ပါ
