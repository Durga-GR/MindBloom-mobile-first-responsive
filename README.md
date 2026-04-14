# 🌿 MindBloom — Mental Health & Therapy Website

A responsive mental health center website built with pure HTML and CSS. Demonstrates mobile-first responsive design using CSS media queries, Flexbox, and CSS Grid.

---

## 📁 Project Structure

```
├── index.html      # Main HTML file — all sections and content
├── style.css       # All styles including responsive media queries
└── README.md       # This file
```

---

## 🖥️ Sections

| Section | Description |
|---|---|
| Header | Fixed navbar with logo, nav links, and hamburger menu |
| Hero | Headline, CTA buttons, trust points, and stats card |
| Services | 6 therapy service cards in a responsive grid |
| About | Two-column layout with stats grid |
| Therapists | Team cards with avatar, role, and rating |
| Contact | Booking form with contact info |
| Footer | Links, social media, and crisis helpline bar |

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout Changes |
|---|---|
| Desktop (> 768px) | Full nav, 3-column grids, side-by-side sections |
| Tablet (≤ 768px) | Hamburger menu, 2-column grids, stacked sections |
| Mobile (≤ 480px) | Single-column grids, full-width buttons, tighter padding |

---

## 🛠️ Technologies Used

- **HTML5** — semantic structure
- **CSS3** — Flexbox, CSS Grid, custom properties (variables), media queries
- **Google Fonts** — Lora (headings) + Poppins (body)
- **Vanilla JavaScript** — sticky header, hamburger menu toggle, form handler

---

## 🚀 How to Run

No build tools or dependencies needed.

1. Clone or download the project
2. Open `index.html` in any browser

Or use VS Code with the **Live Server** extension:
1. Install Live Server (`Ctrl + Shift + X` → search "Live Server")
2. Right-click `index.html` → **Open with Live Server**

---

## 🔍 Testing Responsiveness

1. Open the page in **Chrome**
2. Press `F12` → click the **Toggle Device Toolbar** icon (or `Ctrl + Shift + M`)
3. Select a device: iPhone SE, iPhone 12 Pro, iPad, etc.
4. Check that:
   - Hamburger menu appears and works on mobile
   - Grids collapse from 3 → 2 → 1 column as screen shrinks
   - No horizontal scrollbar (no overflow)
   - Buttons go full width on small screens
   - All text is readable without zooming

---

## 🎨 Color Palette

| Variable | Hex | Usage |
|---|---|---|
| `--green-dark` | `#2d6a4f` | Buttons, headings |
| `--green-mid` | `#52a872` | Accents, tags |
| `--green-light` | `#e8f5eb` | Section backgrounds |
| `--cream` | `#faf8f4` | Page background |
| `--text-dark` | `#1e2d26` | Main text |
| `--text-muted` | `#6b7c72` | Secondary text |

---

## 📋 Task Objective

This project was built as part of **Task 4 — Make a Website Mobile-Friendly Using CSS Media Queries**.

Key concepts demonstrated:
- Writing media queries targeting `max-width: 768px` and `max-width: 480px`
- Stacking multi-column layouts vertically on small screens
- Collapsing desktop nav into a hamburger menu
- Scaling images and containers to prevent overflow
- Reducing font sizes and padding for mobile viewports
