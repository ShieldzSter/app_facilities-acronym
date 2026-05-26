# 📋 Facilities Team Safety Program — Acronym Cheat Sheet

A fully self-contained, interactive web app providing a searchable, filterable quick-reference guide for all facilities safety acronyms. No frameworks, no dependencies, no build step required — just one HTML file.

## 🚀 Live Demo (GitHub Pages)

> Once deployed, your live URL will be:
> `https://<your-username>.github.io/facilities-acronym-cheat-sheet/`

---

## 📦 What's Included

```
facilities-acronym-cheat-sheet/
├── index.html       # The complete self-contained app (HTML + CSS + JS)
├── .nojekyll        # Tells GitHub Pages to skip Jekyll processing
└── README.md        # This file
```

---

## 🛠️ How to Deploy on GitHub Pages

### Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **"+"** icon → **"New repository"**
3. Name it: `facilities-acronym-cheat-sheet`
4. Set visibility to **Public** (required for free GitHub Pages)
5. Click **"Create repository"**

### Step 2 — Upload the Files

**Option A — Upload via the GitHub website (easiest):**
1. On your new repository page, click **"uploading an existing file"**
2. Drag and drop all three files (`index.html`, `.nojekyll`, `README.md`) into the upload area
3. Scroll down, add a commit message like `Initial release`, click **"Commit changes"**

**Option B — Using Git on your computer:**
```bash
git clone https://github.com/<your-username>/facilities-acronym-cheat-sheet.git
cd facilities-acronym-cheat-sheet
# Copy the three files into this folder, then:
git add .
git commit -m "Initial release"
git push origin main
```

### Step 3 — Enable GitHub Pages

1. In your repository, click **"Settings"** (top navigation)
2. Scroll down to the **"Pages"** section in the left sidebar
3. Under **"Branch"**, select `main` and folder `/ (root)`
4. Click **"Save"**
5. Wait ~60 seconds, then visit your live URL:
   `https://<your-username>.github.io/facilities-acronym-cheat-sheet/`

---

## 📱 Mobile Access Features

| Feature | How to Use |
|---|---|
| **QR Code** | Expand "📲 Mobile Access" panel — scan to open on any phone |
| **Copy Link** | Gold "📋 Copy Link" button in the header — paste into Teams, email, or SMS |
| **Add to Home Screen** | iPhone: Share → Add to Home Screen · Android: Menu ⋮ → Add to Home Screen |
| **Print / PDF** | Click "🖨️ Print / Export" for a clean 3-column printable layout |

---

## ✏️ How to Update Acronyms

All acronym data is embedded in `index.html`. To add, edit, or remove an acronym:

1. Open `index.html` in any text editor (Notepad, VS Code, etc.)
2. Find the `const acronyms = [` array near the top of the `<script>` section
3. Each entry follows this format:
```js
{
  acronym: "TRIR",
  full: "Total Recordable Incident Rate",
  explanation: "Measures recordable injuries per 100 FTE workers. Formula: (Cases × 200,000) ÷ Hours Worked.",
  category: "Safety Metrics"
}
```
4. Add, edit, or delete entries as needed
5. Save the file and re-upload to GitHub — the page updates automatically

---

## 📂 Categories

| Category | Color | Description |
|---|---|---|
| Regulatory & Standards | Navy | OSHA, CFR, NIOSH, BLS, NFPA, ANSI, ASSP, ILO, AHJ, VPP |
| Safety Metrics | Red | TRIR, DART, SOII, KPI, FTE, ROI, LTIR |
| Hazard & Chemical Safety | Orange | PPE, GHS, SDS, MSDS, HazCom, LOTO, MSD, HAZ-MAT |
| Emergency & Medical | Green | AED, CPR, EAP, ERT, HAZWOPER |
| Training & Records | Purple | JHA, JSA, RCA, LMS, OSHA 300, OSHA 301, SOP, RACI |
| Facilities Operations | Blue | FM, HVAC, CMMS, PM, WO, AHU, IAQ |

---

## 📄 License & Attribution

Prepared by the **Facilities Safety Program Office**  
Effective: June 1, 2026 | Rev. 1.0  
For internal use and distribution — all personnel.
