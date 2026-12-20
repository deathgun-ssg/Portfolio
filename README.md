<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Sujal Singh Gaharwar: Penetration Tester, Ethical Hacker, Digital Forensics">
</p>

<p align="center">
  <a href="https://deathgun-ssg.github.io/Portfolio/"><img src="https://img.shields.io/badge/▶_ENTER_THE_SITE-b30000?style=for-the-badge&labelColor=0d0d0d" alt="Enter the site"></a>
  <a href="https://github.com/deathgun-ssg"><img src="https://img.shields.io/badge/GitHub-deathgun--ssg-0d0d0d?style=for-the-badge&logo=github&logoColor=ff2a2a&color=b30000" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/sujal-singh-gaharwar-771992286"><img src="https://img.shields.io/badge/LinkedIn-Connect-0d0d0d?style=for-the-badge&logo=linkedin&logoColor=ff2a2a&color=b30000" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,threejs,github&perline=5" alt="HTML, CSS, JavaScript, Three.js, GitHub">
</p>

<p align="center"><code>an interactive 3D portfolio where a jet engine comes apart as you scroll</code></p>

https://github.com/user-attachments/assets/aa47008c-ca59-495e-96b7-fe55487f89e5

<br>

<table align="center">
  <tr>
    <td align="center" width="25%"><h2>1</h2><sub>HTML FILE</sub></td>
    <td align="center" width="25%"><h2>0</h2><sub>DEPENDENCIES</sub></td>
    <td align="center" width="25%"><h2>7</h2><sub>STAGES · 7 TOOLS</sub></td>
    <td align="center" width="25%"><h2>3D</h2><sub>WEBGL ENGINE</sub></td>
  </tr>
</table>

---

## 💀 `> cat about.txt`

This is my personal portfolio as a cybersecurity fresher focused on penetration testing and ethical hacking. It presents my skills, projects, internship, bug bounty work and certifications in one scrolling page, built around a **photorealistic 3D jet engine rendered in the browser**.

The engine flies in on load, then comes apart stage by stage as you scroll. Every stage is a tool I use in testing.

---

## ⚙️ THE ENGINE: ONE STAGE, ONE TOOL

<p align="center">
  <img src="assets/engine.svg" width="100%" alt="Animated diagram: a jet engine separates into seven stages labelled Nmap, Burp Suite, Wireshark, Metasploit, SQLMap, Python and Autopsy/Volatility">
</p>

---

## 🔥 HIGHLIGHTS

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 3D scroll experience</h3>
      <p>A jet engine flies in on load, then separates stage by stage as you scroll. Each stage is labelled with a tool.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📱 Fully responsive</h3>
      <p>Layout, labels and navigation are tuned for phones, tablets and desktops. Render quality adapts automatically on slower devices.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>♿ Accessible by design</h3>
      <p>Respects <code>prefers-reduced-motion</code>, uses semantic HTML, visible keyboard focus and readable contrast.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📦 Zero dependencies</h3>
      <p>One self-contained HTML file. Three.js is bundled inline, so there is nothing to install or build.</p>
    </td>
  </tr>
</table>

<details>
<summary><b>🔧 UNDER THE HOOD</b></summary>

<br>

- **Adaptive render quality:** the 3D pixel ratio steps down automatically if the frame rate drops.
- **Eased scrolling:** the engine follows the page with smoothing instead of snapping to it.
- **Scroll-driven explode:** the intake end separates first, and the stages spread in sequence.
- **Live labels:** each tool label is tied to its engine stage with a leader line that tracks it in 3D space.
- **Polish:** scrambling role text, magnetic buttons, spotlight cards and reveal-on-scroll animations.
- **Mobile care:** safe-area insets for notched phones, and a simplified label layout on narrow screens.

</details>

---

## 🗂️ SECTIONS

| # | Section | What's inside |
|:-:|---|---|
| 01 | **Intro** | Who I am and what I do |
| 02 | **Technical arsenal** | The interactive engine, one tool per stage |
| 03 | **At a glance** | Key numbers |
| 04 | **Skills** | Security domains, recon tooling, forensics, programming, operating systems |
| 05 | **Experience & education** | Cyber Police, Madhya Pradesh internship and BCA (Hons.) |
| 06 | **Projects** | SSG OS, DeathGun SSH Suite, DeathProbe and a Linux security homelab |
| 07 | **Bug bounty** | Vulnerability research on Intigriti |
| 08 | **Certifications** | Cisco Networking Academy and Deloitte |
| 09 | **Contact** | Email, LinkedIn, GitHub |

---

## 🧰 TECH STACK

| Layer | Tech |
|---|---|
| **Markup & styling** | HTML5, CSS3 (custom properties, grid, flexbox, `clamp()` fluid type) |
| **Logic** | Vanilla JavaScript |
| **3D** | [Three.js](https://threejs.org/) with WebGL, procedural geometry and physically based materials |
| **Font** | Schibsted Grotesk via Google Fonts, with system fallbacks |

---

## 📁 PROJECT STRUCTURE

```text
.
├── index.html      # the entire site (HTML, CSS, JS and Three.js)
├── README.md
└── assets/
    ├── banner.svg  # animated README banner
    └── engine.svg  # animated engine diagram
```

---

<details>
<summary><b>🚀 DEPLOYMENT (GitHub Pages)</b></summary>

<br>

1. Push `index.html` to the root of the `main` branch.
2. Open **Settings → Pages**.
3. Set the source to **Deploy from a branch**, then choose `main` and `/ (root)`.
4. The site goes live at `https://deathgun-ssg.github.io/Portfolio/`.

It can also be hosted on Netlify, Vercel or Cloudflare Pages by uploading the single file.

</details>

<details>
<summary><b>🌐 BROWSER SUPPORT</b></summary>

<br>

Works in current versions of Chrome, Edge, Firefox and Safari, on desktop, Android and iOS. WebGL is required for the 3D engine. Without it, the rest of the page still works.

</details>

---

## 📫 CONTACT

<p align="center">
  <a href="https://github.com/deathgun-ssg"><img src="https://img.shields.io/badge/GitHub-deathgun--ssg-0d0d0d?style=for-the-badge&logo=github&logoColor=ff2a2a&color=b30000" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/sujal-singh-gaharwar-771992286"><img src="https://img.shields.io/badge/LinkedIn-Sujal_Singh_Gaharwar-0d0d0d?style=for-the-badge&logo=linkedin&logoColor=ff2a2a&color=b30000" alt="LinkedIn"></a>
  <a href="mailto:roronoa.ssg@gmail.com"><img src="https://img.shields.io/badge/Email-roronoa.ssg@gmail.com-0d0d0d?style=for-the-badge&logo=gmail&logoColor=ff2a2a&color=b30000" alt="Email"></a>
</p>

<p align="center">
  <code>// find. break. erase.</code><br>
  <sub>Stay curious. Stay paranoid. Test everything.</sub>
</p>
