# 🌿 TerraPulse AI — Climate-Adaptive Agronomic Advisory Operating System

> **Agriculture & Climate Resilience Solution**: An AI-powered real-time bridge connecting raw field leaf diagnostics, micro-climate signals, and safe spray weather windows for farmer livelihood and food security.

---

## 🌟 Folder Structure

```
prompt X/
├── public/
│   └── sample-leaves/
│       ├── tomato_late_blight.jpg
│       ├── maize_blight.jpg
│       ├── rice_blight.jpg
│       └── healthy_crop.jpg
├── src/
│   ├── components/
│   │   ├── Header.jsx           # Nav, language selector, GPS detector, dark mode
│   │   ├── ImageScanner.jsx     # AI Leaf scanner, upload, camera simulation & bounding boxes
│   │   ├── WeatherWidget.jsx    # Micro-climate telemetry & Safe-Spray window calculation engine
│   │   ├── AdvisoryCard.jsx     # Prescriptions, Organic vs Chemical switcher, Multilingual Voice, WhatsApp share
│   │   ├── DiseaseRiskRadar.jsx # 7-Day climate spore outbreak risk timeline
│   │   ├── OutbreakMap.jsx      # Community disease radar & neighbor alert broadcaster
│   │   ├── AgronomistChat.jsx   # AI Agronomist Co-Pilot chatbot drawer
│   │   └── ExportModal.jsx      # Printable PDF Field Advisory Card
│   ├── data/
│   │   ├── cropDiseases.js      # Agronomic disease rules, remedies, and safe spray rules
│   │   └── mockWeatherLocations.js # Agricultural hubs weather data & micro-climates
│   ├── App.jsx                  # Main application orchestrator
│   ├── main.jsx                 # Vite React entry point
│   └── index.css                # Glassmorphism design tokens & Tailwind styles
├── package.json                 # Dependencies
├── vite.config.js               # Vite dev server configuration
├── tailwind.config.js           # Agronomic dark/light color palette
├── postcss.config.js            # PostCSS configuration
└── index.html                   # HTML metadata & web app root
```

---

## 🚀 How to Run the Project in VS Code (Step-by-Step)

### Step 1: Open VS Code
1. Launch **Visual Studio Code**.
2. Go to **File** ➔ **Open Folder...**
3. Select the folder: `c:\Users\amrut\OneDrive\Desktop\prompt X`

### Step 2: Open VS Code Integrated Terminal
1. Press `Ctrl + ~` (or go to **Terminal** ➔ **New Terminal** in the top menu).

### Step 3: Install Dependencies
Run the following command in the VS Code terminal:
```bash
npm install
```

### Step 4: Start the Local Development Server
Run:
```bash
npm run dev
```

### Step 5: View the Web Application
Open your web browser and go to:
```
http://localhost:3000
```

---

## ✨ Core Unique Features

1. ⚡ **Safe-Spray Window Engine**: Fuses humidity, wind speed, rain forecast, and pathogen type to calculate safe chemical/organic application windows.
2. 👁️ **AI Leaf Vision Scanner**: Interactive bounding box lesion overlay with severity index (%) calculation and sample presets.
3. 🔊 **Multilingual Voice Advisory**: Text-to-Speech audio player in English, Hindi, Spanish, French, Swahili, and Marathi.
4. 🌿 **Dual Remediation Matrix**: Switch seamlessly between bio-organic remedies and standard chemical treatments with safety gear checklists.
5. 📡 **Community Geo-Radar**: Interactive map showing nearby outbreak reports with a broadcast alert form for neighbor protection.
6. 💬 **Agronomist AI Co-Pilot**: Integrated voice & text AI chatbot for crop troubleshooting.
7. 📄 **WhatsApp & PDF Export**: Instant advisory sharing via WhatsApp or printable PDF field card.
