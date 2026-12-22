# 🍲 SlopStats

**Chilis, Stews & Soups Nutrition Tracker**

SlopStats is a lightweight, single-file web app that lets you combine recipe ingredients and instantly calculate accurate nutrition facts per serving or for the whole recipe. Whether you're throwing together a Sunday beef chili, a hearty stew, or a quick soup, SlopStats gives you an FDA-style Nutrition Facts label and macro breakdown in real time.

---

## ✨ Features

- **Multi-Source Food Search**
  - **Built-in Local Database:** 40+ common whole foods and pantry staples with smart unit conversions (`g`, `oz`, `cup`, `tbsp`, `tsp`, `unit`).
  - **USDA FoodData Central API:** Search hundreds of thousands of raw ingredients, meats, beans, and spices (configurable via your own free API key).
  - **Open Food Facts API:** Search millions of packaged, canned, and jarred grocery items (no API key required).
  - **Roomy, Expandable Results:** Filter by source (`All`, `Local`, `USDA`, `OFF`) and expand the scrollable results list up to `75vh` for easy browsing.
- **Custom Ingredients & Label Scanner**
  - Manually add custom ingredients with full nutrient control.
  - Built-in **Nutrition Facts Label Scanner** interface (upload, drag & drop, or snap a photo) to auto-fill nutrition fields when connected to a Gemini Vision API key/backend.
- **Complete Nutrition Facts Tracking**
  - Classic **FDA-style Nutrition Facts label** with % Daily Values based on a 2,000-calorie diet.
  - Tracks Calories, Total Fat, **Saturated Fat**, ***Trans* Fat**, **Cholesterol**, Sodium, Total Carbohydrates, Dietary Fiber, Total Sugars, and Protein.
  - Toggle seamlessly between **Per Serving** and **Whole Recipe** views.
- **Interactive Macro Breakdown**
  - Live SVG donut chart and horizontal progress bars showing caloric percentages for **Protein**, **Carbs**, and **Fat**.
- **Modern Dark Mode UI**
  - Defaults to a sleek dark theme with a header toggle to switch between Dark and Light mode (persisted in `localStorage`).
- **Inline Editing & Sample Recipes**
  - Edit ingredient quantities directly in the recipe list and watch all stats update live.
  - One-click sample recipes in the header to test the app immediately.

---

## 🚀 Getting Started

SlopStats is a completely self-contained HTML file with no build step, bundler, or backend required.

### Run Locally
1. Download `index.html` from this repository.
2. Double-click `index.html` to open it in any modern web browser.

### Deploy on GitHub Pages
1. Upload `index.html` to a **public** GitHub repository (make sure no personal API keys are hardcoded in the file).
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and `/ (root)`, then click **Save**.
4. Wait 1–2 minutes for GitHub to publish your live URL (`https://<your-username>.github.io/<repo-name>/`).

---

## 🔑 API Configuration (Privacy-Safe)

### USDA FoodData Central (Optional)
- By default, the app uses USDA's built-in **`DEMO_KEY`**, which works out of the box with lower hourly rate limits.
- For higher limits, grab a free personal key at [fdc.nal.usda.gov/api-key-signup](https://fdc.nal.usda.gov/api-key-signup.html).
- Click the **Settings (Gear Icon)** in the top-right header of SlopStats and paste your key there. It is stored privately in your browser's **`localStorage`** and never committed to GitHub.

### Open Food Facts
- Completely free and open-source—no API key required.

### Nutrition Facts Label Scanner Note
- The AI label scanner uses the Gemini Vision API (`gemini-3-flash-preview`). Because static sites like GitHub Pages cannot safely store private API keys in frontend code, the scanner requires wiring up your own backend proxy or API key if you want to enable it on a public deployment. All other features work immediately out of the box.

---

## 🛠️ Built With

- **HTML5 & Vanilla JavaScript** (Single-file architecture)
- **Tailwind CSS** (CDN with dark mode class strategy)
- **Lucide Icons**
- **USDA FoodData Central API**
- **Open Food Facts API**

---

## 📄 License

This project is open source and free to use, modify, and share. Enjoy tracking your Slop!
