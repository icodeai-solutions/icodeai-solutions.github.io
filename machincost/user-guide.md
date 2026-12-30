# MachinCost Pro — Customer Onboarding & Shop-Floor User Guide

**Version:** v1.1 (Zero-Subscription Edition)
**Publisher:** iCodeAI Solutions (`solutions.icodeai@gmail.com`)
**Support Policy:** Async email/WhatsApp replies within **24 hours (evenings IST & weekends)**.

---

## 1. Getting Started (5 Minutes on Android or Laptop)

MachinCost Pro runs completely inside your web browser—no app store install, no monthly subscription, and no external server holding your customer or pricing data.

1. **Open the app:** Open `https://icodeai-solutions.github.io/machincost/app.html` (or the offline `machincost-mvp.html` file) in Chrome on Android or Edge/Chrome on your laptop.
2. **Pin to Android Home Screen (optional):** Open the menu (`⋮`) → **Add to Home screen** so it behaves like a dedicated shop app.
3. **Configure Shop Settings:** Go to **Shop Settings** and enter your:
   - Business Name, Address, Phone, Email
   - **GSTIN** & **2-Digit State Code** (e.g., `27` for Maharashtra, `29` for Karnataka, `24` for Gujarat)
   - Bank details & UPI ID for invoice footers
   - Click **Save Settings**.
4. **Keep or clear DEMO data:** The app starts pre-loaded with clearly marked Pune sample data (*Sahyadri Precision Machining Works*). Explore a quote first, then delete sample rows or click **Clear/Reset** as you begin live work.

---

## 2. Setting Up Materials & Machine Hour Rates

Before quoting real parts, update **Materials & Parts**:
- **Raw Material Density (`g/cm³`):** Common values — Mild Steel / EN8 / EN24 (`7.85`), Stainless Steel 304/316 (`7.93–8.00`), Cast Iron (`7.20`), Aluminium 6061 (`2.70`), Brass (`8.50`).
- **Rate per kg (`₹/kg`):** Enter your current supplier purchase rate and typical scrap resale rate (`₹/kg`).
- **Machine Hour Rates (`₹/hr`):** Include electricity, spindle depreciation, coolants/inserts, and operator labour (either bundled or separately in the `Labour ₹/hr` box).

---

## 3. Creating Accurate Quotations (Own Material vs. Job-Work)

1. Open **Quote Calculator** (shortcut: press `N` when not typing).
2. Select the Customer, enter Part Name, Quantity, and Buyer GST State Code.
3. Choose Material Mode:
   - **Own Material:** Computes gross weight (Round Bar with saw **kerf** allowance, Rectangular Block, or Direct Weight), subtracts **scrap recovery credit**, and adds net material cost.
   - **Job-Work Mode (Customer-Supplied Material):** Sets material cost and scrap credit to **₹0**, charging strictly for machining, setup, labour, outside processes, rejection allowance, overhead, and margin.
4. Add Operations (e.g., *CNC Turning*, *VMC 3-Axis*, *Grinding*), specifying **Setup (min)** (amortized across the batch quantity) and **Cycle (min/pc)**.
5. Add **Outside Processes** (blackodising, anodising, heat treatment, plating, transport) billed either **per piece** or **per batch**.
6. Set **Rejection %**, **Overhead %**, and **Profit Margin %** → click **Save Quotation** or **Preview / Print PDF**.

---

## 4. Job Cards, Rejections & Actual vs. Estimated Profit

- Convert an approved quotation into a **Job Card** from **Saved Quotes** or **Job Cards**.
- Update `Produced`, `Rework`, and `Rejected` quantities as work runs on the floor.
- Record **Actual Costs** (material, machining, outside process, extra labour) to immediately spot cost overruns in the **Job Costing** tab and Dashboard **Attention Needed** alerts.

---

## 5. GST Invoices & Payment Tracking

- Create a GST Invoice directly from a Job Card or inside **GST Invoices**.
- The app automatically splits tax using your shop's 2-digit state code vs. the buyer's state code:
  - **Same state (e.g., `27` → `27`):** `CGST` + `SGST` (half each)
  - **Different state (e.g., `27` → `29`):** `IGST` (full rate)
- Log partial or full payments to keep **Receivables** accurate.

---

## 6. Weekly Backup Habit (Critical!)

Because data stays privately inside your browser (`localStorage`), **clearing browser data or switching phones wipes local storage unless you export a backup.**

- Every **Saturday evening**, go to **Reports & Backup** → **Download JSON Backup**.
- Save the `.json` file to Google Drive or WhatsApp yourself.
- To restore on a new phone/laptop, open **Reports & Backup** → **Restore from JSON**.
- Use **Export CSV** to hand clean UTF-8 spreadsheets to your accountant or import into Tally.

---

## 7. Keyboard Shortcuts & Interface Controls

- `Alt + 1` through `Alt + 9`: Switch across main tabs (Dashboard → Reports)
- `N`: Open Quick Quote (disabled while typing inside any input box)
- `Esc`: Close open modals or print previews
- **Animations Toggle:** Inside **Shop Settings** (`u-motion`, saved per device) to turn UI motion On or Off.

---

## 8. Support & Customization

- **Email:** `solutions.icodeai@gmail.com`
- **Response Window:** Within **24 hours (evenings IST & weekends)**
- **Common Paid Upgrades (One-Time, No Monthly Fee):**
  - `GST-SETUP` (₹2,999 one-time): Custom JRC/COC/Quotation print format, your logo, and pre-loaded machine rates.
