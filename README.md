# ✨ Emerald & Gold Animated Auth Card

A luxury, responsive sliding authentication card featuring custom diagonal curved curtain transitions, floating label micro-interactions, and gold-leaf typography. Built with pure Vanilla HTML5, CSS3, and JavaScript—zero build steps, zero external runtime libraries.

---

## 🌐 Live Demo

🔗 **[View Live Demo](https://madhu-kadkol.github.io/login-page/)** *(Deployable via GitHub Pages)*  
📍 **Localhost**: `http://localhost:8080`

---

## 🎥 Video & Live Preview

<div align="center">
  <img src="assets/demo.gif" alt="Emerald & Gold Animated Auth Card Live Demo" width="100%" style="border-radius: 14px; box-shadow: 0 16px 40px rgba(2, 44, 34, 0.25);" />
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
cd login-page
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
