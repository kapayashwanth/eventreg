# Tech Innovation Summit 2026 — Event Registration

A single-page, production-ready **Event Registration Website** built with
**HTML5, CSS3, and vanilla JavaScript**. Designed to be deployed directly to
**Netlify** with first-class support for **Netlify Forms**.

---

## ✨ Features

- 🎨 **Elegant, minimal design** — Beige/off-white background (`#F5F0E6`) with
  black text and a card-style form
- 📱 **Fully responsive** — Looks great on mobile, tablet, and desktop
- 🅰️ **Claude-inspired typography** — Clean, modern sans-serif stack
- ♿ **Accessible** — Semantic HTML, proper labels, keyboard-friendly focus
  states, and `prefers-reduced-motion` support
- 📝 **Netlify Forms integration** — No backend required, no serverless
  functions, no JavaScript-based submission
- 🛡️ **Spam protection** — Built-in honeypot field
- ⚡ **Zero dependencies** — Single HTML file, no build step, no frameworks

---

## 📂 Project Structure

```
.
├── event-registration.html   # The entire site (HTML + CSS + JS)
└── README.md                 # This file
```

The project is intentionally a **single file** to make it trivial to copy,
share, and deploy. Everything — markup, styles, and scripts — lives inside
`event-registration.html`.

---

## 🚀 Quick Start

### Option 1 — Deploy to Netlify (Recommended)

1. Go to **[app.netlify.com/drop](https://app.netlify.com/drop)**
2. Drag the `event-registration.html` file (or the whole folder) onto the
   page
3. Netlify will publish it instantly and give you a public URL
4. Form submissions will appear under **Forms** in your Netlify dashboard

### Option 2 — Deploy via Git

1. Push this folder to a Git repository (GitHub, GitLab, Bitbucket)
2. In Netlify, click **Add new site → Import an existing project**
3. Select your repository
4. Leave build settings empty (no build command, publish directory = `/`)
5. Click **Deploy site**

### Option 3 — Preview Locally

Simply double-click `event-registration.html` to open it in your browser.
That's it — no server, no dependencies.

> **Note:** Netlify's form detection only works on a deployed site. If you
> want to test the actual submission flow locally, run a quick local server
> (e.g. `npx serve`) and configure a Netlify CLI dev environment, or just
> deploy to Netlify and test there.

---

## 📋 Form Fields

| Field          | Type     | Required | Notes                                         |
| -------------- | -------- | -------- | --------------------------------------------- |
| Name           | text     | ✅       | —                                             |
| Roll Number    | text     | ✅       | —                                             |
| Department     | select   | ✅       | Options: `CSE`, `AID`, `ECE`                  |
| Year           | select   | ✅       | Options: `1`, `2`, `3`, `4`                   |
| Section        | select   | ✅       | Dynamically populated based on department     |

### Section logic

- **CSE** → user can choose `CSE A`, `CSE B`, or `CSE C`
- **AID** → auto-set to `No Section`
- **ECE** → auto-set to `No Section`

Changing the department resets the section dropdown.

---

## 🛠️ Customization

All design tokens live in CSS custom properties at the top of the
`<style>` block:

```css
:root {
  --color-bg: #F5F0E6;
  --color-text: #000000;
  --color-accent: #1a1a1a;
  --color-muted: #5a5a5a;
  --color-card: #ffffff;
  --color-border: #e3ddd0;
  --radius-lg: 16px;
  --radius-md: 10px;
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.04);
  --shadow-md: 0 10px 30px rgba(0, 0, 0, 0.06);
}
```

### Common tweaks

- **Change event details** → Edit the `.event-meta` block in the HTML
- **Add departments** → Update the `<option>` list in `#department` AND
  the `SECTIONS` object in the `<script>` block
- **Add more sections** → Extend the `SECTIONS` object in JavaScript
- **Change fonts** → Update the `font-family` stack on the `body` selector
- **Brand color** → Adjust `--color-text` and the submit button background

---

## 🔌 Netlify Forms — How It Works

Netlify automatically detects any `<form>` element with the
`data-netlify="true"` attribute and starts capturing submissions. You don't
need to write a backend, configure an API, or set up a serverless function.

### What this site sends to Netlify

```html
<input type="hidden" name="form-name" value="event-registration" />

<form name="event-registration" method="POST" data-netlify="true">
  <input name="name" />
  <input name="rollNumber" />
  <select name="department">…</select>
  <select name="year">…</select>
  <select name="section">…</select>
  <button type="submit">Register Now</button>
</form>
```

### Viewing submissions

1. Open your site in the **Netlify dashboard**
2. Go to **Forms**
3. Click on `event-registration`
4. View, filter, or export submissions as CSV

### Optional: Add a success page

You can append `action="/thanks.html"` to the `<form>` to redirect users to
a custom thank-you page after submission.

---

## ♿ Accessibility

- All form fields have associated `<label>` elements
- Required fields are marked with a visible `*` and `aria-hidden="true"`
- Focus rings are clearly visible (keyboard navigation)
- Color contrast meets WCAG AA
- Respects `prefers-reduced-motion`
- Semantic HTML5 elements (`<main>`, `<header>`, `<section>`, `<footer>`)

---

## 🌐 Browser Support

Tested and working on the latest two versions of:

- ✅ Chrome / Edge
- ✅ Firefox
- ✅ Safari (macOS & iOS)
- ✅ Samsung Internet

The site uses no build tools, no polyfills, and no transpilation — just
modern, standard HTML5, CSS3, and ES6 JavaScript.

---

## 📄 License

This project is open source and free to use for any purpose — personal,
educational, or commercial. No attribution required, but always appreciated. ✨

---

## 🙏 Credits

- Typography stack inspired by **Claude's** clean, modern aesthetic
- Built with vanilla web technologies — no frameworks, no dependencies
