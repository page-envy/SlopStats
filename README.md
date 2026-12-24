# 🍲 SlopStats

**Chilis, Stews & Soups Nutrition Tracker**

SlopStats is a lightweight, single-file web app for combining recipe ingredients and instantly calculating FDA-style Nutrition Facts and macro breakdowns—**per serving**, for the **whole recipe**, or **by weighed serving (estimate)**. Whether you're making a Sunday beef chili, a hearty stew, or meal-prep soup, everything runs right in your browser with no build step or backend required.

---

## ✨ Features

### 📅 Daily Log & Nutrient Gauges (Default Home View)
- **Dashboard Home Screen:** Opens directly to your **Daily Log & Nutrient Gauges**, with quick access to **Food Lookup**, **Custom Ingredient**, and **+ New Recipe** right in the top pane.
- **Protein, Fiber & Saturated Fat Gauges:** Live semicircular dial gauges track your daily intake against your active **FDA Standard** or **Custom** targets (configurable in **Settings**) with clear status badges:
  - **Protein & Fiber (minimum goals):** `Not enough` → `Getting close` → `Enough!`
  - **Saturated Fat (upper limit):** `Within limit` → `Near limit` → `Too much!`
- **Flexible Daily Logging:** Log servings or weighed portions (`g` / `oz`) of your saved recipes, current draft recipe, or saved custom ingredients by date and meal (`Breakfast`, `Lunch`, `Dinner`, `Snack`), or one-click **+ Log** from your saved recipes card, the Recipe Library, or under any Nutrition Facts label.
- **Day-by-Day Navigation & Backup:** Browse previous days, remove individual entries, or clear a day; all daily logs persist in `localStorage` and are included in JSON **Export / Import**.

### 🔎 Standalone Food Lookup
- Switch to **Food Lookup** in the top navigation bar to search any food across the built-in Local database, Saved Custom Ingredients, USDA FoodData Central, and Open Food Facts and immediately view its full **FDA Nutrition Facts label** and **Macro Breakdown** for any quantity/unit—without adding anything to a recipe.
- Includes optional one-click **Log to Today** and **Add to Recipe** buttons if you decide to use the item, plus inline **Edit** buttons on **Local** and **Custom** ingredients (with persisted local overrides and one-click **Reset to Default** for built-in foods).

### 📚 Recipe Library & Auto-Saved Drafts
- **Save & Organize Recipes:** Store your favorite recipes in `localStorage` with categories (`Chili`, `Stew`, `Soup`, `Meal Prep`, `Other`), optional cooking notes, servings, and optional cooked pot weight.
- **Full Library Management:** Open the **Recipe Library** drawer from the header to search by recipe name, notes, or ingredient, filter by category, load into the editor, update in place, save variations as a copy, duplicate, or delete. You can also delete saved recipes directly from the **Saved Recipes** card on the Daily Log dashboard or while editing a saved recipe in the Recipe Builder.
- **Auto-Saved Working Draft:** Your active recipe and ingredients are automatically saved in `localStorage`, so refreshing the page won't wipe out work in progress.
- **JSON Backup & Transfer:** Export and import both your **saved recipes** and **saved custom ingredients** in a single `.json` file from the Recipe Library drawer.

### 🔍 Multi-Source Food Search
- **Built-in Local Database:** 40+ common whole foods and pantry staples with built-in density weights (`g`, `oz`, `cup`, `tbsp`, `tsp`, `unit`).
- **Saved Custom Ingredients:** Your saved custom ingredients appear directly in `All` and `Local` search results with a **Custom** badge for one-click adding.
- **USDA FoodData Central API:** Search hundreds of thousands of raw ingredients, meats, beans, and branded foods (works out of the box with `DEMO_KEY`, or configure your own free personal key).
- **Open Food Facts API:** Powered by Open Food Facts' modern **Search-a-licious** search endpoint (with automatic fallback) for millions of packaged, canned, and jarred items—no API key required.
- **Expandable Dropdown:** Filter by source (`All`, `Local`, `USDA`, `Open Food Facts`) and expand results up to `75vh`.

### 🏷️ Custom Ingredients & AI Label Scanner
- **Standalone Custom Ingredient Logging:** Click **Custom Ingredient** in the top pane to enter or AI-scan/paste a nutrition label and log a standalone item directly to your Daily Log—without needing to add it to a recipe—with optional saving to **My Custom Ingredients** for one-click reuse.
- **Reusable Saved Custom Ingredients:** Add custom ingredients with full nutrient control and save them to `localStorage` to one-click log, add to recipes, edit in place (including renaming and updating macros/serving size), or remove anytime—from both the top-pane **Custom Ingredient** modal and the Recipe Builder.
- **Nutrition Facts Label Scanner:** Upload a photo, drag & drop, snap a picture, or **paste directly from your clipboard** (`⌘V` / `Ctrl+V` or the **Paste Image** button).
- **Expandable Label Preview:** Click the thumbnail or **View full image** to inspect the label full-size while entering or verifying nutrition values.
- **Gemini Vision Auto-Fill:** When a Gemini API key is configured in Settings, the scanner compresses oversized screenshots, reads every row of the FDA label, and automatically falls back across available Gemini Flash models with timeout and cancel support.

### ⚖️ Unit Conversions (Exact + AI Culinary Weights)
- Convert any added ingredient (database or custom) directly from the ingredient list via the **`⇄`** convert button.
- **Mass Units:** `g`, `oz`, `lb`, `kg`
- **Volume Units:** `cup`, `tbsp`, `tsp`, `fl oz`, `ml`, `L`
- **Exact Math:** Instant deterministic conversion for Mass ↔ Mass and Volume ↔ Volume.
- **AI Culinary Weight Lookup:** For Volume ↔ Mass or piece/serving conversions (e.g., *1 cup shredded cheddar → grams* or *1 tbsp olive oil → grams*), SlopStats uses built-in local food densities or consults Gemini AI for typical culinary weights—caching results in `localStorage` for instant reuse and scaling custom ingredient nutrition cleanly.

### 📊 Nutrition Facts & Weighed Serving Estimates
- **FDA-Style Nutrition Facts Label:** Displays % Daily Values for Calories, Total Fat, **Saturated Fat**, ***Trans* Fat**, **Cholesterol**, Sodium, Total Carbohydrates, Dietary Fiber, Total Sugars, and Protein—with a toggle between **FDA Standard** (`20g` Sat Fat / `28g` Fiber / `50g` Protein) and **Custom DV Targets** (defaults to `15g` Sat Fat / `40g` Fiber / `100g` Protein, editable in **Settings**).
- **Three View Modes:**
  - **Per Serving** — divides total nutrition by the number of servings.
  - **Whole Recipe** — shows totals for the entire pot.
  - **By Weight (Estimate)** — enter your weighed bowl (`g` or `oz`) and optionally your finished **Cooked Pot Weight** (to account for moisture loss while simmering) to calculate clearly labeled **estimated** nutrition facts for your exact portion.
- **Interactive Macro Breakdown:** Live SVG donut chart and horizontal progress bars showing caloric percentages for **Protein**, **Carbs**, and **Fat**.
- **Ingredient Visibility Toggle (What-If Testing):** Click the **eye icon** on any ingredient row to temporarily hide/exclude it from nutrition facts and weight totals—great for seeing how a single ingredient impacts your final outcome, with a one-click **Show All** button to restore hidden items.

### 🌙 Modern Responsive UI
- Dark mode by default with a Dark/Light theme toggle (persisted in `localStorage`).
- Mobile-friendly layout with home-screen web app icon and metadata.
- Clean blank startup canvas ready for your own recipes.

---

## 🚀 Getting Started

SlopStats is a single, self-contained HTML file with no build step, bundler, or backend required.

### Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

### Deploy on GitHub Pages
1. Push `index.html` to a **public** GitHub repository (no personal API keys are stored in the file).
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and `/ (root)`, then click **Save**.
4. Wait 1–2 minutes for GitHub Pages to publish your site (`https://<your-username>.github.io/<repo-name>/`).

---

## 🔑 API Configuration (Privacy-Safe)

Click the **Settings (Gear Icon)** in the top-right header to configure optional API keys. All keys are stored privately in your browser's **`localStorage`** and never committed to GitHub.

### Gemini API Key (AI Label Scanner & AI Unit Conversions)
- Grab a free key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and paste it under **Gemini API Key** in Settings.
- Powers automatic Nutrition Facts label scanning and AI culinary weight estimates for volume ↔ mass conversions.
- Without a key, all other features still work (pasted/uploaded label images still display in an expandable preview for manual entry, and same-dimension / built-in density unit conversions still work offline).

### USDA FoodData Central (Optional)
- Defaults to USDA's **`DEMO_KEY`**, which works immediately with lower hourly rate limits.
- For higher limits, get a free personal key at [fdc.nal.usda.gov/api-key-signup](https://fdc.nal.usda.gov/api-key-signup.html) and paste it under **USDA FoodData Central API Key** in Settings.

### Open Food Facts
- Completely free and open-source—no API key required.

---

## 💾 Data Storage & Privacy

All user data stays locally in your browser's `localStorage` (no account or external database required):
- `slopstats-recipe-library` — saved recipes
- `slopstats-custom-ingredients` — saved reusable custom ingredients
- `slopstats-local-food-overrides` — custom edits to built-in local foods
- `slopstats-current-draft` — auto-saved active recipe editor state
- `slopstats-ai-unit-weights` — cached AI culinary weight conversions
- `slopstats-usda-api-key` / `slopstats-gemini-api-key` — your personal API keys
- `slopstats-daily-log` — daily food log entries by date
- `slopstats-dv-mode` / `slopstats-custom-dv-targets` — % Daily Value mode and custom Sat Fat, Fiber, and Protein targets
- `slopstats-theme` — Dark/Light mode preference

Use **Recipe Library → Export / Import** anytime to back up or transfer your recipes and custom ingredients between browsers or devices.

---

## 🛠️ Built With

- **HTML5 & Vanilla JavaScript** (Single-file architecture)
- **Tailwind CSS** (CDN with class-based dark mode)
- **Lucide Icons**
- **Google Gemini API** (Label Scanner & Culinary Unit Conversions)
- **USDA FoodData Central API**
- **Open Food Facts API** (Search-a-licious)

---

## 📄 License

This project is open source and free to use, modify, and share. Enjoy tracking your Slop!
