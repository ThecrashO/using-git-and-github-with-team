# Using Git & GitHub with Team

**Team နဲ့ Git သုံးနည်း** — Team လိုက် project အတူတူ ရေးတဲ့အခါ merge conflict မတက်အောင် ဘယ်လို လုပ်မလဲ၊ folder ကို ဘယ်လို ဖွဲ့မလဲ၊ နာမည်တွေကို ဘယ်လို ပေးမလဲ ဆိုတဲ့ အခြေခံ သင်ခန်းစာ။

အတန်းပြီးသွားရင်လည်း ဒီ repo မှာ slide တွေ၊ command တွေနဲ့ လေ့ကျင့်ခန်းကို ပြန်ကြည့်လို့ ရပါတယ်။

> 📖 **Slide ၂၅ ခုလုံးကို ပုံနဲ့ ရှင်းပြချက် တွဲပြီး browser မှာ တိုက်ရိုက် ဖတ်ရန် → [docs/slides](docs/slides/README.md)**

---

## 📦 ဒီ repo ထဲမှာ ဘာတွေ ပါလဲ

| ဖိုင် | ဘာပါလဲ | ဘယ်အချိန် သုံးမလဲ |
|---|---|---|
| [docs/slides/](docs/slides/README.md) | Slide တစ်ခုချင်းရဲ့ ပုံ၊ ရှင်းပြချက်၊ မှတ်ထားရမယ့် အချက်များ | PowerPoint မဖွင့်ဘဲ သင်ခန်းစာကို ဖတ်ချင်ရင် |
| [slides/using-git-and-github-with-team.pptx](slides/using-git-and-github-with-team.pptx) | Slide ၂၅ ခု၊ slide တိုင်းမှာ ရှင်းလင်းချက် (speaker notes) ပါ | Slide ကို download လုပ်ပြီး ပြချင်ရင် |
| [docs/cheat-sheet.md](docs/cheat-sheet.md) | Command တွေ၊ စည်းမျဉ်းတွေ၊ မှားရင် ပြင်နည်း | Command တစ်ခုခု မေ့သွားရင် |
| [docs/practice-guide.md](docs/practice-guide.md) | လေ့ကျင့်ခန်းကို တစ်ဆင့်ချင်း လုပ်နည်း | Clone → branch → commit → PR ကို ကိုယ်တိုင် လုပ်ကြည့်ချင်ရင် |

### 📥 Slide ကို ဘယ်လို ဖွင့်မလဲ

GitHub က PowerPoint ဖိုင်ကို browser ထဲမှာ တိုက်ရိုက် မပြပေးပါဘူး။

1. [slides/using-git-and-github-with-team.pptx](slides/using-git-and-github-with-team.pptx) ကို နှိပ်ပါ
2. ညာဘက်အပေါ်က **Download raw file** (⬇) ခလုတ်ကို နှိပ်ပါ
3. PowerPoint၊ Keynote ဒါမှမဟုတ် Google Slides နဲ့ ဖွင့်ပါ

> 💡 Slide တစ်ခုချင်းရဲ့ အောက်က **Notes** ထဲမှာ အသေးစိတ် ရှင်းလင်းချက် ပါပါတယ်။ PowerPoint မှာ **View → Notes** နဲ့ ဖွင့်ကြည့်ပါ။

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
    ├── practice-guide.md
    └── slides/
        ├── README.md                           ← slide စာရင်း
        ├── part-1-git-basics.md                ← Slide 1–5
        ├── part-2-merge-conflict.md            ← Slide 6–8
        ├── part-3-branch-and-pull-request.md   ← Slide 9–15
        ├── part-4-folders-readme-gitignore.md  ← Slide 16–19
        ├── part-5-naming.md                    ← Slide 20–23
        ├── summary-and-practice.md             ← Slide 24–25
        └── images/                             ← slide ပုံများ
```

> 💡 ဒီ repo ကိုယ်တိုင်က သင်ခန်းစာထဲက စည်းမျဉ်းတွေအတိုင်း ဖွဲ့ထားပါတယ်:
> - ဖိုင်အမျိုးအစားအလိုက် folder ခွဲထားတယ် (slide 16–17)
> - README နဲ့ .gitignore ပါတယ် (slide 18–19)
> - ဖိုင်နဲ့ folder နာမည်တွေကို English၊ စာလုံးအသေး၊ kebab-case နဲ့ ပေးထားတယ် (slide 20–21)
> - Commit message တွေကို `docs: ...` ပုံစံနဲ့ ရေးထားတယ် (slide 23) — **Commits** ကို နှိပ်ပြီး ကြည့်ပါ
