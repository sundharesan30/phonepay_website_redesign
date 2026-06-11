# PhonePe Redesign — Single-File Web App

A clean, minimal redesign of the [PhonePe](https://www.phonepe.com/) payments application built as a single self-contained HTML file. No frameworks, no build tools, no dependencies (except a Google Font loaded from CDN).

---

## 🚀 Quick Start

Just open the file in any modern browser:

```bash
open phonepe-redesign.html
# or double-click the file in your file manager
```

No server required. Works fully offline (except the Inter font from Google Fonts — falls back gracefully).

---

## 📱 Pages & Features

| # | Page | Description |
|---|------|-------------|
| 0 | **Login** | Entry screen with mobile number + MPIN, UPI ID login, theme toggle |
| 1 | **Home** | Balance card, 8 quick-action shortcuts, recent transactions, offer banner |
| 2 | **Pay** | 4 payment methods, recent contacts, UPI amount entry form |
| 3 | **History** | Filterable transaction list grouped by month (All / Sent / Received / Bills / Recharges) |
| 4 | **Explore** | Financial services (Mutual Funds, Gold, Insurance, FD), Bills & Recharges, Travel |
| 5 | **Profile** | User info, KYC badge, linked banks, preferences, support, logout |

---

## 🌗 Dark / Light Theme

- Toggle button in the **top-right** header (moon 🌙 / sun ☀️)
- Also available on the **Login screen** and **Profile → Preferences**
- Persists for the session via a CSS `data-theme` attribute on `<html>`
- All colours use CSS custom properties (`var(--bg)`, `var(--surface)`, etc.) so switching is instant with zero flicker

---

## 🔐 Auth Flow

```
Login Screen
    │  Enter phone + MPIN (any non-empty value works in demo)
    ▼
Main App  ──────────────────────────────────────────────────┐
  Home → Pay → History → Explore → Profile                  │
                                        │  Logout button    │
                                        ▼                   │
                                   Login Screen ◄───────────┘
```

> **Demo credentials:** any non-empty mobile number + any non-empty MPIN will log you in.

---

## 🎨 Design System

### Colour Palette

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--purple` | `#5F259F` | same | Brand primary, CTAs |
| `--purple-light` | `#7B3FC4` | same | Hover, gradients |
| `--accent` | `#00D09C` | same | Credit amounts, growth |
| `--danger` | `#EF4444` | same | Debit amounts, logout |
| `--bg` | `#F7F5FB` | `#0E0718` | Page background |
| `--surface` | `#FFFFFF` | `#1A0F2E` | Cards, inputs |
| `--text` | `#1A0A3B` | `#F0EAFB` | Body copy |

### Typography

- **Font:** Inter (Google Fonts) — system-ui fallback
- Scale: 10 px labels → 12 px meta → 13–14 px body → 16 px section → 22–30 px display

### Spacing & Radius

- Base card radius: `16px`
- Smaller elements: `10px`
- Bottom nav height: `~68px` (content padded 90 px from bottom)

---

## 🗂️ File Structure

Everything lives in **one HTML file** — no separate CSS or JS files needed.

```
phonepe-redesign.html
├── <head>          Google Fonts import, all CSS (design tokens, components)
├── #loginScreen    Login / splash page
├── #mainApp
│   ├── .topbar     Logo + theme toggle + avatar + logout
│   ├── .main
│   │   ├── #pageHome
│   │   ├── #pagePay
│   │   ├── #pageHistory
│   │   ├── #pageExplore
│   │   └── #pageProfile
│   └── .bottom-nav  5-tab navigation
├── #toast          Global toast notification
└── <script>        Navigation, login/logout, theme, toast (vanilla JS, ~60 lines)
```

---

## ⚙️ Key JavaScript Functions

| Function | Purpose |
|----------|---------|
| `doLogin()` | Validates inputs, hides login screen, shows app |
| `doLogout()` | Resets form, hides app, shows login screen |
| `navigate(page)` | Switches active page + highlights nav tab |
| `toggleTheme()` | Flips `data-theme` on `<html>`, updates icons |
| `showToast(msg)` | Shows 2.2 s bottom notification |
| `setFilter(el)` | Toggles active filter chip in History |

---

## 📐 Responsive Behaviour

- Base layout targets **mobile** (320–480 px) — mimics a native app
- Side padding increases slightly at ≥ 500 px
- Content max-width capped at **480 px** and centred — looks clean on desktop too
- Bottom nav is `position: fixed` — always visible
- Horizontal scroll for contacts row and filter chips (no visible scrollbar)

---

## 🛠️ Customisation Tips

**Change the user name / balance:**
Search for `Rahul Kumar` and `12,480` in the HTML and replace with real values.

**Add a new Quick Action:**
Copy a `.quick-item` block in `#pageHome` and change the emoji + label + `onclick`.

**Swap brand colour:**
Change `--purple: #5F259F` in `:root` to any hex colour — all UI updates automatically.

**Make login functional:**
Replace the `doLogin()` body with a `fetch()` call to your auth API; store the token in `sessionStorage`.

---

## 📄 Licence

This is a **UI prototype / design exercise** only. PhonePe, its logo, brand name, and all associated trademarks are the property of PhonePe Pvt. Ltd. This project is not affiliated with or endorsed by PhonePe.

---

*Built with vanilla HTML · CSS custom properties · ~60 lines of JS · Zero dependencies*
