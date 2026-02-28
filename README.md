# 🎨 CSS Specificity & HTML Forms

> Learning CSS selector priority and HTML form controls with examples.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

---

## ✨ What's Inside

- 📋 Registration Form with validation
- 🎨 Student Registration Form with CSS specificity demo
- 🔵 CSS Selector Priority examples

---

## 📁 Folder Structure
```
📁 project/
   ├── 📄 form.html         → Registration form
   ├── 📄 specificity.html  → CSS specificity demo
   └── 📄 selector.html     → Selector priority example
```

---

## 🔄 Page Flow
```mermaid
flowchart TD
    A([🌐 Open File]) --> B{Which File?}
    B --> C[📋 form.html]
    B --> D[🎨 specificity.html]
    B --> E[🔵 selector.html]

    C --> C1[Name - Email - Password\nGender - DOB - Mobile\nSubmit Button]

    D --> D1[Element Selector → gray border]
    D1 --> D2[ID Selector → blue border]
    D2 --> D3[!important → red wins]

    E --> E1[p tag → red]
    E1 --> E2[ID selector → blue]
    E2 --> E3[!important → green wins]

    style A fill:#203a43,color:#fff
    style B fill:#2c5364,color:#fff
    style C fill:#E34F26,color:#fff
    style D fill:#1572B6,color:#fff
    style E fill:#264de4,color:#fff
```

---

## 📚 CSS Specificity Order Learned

| Priority | Selector | Example |
|----------|----------|---------|
| 1st | `!important` | `.force { color: red !important }` |
| 2nd | ID | `#username { border: blue }` |
| 3rd | Class | `.highlight { border: green }` |
| 4th | Element | `input { border: gray }` |

---

## ▶️ How to Run
```bash
1. Download the files
2. Open any .html file in browser
3. See CSS specificity in action!
```

---

> *The more specific the selector, the more powerful it is* 💪
