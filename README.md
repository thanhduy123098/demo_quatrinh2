# README.md

````md
# Brightness Control via HTML DOM

A simple web project demonstrating how to manipulate the DOM using JavaScript to control screen brightness dynamically.

## 📌 Project Overview

This project simulates a basic brightness controller using:

- HTML for structure
- CSS for styling and transitions
- JavaScript DOM manipulation for interactivity

Users can increase or decrease the background brightness using buttons, while the current brightness percentage updates in real-time.

---

## 🎯 Features

- Increase brightness by 20%
- Decrease brightness by 20%
- Real-time percentage display
- Smooth background transition effect
- Prevents brightness from exceeding limits (0% → 100%)

---

## 🛠 Technologies Used

- HTML5
- CSS3
- JavaScript (DOM)

---

## 📂 Project Structure

```bash
project-folder/
│
├── index.html
└── README.md
````

---

## 🧠 DOM Concepts Applied

This project demonstrates several important DOM concepts:

### 1. Element Selection

```javascript
document.getElementById()
```

Used to retrieve buttons and text elements.

---

### 2. Event Handling

```javascript
button.onclick = function () {}
```

Detects user interaction through button clicks.

---

### 3. DOM Manipulation

```javascript
document.body.style.backgroundColor
```

Changes the page background brightness dynamically.

```javascript
element.innerText
```

Updates text content instantly.

---

## ⚙️ How It Works

Brightness is controlled using the HSL color model:

```javascript
"hsl(0,0%," + doSang + "%)"
```

* `0%` → Completely black
* `100%` → Completely white

Each button click changes the brightness level by `20%`.

---

## ▶️ How to Run

1. Download or clone this repository

```bash
git clone <your-repository-link>
```

2. Open `index.html` in a web browser.

---

## 📸 Preview

Interface contains:

* A brightness percentage display
* Increase button
* Decrease button
* Smooth transition effect

---

## 📖 Learning Purpose

This project is designed for beginners learning:

* HTML DOM
* JavaScript events
* Real-time UI updates
* Basic interactive web development

---

## 👨‍💻 Author

Created by **Do Thanh Duy**

---

## 📜 License

This project is for educational purposes.

```
```
