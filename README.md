# 💬 Testimonial Grid - Frontend Mentor Challenge

A clean, responsive testimonial layout built with **HTML5** and **CSS Grid**, based on the [Frontend Mentor](https://www.frontendmentor.io/) challenge. This project replicates a multi-column testimonial card layout using semantic HTML, CSS Grid, and a mobile-first approach.

![Desktop Preview](./assets/design/desktop-design.jpg)
![Mobile Preview](./assets/design/mobile-design.jpg)

---

## 🔍 Overview

> **"Real testimonials. Real layout logic."**  
This challenge focuses on creating a **complex grid layout** with variable card sizes, backgrounds, and content alignment using pure CSS Grid — no frameworks, no hacks.

- ⚡ Built in under **1 hour**
- 🔧 Zero JavaScript
- 🧠 Emphasis on **semantic HTML**, **modular CSS**, and **clean BEM naming**
- 📱 Fully responsive (Mobile ↔️ Desktop)
- 🎨 Styled with **custom CSS variables** and reset layers

---

## 📸 Live Demo

🔗 [Live Site on Netlify/Vercel](https://bhavikthakur.github.io/Testimonials-grid-section/)

---

## 🛠️ Tech Stack

| Technology | Purpose                         |
|------------|----------------------------------|
| HTML5      | Semantic structure               |
| CSS3       | Styling, layout, responsiveness  |
| CSS Grid   | Core layout logic                |
| BEM Naming | Maintainable CSS architecture    |
| Lazy Loading | Performance optimization       |

---

## 📐 Layout Strategy

### 📱 Mobile First:
- **Single column** stacked layout
- Cards flow naturally using standard `display: block`

### 💻 Desktop Breakpoint @ 1000px:
- Grid layout: `grid-template-columns: repeat(4, 1fr)`
- Custom span logic:
  - Daniel & Patrick span 2 columns
  - Kira spans 2 rows
- Background images and color variation via modifier classes

```css
.main {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}
.main__card--daniel {
  grid-column: span 2;
  background-image: url(../images/bg-pattern-quotation.svg);
}
```
```
📁 assets
 ┣ 📁 css
 ┃ ┣ 📄 reset.css
 ┃ ┣ 📄 app.css
 ┃ ┗ 📄 media.css
 ┣ 📁 images
 ┗ 📄 favicon.png

📄 index.html
```
## 🔧 Setup & Usage  
1. Clone this repository:  
   ```bash
   git clone https://github.com/bhavikthakur/Testimonials-grid-section.git   
2. Open index.html in your browser. 

## ✅ Accessibility & Performance
- ✅ alt text for images
- ✅ loading="lazy" for performance
- ✅ High contrast text for readability
- ⬜ Future improvement: Add aria-* tags and role labels

## 🤝 Connect With Me  
👨‍💻 GitHub: [bhavikthakur](https://github.com/bhavikthakur)   
💼 LinkedIn: [Bhavik Thakur](https://www.linkedin.com/in/bhavik-thakur/)    
🐦 Twitter: [Bhavik Thakur](https://x.com/BhavikkThakur)  

