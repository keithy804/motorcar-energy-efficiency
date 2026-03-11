# Motorcar Energy Efficiency Calculator — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single-page web calculator comparing petrol vs electric car running costs per mile, with MPGe conversion.

**Architecture:** Single `index.html` file containing all HTML, CSS, and JS inline. Two-card layout (petrol / electric) with live calculations on input change. Responsive CSS grid that stacks on mobile.

**Tech Stack:** Vanilla HTML5, CSS3 (grid, custom properties), vanilla JavaScript (no dependencies)

---

### Task 1: HTML Structure & Semantic Markup

**Files:**
- Create: `index.html`

**Step 1: Create the HTML skeleton**

Write `index.html` with:
- DOCTYPE, html lang="en", head with meta charset, viewport meta, title
- A `<main>` container with:
  - `<h1>` — "Motorcar Energy Efficiency Calculator"
  - `<p class="explainer">` — brief explanation of the 33.7 kWh = 1 gallon equivalence
  - `<div class="cards">` containing two `<section>` elements:
    - Petrol card (`class="card card--petrol"`): h2 "Petrol", two labelled number inputs (fuel price per litre, default 1.45; MPG, default 40), a results `<div class="card__results">` with a `<span id="petrol-cost">—</span>`
    - Electric card (`class="card card--electric"`): h2 "Electric", two labelled number inputs (electricity cost per kWh, default 0.245; kWh per 100 miles, default 30), a results div with `<span id="electric-cost">—</span>` and `<span id="mpge">—</span>`
  - `<div class="comparison" id="comparison">` — empty, will be populated by JS

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Motorcar Energy Efficiency Calculator</title>
  <style>
    /* CSS goes here in Task 2 */
  </style>
</head>
<body>
  <main class="container">
    <h1>Motorcar Energy Efficiency Calculator</h1>
    <p class="explainer">
      A gallon of petrol contains about 33.7 kWh of energy. This calculator uses that
      equivalence to compare the real running cost of petrol and electric cars side by side.
    </p>

    <div class="cards">
      <section class="card card--petrol">
        <h2>Petrol</h2>
        <label>
          Fuel price
          <div class="input-group">
            <span class="input-prefix">£</span>
            <input type="number" id="fuel-price" value="1.45" min="0" step="0.01">
            <span class="input-suffix">per litre</span>
          </div>
        </label>
        <label>
          Fuel economy
          <div class="input-group">
            <input type="number" id="mpg" value="40" min="0" step="1">
            <span class="input-suffix">mpg</span>
          </div>
        </label>
        <div class="card__results">
          <div class="result">
            <span class="result__label">Cost per mile</span>
            <span class="result__value" id="petrol-cost">—</span>
          </div>
        </div>
      </section>

      <section class="card card--electric">
        <h2>Electric</h2>
        <label>
          Electricity price
          <div class="input-group">
            <span class="input-prefix">£</span>
            <input type="number" id="elec-price" value="0.245" min="0" step="0.001">
            <span class="input-suffix">per kWh</span>
          </div>
        </label>
        <label>
          Energy consumption
          <div class="input-group">
            <input type="number" id="kwh-per-100" value="30" min="0" step="0.1">
            <span class="input-suffix">kWh / 100 mi</span>
          </div>
        </label>
        <div class="card__results">
          <div class="result">
            <span class="result__label">Cost per mile</span>
            <span class="result__value" id="electric-cost">—</span>
          </div>
          <div class="result">
            <span class="result__label">MPGe</span>
            <span class="result__value" id="mpge">—</span>
          </div>
        </div>
      </section>
    </div>

    <div class="comparison" id="comparison"></div>
  </main>
  <script>
    // JS goes here in Task 3
  </script>
</body>
</html>
```

**Step 2: Verify in browser**

Open `index.html` in a browser. Confirm:
- Title and explainer text visible
- Two cards with labelled inputs and default values
- Results show "—"
- Comparison section is empty

**Step 3: Commit**

```bash
git init
git add index.html
git commit -m "feat: add HTML structure for energy efficiency calculator"
```

---

### Task 2: CSS Styling & Responsive Layout

**Files:**
- Modify: `index.html` (the `<style>` block)

**Step 1: Write the CSS**

Add the following CSS inside the `<style>` tag. Key points:
- CSS custom properties for colours (neutral background, green for cheaper, amber for more expensive)
- `.container` max-width 900px, centered
- `.cards` uses CSS grid: `grid-template-columns: 1fr 1fr` on desktop
- Media query at 768px switches to single column
- `.card` has padding, border-radius, subtle box-shadow
- `.card--petrol` has a subtle left border accent (slate blue)
- `.card--electric` has a subtle left border accent (teal)
- `.input-group` is a flex row with prefix/suffix styled as attached labels
- `input[type="number"]` has min-height 44px for touch targets, removes spin buttons for cleaner look
- `.card__results` has a top border separator, padding-top
- `.result__value` is large, bold text
- `.comparison` has padding, border-radius, centred text, bold

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --color-bg: #f5f5f5;
  --color-card: #ffffff;
  --color-text: #1a1a1a;
  --color-muted: #666;
  --color-green: #16a34a;
  --color-green-bg: #f0fdf4;
  --color-amber: #d97706;
  --color-amber-bg: #fffbeb;
  --color-petrol: #475569;
  --color-electric: #0d9488;
  --color-border: #e2e8f0;
  --radius: 12px;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background: var(--color-bg);
  color: var(--color-text);
  line-height: 1.6;
  padding: 2rem 1rem;
}

.container {
  max-width: 900px;
  margin: 0 auto;
}

h1 {
  font-size: 1.75rem;
  margin-bottom: 0.5rem;
}

.explainer {
  color: var(--color-muted);
  margin-bottom: 2rem;
  max-width: 640px;
}

.cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.card {
  background: var(--color-card);
  border-radius: var(--radius);
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  border-left: 4px solid var(--color-border);
}

.card--petrol { border-left-color: var(--color-petrol); }
.card--electric { border-left-color: var(--color-electric); }

.card h2 {
  font-size: 1.125rem;
  margin-bottom: 1.25rem;
}

label {
  display: block;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--color-muted);
  margin-bottom: 1rem;
}

.input-group {
  display: flex;
  align-items: center;
  margin-top: 0.375rem;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  overflow: hidden;
  background: var(--color-card);
}

.input-prefix, .input-suffix {
  padding: 0 0.75rem;
  font-size: 0.875rem;
  color: var(--color-muted);
  white-space: nowrap;
}

.input-prefix {
  background: var(--color-bg);
  border-right: 1px solid var(--color-border);
  align-self: stretch;
  display: flex;
  align-items: center;
}

.input-suffix {
  background: var(--color-bg);
  border-left: 1px solid var(--color-border);
  align-self: stretch;
  display: flex;
  align-items: center;
}

input[type="number"] {
  flex: 1;
  border: none;
  padding: 0.625rem 0.75rem;
  font-size: 1rem;
  min-height: 44px;
  outline: none;
  width: 100%;
  background: transparent;
}

input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

input[type="number"] { -moz-appearance: textfield; }

.card__results {
  border-top: 1px solid var(--color-border);
  margin-top: 1.25rem;
  padding-top: 1.25rem;
}

.result {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 0.5rem;
}

.result:last-child { margin-bottom: 0; }

.result__label {
  font-size: 0.875rem;
  color: var(--color-muted);
}

.result__value {
  font-size: 1.5rem;
  font-weight: 700;
}

.comparison {
  background: var(--color-card);
  border-radius: var(--radius);
  padding: 1.25rem;
  text-align: center;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  font-weight: 600;
  font-size: 1.125rem;
  display: none;
}

.comparison--show { display: block; }
.comparison--green { background: var(--color-green-bg); color: var(--color-green); }
.comparison--amber { background: var(--color-amber-bg); color: var(--color-amber); }

@media (max-width: 768px) {
  .cards {
    grid-template-columns: 1fr;
  }

  h1 {
    font-size: 1.375rem;
  }

  body {
    padding: 1.5rem 1rem;
  }
}
```

**Step 2: Verify in browser**

- Desktop (>768px): two cards side by side, styled with left border accents
- Resize to <768px: cards stack vertically
- Inputs have prefix/suffix labels and are at least 44px tall
- Results area has separator line, large bold text for values

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add responsive CSS styling with card layout"
```

---

### Task 3: JavaScript Calculations & Live Updates

**Files:**
- Modify: `index.html` (the `<script>` block)

**Step 1: Write the calculation logic**

Add the following JS inside the `<script>` tag:

```javascript
(function () {
  const LITRES_PER_IMPERIAL_GALLON = 4.546;
  const KWH_PER_GALLON = 33.7;

  const fuelPriceEl = document.getElementById('fuel-price');
  const mpgEl = document.getElementById('mpg');
  const elecPriceEl = document.getElementById('elec-price');
  const kwhPer100El = document.getElementById('kwh-per-100');
  const petrolCostEl = document.getElementById('petrol-cost');
  const electricCostEl = document.getElementById('electric-cost');
  const mpgeEl = document.getElementById('mpge');
  const comparisonEl = document.getElementById('comparison');

  function getVal(el) {
    const v = parseFloat(el.value);
    return (isNaN(v) || v <= 0) ? null : v;
  }

  function formatPence(costPerMile) {
    const pence = costPerMile * 100;
    return pence.toFixed(1) + 'p/mi';
  }

  function calculate() {
    const fuelPrice = getVal(fuelPriceEl);
    const mpg = getVal(mpgEl);
    const elecPrice = getVal(elecPriceEl);
    const kwhPer100 = getVal(kwhPer100El);

    let petrolCpm = null;
    let electricCpm = null;

    // Petrol: (price per litre * 4.546) / mpg
    if (fuelPrice !== null && mpg !== null) {
      petrolCpm = (fuelPrice * LITRES_PER_IMPERIAL_GALLON) / mpg;
      petrolCostEl.textContent = formatPence(petrolCpm);
    } else {
      petrolCostEl.textContent = '—';
    }

    // Electric: (price per kWh * kWh per 100mi) / 100
    if (elecPrice !== null && kwhPer100 !== null) {
      electricCpm = (elecPrice * kwhPer100) / 100;
      electricCostEl.textContent = formatPence(electricCpm);

      // MPGe: 3370 / kWh per 100mi  (i.e. 33.7 * 100 / kwhPer100)
      const mpge = (KWH_PER_GALLON * 100) / kwhPer100;
      mpgeEl.textContent = mpge.toFixed(1) + ' MPGe';
    } else {
      electricCostEl.textContent = '—';
      mpgeEl.textContent = '—';
    }

    // Comparison
    if (petrolCpm !== null && electricCpm !== null) {
      const diff = Math.abs(petrolCpm - electricCpm) * 100; // pence
      const cheaperLabel = petrolCpm < electricCpm ? 'Petrol' : 'Electric';
      const expensiveVal = Math.max(petrolCpm, electricCpm);
      const pctSaving = ((Math.abs(petrolCpm - electricCpm)) / expensiveVal * 100).toFixed(0);

      comparisonEl.textContent = cheaperLabel + ' is cheaper by ' + diff.toFixed(1) + 'p/mi (' + pctSaving + '% saving)';
      comparisonEl.className = 'comparison comparison--show ' +
        (petrolCpm < electricCpm ? 'comparison--amber' : 'comparison--green');
    } else {
      comparisonEl.className = 'comparison';
      comparisonEl.textContent = '';
    }
  }

  [fuelPriceEl, mpgEl, elecPriceEl, kwhPer100El].forEach(function (el) {
    el.addEventListener('input', calculate);
  });

  calculate();
})();
```

**Step 2: Verify in browser**

Test with defaults (1.45 £/L, 40 mpg, £0.245/kWh, 30 kWh/100mi):
- Petrol cost: (1.45 * 4.546) / 40 = 6.5917 / 40 = 0.1648 => **16.5p/mi**
- Electric cost: (0.245 * 30) / 100 = 0.0735 => **7.4p/mi**
- MPGe: 3370 / 30 = **112.3 MPGe**
- Comparison: Electric is cheaper by 9.1p/mi (55% saving), green background

Test validation:
- Clear the fuel price field: petrol card shows "—", comparison hides
- Enter 0 for MPG: petrol card shows "—"
- Restore defaults: results recalculate

Test responsive:
- Resize to <768px: cards stack, inputs remain usable

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add live calculation logic with validation and comparison"
```

---

### Task 4: Final Polish & Verification

**Files:**
- Modify: `index.html` (minor tweaks only if needed)

**Step 1: Cross-browser check**

Open in Safari and Chrome (or Firefox). Confirm layout and calculations work in both.

**Step 2: Accessibility check**

- Verify all inputs have associated labels
- Tab through the form — all inputs reachable
- Screen reader: labels read correctly

**Step 3: Final commit**

If any tweaks were needed:
```bash
git add index.html
git commit -m "fix: polish and accessibility improvements"
```
