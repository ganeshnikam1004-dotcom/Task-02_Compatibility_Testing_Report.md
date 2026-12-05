# Task-02: Compatibility Testing Report for a Basic Web Page

**Intern Name:** Ganesh Shankar Nikam  
**Internship:** Software Testing Intern — Prodigy InfoTech  
**Duration:** 1st December, 2026 – 31st December, 2026  
**Target Application:** E-Commerce Demo Web Page (e.g., SauceDemo / Demo Web Shop)

---

## 1. Objective
To evaluate the visual layout, responsiveness, link integrity, and core functionality of an e-commerce web page across multiple web browsers and device viewports, and to document compatibility discrepancies along with recommended fixes.

---

## 2. Test Environment Matrix

| Test ID | Browser & Version | Device Type | Screen Resolution | OS / Platform |
| :--- | :--- | :--- | :--- | :--- |
| **ENV_01** | Google Chrome (Latest) | Desktop | 1920 × 1080 | Windows 11 |
| **ENV_02** | Microsoft Edge (Latest) | Desktop | 1366 × 768 | Windows 11 |
| **ENV_03** | Mozilla Firefox (Latest) | Desktop | 1920 × 1080 | Windows 11 |
| **ENV_04** | Google Chrome (Mobile Emulation) | Tablet (iPad Air) | 820 × 1180 | iPadOS Viewport |
| **ENV_05** | Safari / Mobile Chrome | Mobile (iPhone / Android) | 375 × 812 | iOS / Android Viewport |

---

## 3. Compatibility Test Execution Summary

| Check Area | Chrome (Desktop) | Edge (Desktop) | Firefox (Desktop) | Tablet (820px) | Mobile (375px) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Page Layout & Alignment** | Pass | Pass | Pass | Minor Issue | Minor Issue |
| **Navigation Bar & Menu** | Pass | Pass | Pass | Pass | Pass |
| **Product Images & Cards** | Pass | Pass | Minor Issue | Pass | Minor Issue |
| **Broken Links / Footer Links** | Pass | Pass | Pass | Pass | Pass |
| **Add to Cart & Checkout Flow** | Pass | Pass | Pass | Pass | Pass |
| **Form Inputs & Buttons** | Pass | Pass | Pass | Pass | Minor Issue |

---

## 4. Documented Findings & Discrepancies

### Issue 01: Horizontal Overflow on Small Mobile Screens (375px)
* **Affected Environment:** Mobile Viewport (`375 × 812`) on Safari / Mobile Chrome.
* **Description:** Product description text and wide promotional banner cause slight horizontal scrolling on smaller screens, pushing the "Add to Cart" button partially near the right edge.
* **Severity:** Medium

### Issue 02: Button Hover & Focus Outline Difference in Firefox
* **Affected Environment:** Mozilla Firefox (Desktop).
* **Description:** Primary action buttons ("Add to Cart" / "Checkout") display a default dotted focus ring and slightly thicker border rendering compared to Chrome and Edge.
* **Severity:** Low

### Issue 03: Product Grid Spacing Compression on Tablet View
* **Affected Environment:** Tablet Viewport (`820 × 1180`).
* **Description:** The 3-column product grid looks cramped at `820px` width, causing product titles to wrap onto three lines and making card heights uneven.
* **Severity:** Low

### Issue 04: Input Field Zoom Behavior on Mobile Safari
* **Affected Environment:** Mobile Safari (iOS).
* **Description:** Tapping on the search bar or checkout input fields triggers automatic page zoom because the input font size is below `16px`.
* **Severity:** Medium

---

## 5. Recommended Fixes

1. **Fix for Mobile Horizontal Overflow (Issue 01):**
   * Add responsive container rules (`max-width: 100%; overflow-x: hidden;`) and ensure images/banners use `width: 100%; height: auto;`.
   * Use CSS Flexbox or Grid with `flex-wrap: wrap;` for product action rows.

2. **Fix for Firefox Button Styling Consistency (Issue 02):**
   * Normalize button appearance across browsers using `appearance: none; -moz-appearance: none;` and define a clean, accessible `:focus-visible` outline style.

3. **Fix for Tablet Grid Alignment (Issue 03):**
   * Update CSS media queries (`@media (max-width: 900px)`) to switch from a 3-column layout to a 2-column grid (`grid-template-columns: repeat(2, 1fr);`) and apply `align-items: stretch;` so all cards maintain uniform height.

4. **Fix for Mobile Input Auto-Zoom (Issue 04):**
   * Set the minimum font size of all `<input>`, `<select>`, and `<textarea>` elements to `16px` on mobile breakpoints to prevent unwanted browser auto-zoom.

---

## 6. Broken Links & Core Functionality Verification
* All header navigation links, product detail links, cart badge updates, item removal buttons, and checkout form validations were tested across all five environments.
* **Broken Links Found:** `0` (All internal navigation and social/footer links returned valid responses).
* **Functional Discrepancies:** Core cart calculation and login/checkout workflows functioned accurately across Chrome, Edge, Firefox, Tablet, and Mobile viewports.