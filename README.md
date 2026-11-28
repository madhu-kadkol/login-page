# ✨ Emerald & Gold Animated Auth Card

A luxury, responsive sliding authentication card featuring custom diagonal curved curtain transitions, floating label micro-interactions, and gold-leaf typography. Built with pure Vanilla HTML5, CSS3, and JavaScript—zero build steps, zero external runtime libraries.

---

## 🌐 Live Demo

🔗 **[View Live Demo](https://madhu-kadkol.github.io/login-page/)** *(Deployable via GitHub Pages)*  
📍 **Localhost**: `http://localhost:8080`

---

## 🎥 Video & Preview

<!-- Replace the video/gif link below with your screen recording or hosted demo video -->
https://github.com/user-attachments/assets/demo-preview.mp4

> 💡 **Tip**: You can drag and drop your recorded `.mp4`, `.webm`, or `.gif` file directly into this README on GitHub to embed an interactive preview video.

<div align="center">
  <img src="https://via.placeholder.com/800x450/022c22/f6e6b4?text=Emerald+%26+Gold+Auth+Card+Preview" alt="Auth Card Preview" width="100%" style="border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.3);" />
</div>

---

## ✨ Features

- 🎭 **Curved Diagonal Curtain Transitions**: Distinctive dual-layer skewed diagonal curtains that slide and morph seamlessly between Sign In and Registration views with high-precision cubic-bezier curves (`cubic-bezier(0.77, 0, 0.175, 1)`).
- 🏷️ **Floating Animated Labels**: Smooth CSS `:not(:placeholder-shown)` and `:focus` label transitions without JavaScript input listeners.
- 📱 **Adaptive Responsive Design**: Desktop two-panel display with smooth mobile stack transition (`@media (max-width: 720px)`) ensuring forms remain easily accessible on any screen size.
- ♿ **Accessibility First**: Implements native `inert`, `aria-hidden`, explicit `label` associations, and focus-visible rings for keyboard navigation.
- ⚡ **Zero Dependencies**: Pure HTML5, modern CSS variables, and vanilla JavaScript. No heavy bundlers or node modules required.

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/madhu-kadkol/login-page.git
cd INSTA
```

### 2. Run Locally

You can run the project using any local web server:

**Using Python:**
```bash
python3 -m http.server 8080
```
Then visit [http://localhost:8080](http://localhost:8080) in your browser.

**Using Node / npx:**
```bash
npx serve .
```

**Using VS Code:**  
Right-click `index.html` and click **"Open with Live Server"**.

---

## 📁 Project Structure

```text
INSTA/
├── index.html       # Semantic HTML5 layout with login & registration forms
├── style.css        # Luxury design system, CSS variables, and curtain animations
├── script.js        # State toggling, form handling, and accessibility controls
└── README.md        # Documentation, video demo, and setup guide
```

---

## 🎨 Color Palette

| Token | Hex | Preview |
| :--- | :--- | :--- |
| `--emerald-950` | `#022c22` | Deep Emerald Base |
| `--emerald-900` | `#064e3b` | Forest Emerald Accent |
| `--emerald-700` | `#047857` | Active Input Border |
| `--gold-light`  | `#f6e6b4` | Golden Text Accent |
| `--gold-mid`    | `#d4af37` | Metallic Gold Border |
| `--porcelain`   | `#fdfcf9` | Card Face Background |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
