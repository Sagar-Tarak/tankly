# Tankly — UI/UX Design Specification

## 1. Product & User Context

**Tankly** is a mobile-first vehicle fuel, mileage, maintenance, and analytics app for everyday car and motorcycle owners.

- **Primary Use Case (At the Fuel Pump)**: A user has just refueled and wants to log odometer, quantity, and cost in **under 10 seconds** with one hand, then immediately see their updated mileage.
- **Secondary Use Case (Review & Planning)**: Checking fuel spend trends, comparing mileage over time, and seeing upcoming maintenance or fuel-up reminders.

### Core UX Principles
1. **Speed First**: Quick-add CTAs (`+ Log Fuel`, `+ Log Service`) are always 1 tap away from the Dashboard and respective tabs.
2. **Scannable Numbers**: Use tabular numerals (`tabular-nums`) for all odometer readings, mileage, prices, and chart axes.
3. **Proactive Clarity**: Never make the user hunt for alerts—due maintenance or approaching odometer reminders surface directly on the Dashboard.
4. **Light & Dark Parity**: Designed for both bright outdoor sunlight (at the pump) and dark mode.

---

## 2. Visual Design System

### Color Palette (Light & Dark Mode)

| Token | Light Mode | Dark Mode | Usage |
| :--- | :--- | :--- | :--- |
| `bg-canvas` | `#F8FAFC` | `#09090B` | Main screen background |
| `bg-surface` | `#FFFFFF` | `#18181B` | Cards, list items, bottom sheets |
| `bg-surface-subtle` | `#F1F5F9` | `#27272A` | Input backgrounds, pills, dividers |
| `text-primary` | `#0F172A` | `#FAFAFA` | Headings, primary values, body |
| `text-muted` | `#64748B` | `#A1A1AA` | Labels, units, timestamps |
| `brand-primary` | `#059669` | `#10B981` | Primary CTAs, active tabs, fuel chart |
| `brand-tint` | `#D1FAE5` | `#064E3B` | Active vehicle pill, subtle highlights |
| `status-success` | `#16A34A` | `#22C55E` | Above-average mileage badge |
| `status-warning` | `#D97706` | `#F59E0B` | Approaching maintenance / low fuel |
| `status-danger` | `#DC2626` | `#EF4444` | Overdue maintenance, validation errors |
| `chart-maintenance` | `#6366F1` | `#818CF8` | Maintenance bar in spend charts |

### Typography Scale
- **Hero KPI**: `28–32px`, Bold (`700`), `tabular-nums` (e.g., `15.4 km/L`).
- **Screen Title**: `22–24px`, Bold (`700`).
- **Section / Card Title**: `16–18px`, SemiBold (`600`).
- **Body / List Row**: `15px`, Regular (`400`) / Medium (`500`).
- **Caption / Unit / Badge**: `12–13px`, Medium (`500`).

### Layout, Spacing & Radius
- **Screen Padding**: `16px` horizontal (`px-4`), `16px` gap between sections.
- **Cards**: `16px` internal padding, `16px` border radius (`rounded-2xl`), `1px` subtle border in light mode (`#E2E8F0`) / dark mode (`#27272A`).
- **Buttons & Inputs**: Minimum `48px` touch height, `12px` border radius (`rounded-xl`).
- **Bottom Tab Bar**: 4 tabs (`Dashboard`, `Fuel`, `Analytics`, `Maintenance`) with clear icons + labels.

---

## 3. Navigation & Screen Flow

```mermaid
flowchart TD
    Auth["Login / Register"] -->|"Authenticated"| Tabs["Bottom Tabs"]
    Tabs --> Dash["1. Dashboard"]
    Tabs --> Fuel["2. Fuel Logs"]
    Tabs --> Analytics["3. Analytics"]
    Tabs --> Maint["4. Maintenance & Reminders"]

    Dash -->|"Tap Vehicle Pill"| Vehicles["Vehicles List & Detail"]
    Dash -->|"Tap Gear Icon"| Settings["Settings & Units"]
    Dash -->|"+ Log Fuel"| ModalFuel["Modal: Log Fuel"]
    Fuel -->|"+ Log Fuel"| ModalFuel
    Dash -->|"+ Log Service"| ModalMaint["Modal: Log Service"]
    Maint -->|"+ Log Service"| ModalMaint
    Maint -->|"+ Add Reminder"| ModalRem["Modal: Add Reminder"]
```

---

## 4. Screen-by-Screen UI/UX Blueprint

### A. Auth (`Login` & `Register`)
- **Layout**: Clean centered brand header (Tankly logo + tagline), Email & Password inputs, primary CTA (`Sign In` / `Create Account`), inline field validation errors, and link to switch between Login/Register.

### B. Dashboard (`(tabs)/index`)
- **Top Bar**: Active Vehicle Switcher Pill (e.g., `Honda City ▾`) on the left; Notification Bell (with red dot if reminders are due) + Settings gear on the right.
- **Alert Banner (Conditional)**: Appears when a reminder is approaching or overdue (amber/red banner with `View` / `Mark Done` quick action).
- **2x2 KPI Grid**:
  1. **Current Mileage** (with delta badge vs. average, e.g., `▲ +0.5`)
  2. **Average Mileage**
  3. **Est. Range** (based on tank capacity & avg mileage)
  4. **Current Odometer**
- **Quick Actions Row**: Two prominent `48px+` buttons: **+ Log Fuel** (primary emerald) and **+ Log Service** (secondary).
- **Recent Activity**: Last 3 combined fuel/service entries with tap-to-view/edit.

### C. Fuel Tab (`(tabs)/fuel`)
- **Top Summary Strip**: Total fills, avg mileage, avg price/unit for the selected vehicle.
- **Chronological List**: Each card shows:
  - Date & Station name (optional)
  - Odometer reading (`15,640 km`)
  - Quantity & Total Cost (`28.5 L • ₹2,921`)
  - **Computed Mileage Pill** on the right (`15.4 km/L`, green if >= average, amber if below, `First Fill` if initial log).
- **Primary Action**: Floating `+` button or header `+ Log Fuel`.

### D. Analytics Tab (`(tabs)/analytics`)
- **Time-Range Selector**: Segmented pills (`1M`, `3M`, `6M`, `1Y`, `ALL`).
- **Summary KPI Row**: Total Spend, Avg Cost/km, Total Distance, Best Mileage.
- **Chart 1 — Mileage Trend (Line Chart)**: X-axis = date/fills, Y-axis = `km/L` (or `mi/gal`), dashed horizontal reference line for Average Mileage.
- **Chart 2 — Monthly Spend (Grouped/Stacked Bar Chart)**: Fuel spend (emerald) vs. Maintenance spend (indigo) per month.

### E. Maintenance & Reminders Tab (`(tabs)/maintenance`)
- **Section 1 — Upcoming & Due Reminders**: Cards with status pill (`Due Now`, `In 320 km`, `In 4 days`), title, and quick `Done` / `Edit` actions + `+ Add Reminder` button.
- **Section 2 — Service History**: Horizontal category filter chips (`All`, `Oil`, `Tires`, `Brakes`, `Insurance`, `Other`) above chronological maintenance cards (category icon, title, date, odometer, cost, next-due note).

### F. Quick-Add Modals (`Log Fuel`, `Log Service`, `Add Reminder`)
- **Log Fuel Modal UX**:
  - Show **Last Odometer** helper hint right below the Odometer input (e.g., `Last: 15,200 km`) so the user doesn't have to remember it.
  - Auto-calculate **Total Cost** when Quantity + Price/Unit are entered (and vice versa if Total Cost + Quantity are entered).
  - Numeric keypad by default for Odometer, Quantity, and Cost fields.
  - Station & Notes collapsed or optional at the bottom to keep the form fast.
- **Log Service Modal**: Category picker chips, Title, Odometer (with last reading hint), Cost, optional `Next Due Date` & `Next Due Odometer` (with option to auto-create a reminder).

### G. Vehicles & Settings
- **Vehicles**: List of vehicles with active checkmark, fuel type badge, current odometer; tap to edit or set active; `+ Add Vehicle` button.
- **Settings**: Profile name, Unit Preferences (`km`/`mi`, `L`/`gal`, Currency), Notification permissions/toggle, Sign Out.

---

## 5. Required States & Edge Cases to Design
- **Empty States**:
  - No vehicles yet -> Onboarding card (`Add your first vehicle`).
  - First fuel log -> Explain `Mileage will be calculated on your second fill-up`.
  - No analytics data yet -> Friendly placeholder prompting at least 2 fuel logs.
- **Loading & Error States**: Skeleton placeholders for Dashboard/Charts, inline form errors for invalid odometer (`must be greater than previous log`), and offline/network retry banner.
