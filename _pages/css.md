---
layout: single
title: "CSS"
permalink: /css/
toc: true
sidebar:
  nav: docs
---


# CSS Basics 🎨

CSS (Cascading Style Sheets) is used to style and design web pages.
![CSS](/assets/images/3D%20CSS.png)

---

## 🔹 What is CSS?

* CSS controls the look and feel of a website
* It is used for colors, layouts, spacing, and fonts
* It works along with HTML

---
## 🔹Watch Tutorial Video
<iframe width="560" height="315" src="https://www.youtube.com/embed/G3e-cpL7ofc?si=vLsdmJl7LzWuxSwt" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

## 🔹 CSS Syntax

```css
selector {
  property: value;
}
```

---

## 🔹 Example

```css
h1 {
  color: blue;
  font-size: 30px;
}
```

👉 This will make all `<h1>` text blue and larger.

---

## 🔹 Types of CSS

### Inline CSS

```html
<h1 style="color:red;">Hello</h1>
```

### Internal CSS

```html
<style>
  h1 {
    color: green;
  }
</style>
```

### External CSS

```html
<link rel="stylesheet" href="style.css">
```

---

## 🔹 Selectors

```css
p {
  color: black;
}

.className {
  color: red;
}

#idName {
  color: blue;
}
```

---

## 🔹 Colors and Background

```css
body {
  background-color: lightgray;
}

p {
  color: darkblue;
}
```

---

## 🔹 Box Model

👉 CSS Box Model consists of:

* Content
* Padding
* Border
* Margin

```css
div {
  margin: 10px;
  padding: 10px;
  border: 1px solid black;
}
```

---

## 🔹 Flexbox (Layout)

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

## 🔹 Grid (Layout)

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
}
```

---

## 🔹 Responsive Design

```css
@media (max-width: 600px) {
  body {
    background-color: yellow;
  }
}
```

---

## 🔹 Common Properties

| Property   | Description      |
| ---------- | ---------------- |
| color      | Text color       |
| background | Background color |
| margin     | Outer spacing    |
| padding    | Inner spacing    |
| font-size  | Text size        |

---

## 🔹 Best Practices

* Use external CSS files
* Keep code clean and organized
* Use meaningful class names
* Avoid inline styles

---

## 🚀 Conclusion

CSS is essential for creating visually appealing and responsive websites.
