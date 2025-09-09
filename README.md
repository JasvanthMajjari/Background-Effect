# 🖼️ Image Background Change Effect

This project showcases a simple and interactive image comparison effect using HTML, CSS, and JavaScript. As the user moves their mouse across the image, a "before-and-after" reveal is triggered, showing how one image transitions into another with a draggable vertical line.

---

## ✨ Features

- Clean and minimal layout
- Mouse-driven horizontal swipe effect
- Fully responsive design
- Custom arrow indicator for interaction
- Bootstrap Icons (optional)

---

## 📦 Installation

1. **Clone the repository:**

```cmd
         clone https://github.com/your-username/image-background-change-effect.git
        cd image-background-change-effect
🛠️ Usage

    1.Open index.html in your browser.

    2.Move your mouse over the image to reveal the effect.

  You can update the following images in the public/images/ folder:
      - original.jpg — the image to reveal
      - transparent.png — the base image (partially transparent or filtered)
      - background.png — background behind the image box (optional)
      - arrow.png — the draggable indicator arrow

🌐 File Structure

image-background-change-effect/
│
├── public/
│   └── images/
│       ├── background.png
│       ├── transparent.png
│       ├── original.jpg
│       └── arrow.png
│
├── src/
│   ├── style.css
│   └── script.js
│
├── index.html
├── package.json
├── .gitignore
└── README.md

🧠 How It Works

      The .img-wrap div contains the "original" image and its width changes dynamically based on mouse position using JavaScript. A draggable line with an arrow follows the boundary to enhance UX.
📄 License

      This project is open-source and available under the ISC License