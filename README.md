<div align="center">

# ⚡ TNEB Tariff Comparison Calculator 2026

**A civic-tech tool that compares the Old and New 2026 Tamil Nadu electricity tariffs side by side, slab by slab.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-tnebcalc.pages.dev-f59e0b?style=for-the-badge)](https://tnebcalc.pages.dev/)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black)

</div>

---

## 📖 Overview

When the new tariff structure was announced, many Tamil Nadu (TNEB / TANGEDCO) consumers were unsure what it meant for their bills. This calculator makes the difference clear: enter your units and instantly see the old bill, the new bill, and what you save.

It is fully client-side with no backend and works on any device.

## ✨ Features

- 🔁 **Old vs New tariff engine** with a slab-by-slab breakdown
- 🎯 **Circular savings meter** and real-time calculation
- 📊 **Bar and doughnut charts** of the tariff structure
- 🎚️ **Two-way slider sync** between units and the input field
- 🔄 **Reverse bill calculator** to find the units for a given bill, using a deterministic lower-bound binary search that reuses the same billing functions (no duplicated tariff logic)
- 🪟 **Modal slab breakdown** for detailed cost analysis
- 🌗 **Dark / light theme** toggle
- 📤 **Export** to PDF or screenshot
- 🌩️ Cyberpunk-style UI with a Canvas lightning background and GSAP scroll animations
- 📱 Fully responsive

## ✅ Built-in Validation

The tariff engine is checked against known values:

| Units | Old bill | New bill |
|---|---|---|
| 264 | ₹535.80 | ₹300.80 |
| 200 | n/a | ₹0.00 |

Bills converge above 500 units.

## 🛠️ Tech Stack

`HTML5` · `CSS3` · `Vanilla JavaScript` · `Canvas API` · `Chart.js` · `GSAP` · `Orbitron` + `JetBrains Mono` fonts

## 🚀 Run Locally

```bash
git clone https://github.com/barathraj0812/TNEB-Calculator-2026.git
cd TNEB-Calculator-2026
# open the HTML file in a browser, or:
npx serve .
```

## ⚠️ Disclaimer

This is an independent educational tool, not an official TNEB / TANGEDCO product. Always confirm your actual bill with the electricity board.

## 🙋 Author

**Barath Raj M** · Class XI student developer, Chennai
[Portfolio](https://barath.pages.dev) · [GitHub](https://github.com/barathraj0812)
