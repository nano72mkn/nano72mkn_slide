---
theme: ../themes/slidev-theme-nano72mkn-theme
---

# ー ごちクル ー<br />画像のLCP改善をしてみた

Team Product Win Session Party! #9【大LT大会】<br />2024/10/03

---
layout: intro
---

# LCPとは何なのか

## 01

---

# Imported Slides

You can split your slides.md into multiple files and organize them as you want using the `src` attribute.

#### `slides.md`

```markdown
# Page 1

Page 2 from main entry.

---

## src: ./subpage.md
```

<br>

#### `subpage.md`

```markdown
# Page 2

Page 2 from another file.
```

[Learn more](https://sli.dev/guide/syntax.html#importing-slides)

---

# コードブロックのテスト

```ts {2-3|5|all}
function add(
  a: Ref<number> | number,
  b: Ref<number> | number
) {
  return computed(() => unref(a) + unref(b))
}
```
