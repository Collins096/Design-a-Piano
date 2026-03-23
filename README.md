# 🎹 Piano UI Project

A responsive piano interface built using **HTML and CSS**. This project demonstrates key frontend concepts such as the CSS box model, positioning, pseudo-elements, and media queries.

---

## 📌 Project Overview

This project creates a visual representation of a piano keyboard:

* White keys are created using standard HTML elements
* Black keys are generated using CSS `::after` pseudo-elements
* The layout is responsive and adapts to different screen sizes

---

## 🚀 Features

* 🎹 Realistic piano key layout
* 🎨 Clean and structured CSS
* ⚙️ Use of pseudo-elements (`::after`) for black keys
* 📱 Responsive design with media queries
* 📦 Consistent box model using `border-box`

---

## 🧠 Concepts Practiced

* CSS Box Model (`box-sizing: border-box`)
* Positioning (`relative` and `absolute`)
* Pseudo-elements (`::before`, `::after`)
* Float layout
* Media queries for responsiveness
* Class combination selectors (`.key.black--key`)

---

## 🏗️ Project Structure

```
piano-project/
│
├── index.html
├── styles.css
└── README.md
```

---

## 💡 How It Works

### White Keys

* Created using `.key` class
* Styled with fixed width, height, and spacing

### Black Keys

* Created using:

```css
.key.black--key::after
```

* These are pseudo-elements positioned on top of white keys

---

## 📱 Responsive Design

The layout adjusts based on screen size:

* **Mobile (≤ 768px)**
  Smaller piano width and logo size

* **Tablet (769px – 1199px)**
  Medium-sized layout

* **Desktop (≥ 1200px)**
  Full-size layout

---

## 🛠️ How to Run

1. Download or clone the repository
2. Open `index.html` in your browser

---

## 📸 Preview

A styled piano interface with aligned white and black keys and a centered logo.

---

## ✍️ Author

**Collins Mwangi**

---

## 📜 License

This project is open-source and free to use for learning purposes.

---

## ✅ Git Commit Message

```
feat: build responsive piano UI using HTML and CSS

- Added structured piano layout
- Implemented black keys using ::after pseudo-elements
- Applied border-box model globally
- Styled keys with positioning and float layout
- Added responsive design with media queries
```

---

## 🌐 Repository Description

```
A responsive piano UI built with HTML and CSS showcasing pseudo-elements, positioning, and media queries.
```
