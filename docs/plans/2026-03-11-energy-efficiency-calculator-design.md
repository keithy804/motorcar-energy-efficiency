# Motorcar Energy Efficiency Calculator — Design

## Purpose

A single-page web calculator that compares the running cost of a petrol car vs an electric car on a like-for-like basis. Uses the fact that 1 gallon of petrol contains ~33.7 kWh of energy to derive an MPG-equivalent (MPGe) for electric vehicles alongside a direct cost-per-mile comparison.

## Tech Stack

Single self-contained HTML file. No dependencies, no build tools. Vanilla HTML, CSS, JS. Open in any browser.

## Layout

- **Header:** Page title "Motorcar Energy Efficiency Calculator"
- **Explainer:** Brief paragraph explaining the 33.7 kWh = 1 gallon equivalence
- **Two side-by-side cards** (stack vertically on mobile):
  - **Petrol card:** fuel price per litre input, MPG input, cost-per-mile result
  - **Electric card:** electricity cost per kWh input, kWh/100mi input, cost-per-mile result, MPGe
- **Comparison summary:** below cards, highlights which is cheaper (green) vs more expensive (amber), shows difference as absolute and percentage

## Inputs

| Card     | Input                 | Default | Unit       |
|----------|-----------------------|---------|------------|
| Petrol   | Fuel price per litre  | 1.45    | £/litre    |
| Petrol   | Miles per gallon      | 40      | mpg        |
| Electric | Electricity cost/kWh  | 0.245   | £/kWh      |
| Electric | Energy consumption    | 30      | kWh/100mi  |

## Calculations

All calculations run live on every input change (no submit button).

- **Petrol cost per mile** = (price per litre x 4.546) / mpg
- **Electric cost per mile** = (electricity price x kWh per 100mi) / 100
- **MPGe** = 3370 / kWh per 100mi
- **Comparison** = difference between petrol and electric cost per mile (absolute and percentage)

The constant 4.546 converts litres to imperial gallons. The constant 3370 is 33.7 x 100, converting the per-100-mile consumption to a per-gallon-equivalent figure.

## Outputs

- Each card displays cost per mile formatted to 1 decimal place in pence (e.g. "16.5p/mile")
- Electric card also shows MPGe (e.g. "112.3 MPGe")
- Comparison summary: cheaper option highlighted green, more expensive amber, with "X% cheaper" and "saves Yp per mile"

## Validation

If any input is empty, zero, or negative, that card shows "—" instead of a result. No error messages — just graceful blanks.

## Responsive Design

- CSS grid: two columns on desktop (>768px), single stacked column on mobile
- Fluid scaling between breakpoints
- Touch-friendly inputs (min 44px tap targets)
- Target viewports: mobile (375px), tablet (768px), desktop (1024px+)

## Styling

Minimal, clean CSS. Neutral colour scheme. Green/amber highlights for the comparison result. No CSS framework.

## Currency

£ (GBP) throughout, matching UK context where fuel is priced per litre but distance is measured in MPG (imperial).
