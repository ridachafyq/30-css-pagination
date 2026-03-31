# CSS Pagination Collection

A single-page project that showcases **30 different pagination styles** created using **pure HTML and CSS**.

Each pagination component demonstrates different UI techniques such as gradients, outlines, neon glow, shadows, and unique border styles.
This project serves as a **design reference and learning resource** for building pagination components without JavaScript.

---

## ✨ Features

* 🎨 30 unique pagination designs
* ⚡ Pure CSS (no JavaScript)
* 📱 Responsive gallery layout
* ♿ Accessible navigation structure
* 🌙 Dark mode friendly
* 🧩 Easy to reuse in real projects

---

## 🧱 Project Structure

```id="a9t1m3"
index.html
style.css
README.md
```

---

## 🧠 How It Works

Each pagination component is built with semantic HTML:

```html id="y6g4pq"
<nav aria-label="Pagination">
  <ul role="list">
    <li><button>Prev</button></li>
    <li><button aria-current="page">1</button></li>
    <li><button>2</button></li>
    <li><button>3</button></li>
    <li><button>4</button></li>
    <li><button>5</button></li>
    <li><button>Next</button></li>
  </ul>
</nav>
```

* The layout uses a **gallery grid** where each cell shows one pagination style.
* Each design has its own class:

```

.pg-1 → .pg-30

```

These classes apply different visual effects to the pagination buttons.

---

## 🎨 CSS Techniques Used

Some pagination styles demonstrate:

* Pill-shaped buttons
* Outline styles
* Gradient backgrounds
* Neon glow effects
* Glassmorphism
* Beveled edges
* Dashed and double borders
* Shadow lift hover effects
* Brutalist UI style
* Underline pagination
* Chip-style buttons
* SVG icons via data-URI
* Conic gradient borders
* Rainbow borders
* Striped backgrounds
* Notched corners

---

## ♿ Accessibility

Accessibility considerations include:

* Semantic `<nav aria-label="Pagination">`
* List structure with `<ul>`
* `aria-current="page"` for active page
* `:focus-visible` rings for keyboard users
* Disabled states for unavailable buttons
* Real `<button>` elements for proper interaction

---

## 🎯 Use Cases

* Learning **advanced CSS UI styling**
* UI inspiration for designers
* Ready-to-use **pagination components**
* Teaching CSS hover and layout techniques

---

## 🚀 Getting Started

1. Clone the repository

```id="2p0b7n"
git clone https://github.com/yourusername/css-pagination-collection.git
```

2. Open `index.html` in your browser.

No frameworks or dependencies required.

---

## 📄 License

Free to use for learning and personal projects.
