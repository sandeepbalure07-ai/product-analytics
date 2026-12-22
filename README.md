# CraveCart — Food Delivery Product Analytics Dashboard
**Live demo:** https://sandeepbalure07-ai.github.io/product-analytics/

> **Simulated Data Disclosure:** All data in this project is **100% synthetic/simulated**, generated deterministically in the browser using a fixed random seed (`Mulberry32`, `SEED = 42`) across **5,000 users** and **6 months of events** (`2026-01-01` through `2026-06-30`). Every number reported below comes directly from the actual SQLite queries executed by `sql.js` in `index.html`.

---

## Quick Start (Zero Installation)

1. Ensure you have an active internet connection (required only to fetch `sql.js 1.10.3` and `Chart.js 4.4.1` from `cdnjs.cloudflare.com`).
2. **Double-click `index.html`** to open it directly in Chrome, Edge, Firefox, or Safari (`file://` protocol works out of the box—no local server, Node.js, Python, or build step required).
3. Use the **City**, **Device**, and **Acquisition Channel** dropdowns at the top to dynamically slice the dataset—every filter change re-runs all SQLite queries live and updates the charts, KPI cards, and displayed SQL queries.

---

## 1. Problem Statement

CraveCart, a multi-city consumer food delivery app operating across five US metros (`New York`, `Chicago`, `Austin`, `Seattle`, and `Miami`), scaled to **5,000 new user signups** during H1 2026 (`Jan 1 – Jun 30, 2026`). Leadership needs an empirical, SQL-backed assessment of four core product and growth questions:

1. **Funnel Friction:** Where do users drop off along the core ordering journey (`app_open → view_restaurant → add_to_cart → order_placed`), and how large is checkout abandonment relative to top-of-funnel browsing drop-off?
2. **Retention & Stickiness:** Do monthly signup cohorts stabilize into a durable repeat-ordering habit, and what is steady-state engagement stickiness (`DAU / MAU`) once initial signup ramp-up is accounted for?
3. **Acquisition Efficiency:** Which acquisition channels (`Referral`, `Organic Search`, `App Store Ads`, `Paid Social`, `Influencer`) deliver high-converting, repeat-ordering users versus low-LTV "curiosity clicks"?
4. **Checkout A/B Experiment Decision:** Did the **New One-Tap Express Checkout** (`treatment`) significantly outperform the **Legacy 3-Step Checkout** (`control`) on user-level cart-to-order conversion without eroding Average Order Value (AOV)?

---

## 2. Method & Architecture

### Deterministic Simulation (`SEED = 42`)
- **PRNG & Timezone Invariance:** A pure-JavaScript `Mulberry32` pseudo-random number generator initialized with fixed seed `42` and pure UTC date arithmetic (`Date.UTC`) guarantees identical row generation across every OS, browser, and local timezone.
- **Scale Generated:**
  - **`users` table:** `5,000` users (`user_id` 1–5,000) with `signup_date`, `cohort_month` (`2026-01` to `2026-06`), `device` (`iOS`, `Android`, `Web`), `city` (`New York`, `Chicago`, `Austin`, `Seattle`, `Miami`), `acquisition_channel` (`Organic Search`, `Paid Social`, `App Store Ads`, `Referral`, `Influencer`), and `ab_variant` (`control` vs. `treatment`, randomized 50/50 at signup).
  - **`events` table:** `50,344` timestamped events across `20,157` user sessions (`app_open`, `view_restaurant`, `add_to_cart`, `order_placed`, plus USD `order_value` on completed orders).

### 100% In-Browser SQLite Analysis (`sql.js`)
- All generated rows are bulk-loaded inside a single `BEGIN TRANSACTION ... COMMIT` block into an in-memory SQLite database compiled to WebAssembly (`sql.js 1.10.3`) and indexed on `(cohort_month)`, `(acquisition_channel)`, `(ab_variant)`, `(user_id, event_type)`, `(event_date, user_id)`, and `(event_month, user_id)`.
- **Every metric—including window-function funnel drop-offs, cohort month-offset matrices, trailing 30-day rolling MAU, channel ARPU, and the two-proportion z-test (`z`-statistic, 95% confidence interval, and Abramowitz–Stegun two-tailed `p`-value)—is computed directly inside SQLite queries.**
- Every visualization is rendered with `Chart.js 4.4.1`, and the exact live SQL query is displayed directly underneath each chart.

---

## 3. Empirical Findings (Actual SQLite Query Results)

### Executive Summary (`All Users`, `N = 5,000`)
| Metric | SQLite Result | Notes |
| --- | ---: | --- |
| **Total Users** | `5,000` | Signed up & active between `2026-01-01` and `2026-06-30` |
| **Total Sessions / Total Events** | `20,157` / `50,344` | Average `4.03` sessions per user over the observation window |
| **Unique Ordering Users (Buyers)** | `2,591` (`51.82%`) | Users placing at least 1 `order_placed` event |
| **Total Completed Orders** | `5,396` | `2.08` orders per buyer (`1.08` orders per acquired user) |
| **Total Simulated GMV** | `$192,192.34` | Overall Average Order Value (AOV) = `$35.62` |
| **Steady-State Rolling 30d DAU/MAU** | `7.35%` | Averaged from `2026-01-30` to `2026-06-30` (post 29-day burn-in) |
| **Calendar Monthly DAU/MAU Avg** | `6.42%` | 6-month average of monthly `Avg DAU / Calendar MAU` |

---

### Finding 1: Conversion Funnel — Menu-to-Cart and Cart-to-Order Are Co-Equal Bottlenecks
| Step | Stage | Unique Users | % of Top | Step Conversion | Step Drop-off | Total Events |
| :---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | `app_open` | `5,000` | `100.00%` | `100.00%` | `0.00%` | `20,157` |
| 2 | `view_restaurant` | `4,520` | `90.40%` | `90.40%` | `-9.60%` | `15,794` |
| 3 | `add_to_cart` | `3,434` | `68.68%` | `75.97%` | `-24.03%` | `8,997` |
| 4 | `order_placed` | `2,591` | `51.82%` | `75.45%` | `-24.55%` | `5,396` |

- **Top-of-funnel browse intent is healthy:** `90.40%` of users (`4,520 / 5,000`) view at least one restaurant.
- **Two primary leak points:** `24.03%` of restaurant viewers (`1,086` users) never add an item to their cart, and `24.55%` of cart builders (`843` users) abandon before placing an order. At the event level, only `5,396` of `8,997` `add_to_cart` sessions (`59.98%`) convert into completed orders—confirming checkout friction as a high-leverage target.

---

### Finding 2: Monthly Cohort Retention — Sharp M+1 Drop Followed by a ~31%–35% Habit Plateau
| Signup Cohort | Cohort Users | M0 | M+1 | M+2 | M+3 | M+4 | M+5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **2026-01** | `685` | `100.00%` | `52.70%` | `42.19%` | `35.91%` | `33.14%` | `30.51%` |
| **2026-02** | `768` | `100.00%` | `54.43%` | `42.32%` | `37.11%` | `35.42%` | — |
| **2026-03** | `859` | `100.00%` | `52.62%` | `38.42%` | `33.88%` | — | — |
| **2026-04** | `906` | `100.00%` | `52.76%` | `40.95%` | — | — | — |
| **2026-05** | `892` | `100.00%` | `52.35%` | — | — | — | — |
| **2026-06** | `890` | `100.00%` | — | — | — | — | — |

- **Consistent M+1 retention across all cohorts:** First-month repeat retention holds tightly between `52.35%` and `54.43%` across Jan–May cohorts, meaning roughly `46%–48%` of new users churn after their initial signup month.
- **Stabilizing long-term retention:** Marginal churn decelerates sharply after `M+2`. For the oldest cohort (`2026-01`), retention flattens from `35.91%` at `M+3` to `33.14%` at `M+4` and `30.51%` (`209 / 685` users) at `M+5`, indicating a core habitual user base.

---

### Finding 3: DAU / MAU Stickiness — 4.16× DAU Growth with Stable ~7.35% Episodic Meal Stickiness
| Month | Avg DAU | Peak DAU | Calendar MAU | Calendar DAU/MAU | Avg Rolling 30d DAU/MAU |
| --- | ---: | ---: | ---: | ---: | ---: |
| **2026-01** | `39.0` | `68` | `685` | `5.70%` | `19.31%`* |
| **2026-02** | `75.7` | `110` | `1,129` | `6.71%` | `8.09%` |
| **2026-03** | `103.1` | `139` | `1,566` | `6.58%` | `7.49%` |
| **2026-04** | `125.8` | `169` | `1,929` | `6.52%` | `7.21%` |
| **2026-05** | `144.3` | `182` | `2,212` | `6.52%` | `7.00%` |
| **2026-06** | `162.3` | `224` | `2,500` | `6.49%` | `6.84%` |

*\*Note: January's `19.31%` rolling 30-day average is artificially elevated during `Jan 1–29` because the trailing 30-day MAU denominator has not yet accumulated 30 full days of history.*

- **Healthy scale expansion:** Calendar MAU expanded **3.65×** (`685 → 2,500`) and Average DAU grew **4.16×** (`39.0 → 162.3`, peaking at `224` on June weekends).
- **Realistic food-delivery frequency:** Post burn-in (`Jan 30 – Jun 30`), rolling 30-day `DAU / MAU` averages **`7.35%`** (calendar monthly `DAU / MAU` stabilizes at **`6.49%–6.71%`** from Feb to Jun), corresponding to ~`2.0–2.2` active app days per active user per month, concentrated heavily on Friday–Sunday dinner windows.

---

### Finding 4: Acquisition Channel Comparison — 7.0× Spread in 6-Month ARPU
| Acquisition Channel | Users | Buyers | Buyer Conv. | Repeat Buyers (&ge;2 Orders) | Total Orders | Orders / User | Avg Order Value | 6-Mo ARPU |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Referral** | `773` | `568` | `73.48%` | `66.73%` | `1,695` | `2.19` | `$35.76` | **`$78.41`** |
| **Organic Search** | `1,418` | `890` | `62.76%` | `53.71%` | `1,894` | `1.34` | `$35.65` | **`$47.62`** |
| **App Store Ads** | `1,000` | `569` | `56.90%` | `44.46%` | `1,055` | `1.05` | `$35.30` | **`$37.25`** |
| **Paid Social** | `1,295` | `431` | `33.28%` | `27.15%` | `592` | `0.46` | `$35.54` | **`$16.25`** |
| **Influencer** | `514` | `133` | `25.88%` | `18.80%` | `160` | `0.31` | `$36.11` | **`$11.24`** |

- **Basket size is uniform, but user quality diverges dramatically:** AOV sits in a narrow `$35.30–$36.11` band across all five channels, yet **ARPU varies 6.98×** from `$78.41` (`Referral`) down to `$11.24` (`Influencer`).
- **Volume-vs.-value mismatch in paid social & influencer marketing:** `Paid Social` (`1,295` users) and `Influencer` (`514` users) account for **`36.18%` of all signups** (`1,809 / 5,000`), but generate only **`13.94%` of total orders** (`752 / 5,396`). Conversely, `Referral` represents just **`15.46%` of signups** (`773 / 5,000`) yet drives **`31.41%` of all orders** (`1,695 / 5,396`).

#### Supporting Geographic Context (City Breakdown SQL Preset)
- **`New York`** leads total GMV at **`$57,595.88`** (`1,428` users, `50.07%` buyer conversion, highest AOV at **`$39.00`**), followed by **`Austin`** (`$38,761.99` GMV, highest buyer conversion at **`57.19%`**, `$32.01` AOV), **`Chicago`** (`$36,882.87` GMV, `50.65%` conversion, `$34.34` AOV), **`Seattle`** (`$30,846.81` GMV, `49.21%` conversion, `$36.64` AOV), and **`Miami`** (`$28,104.79` GMV, `52.92%` conversion, `$35.49` AOV).

---

### Finding 5: Checkout A/B Test — +8.77 pp Statistically Significant Lift (`z = 5.97, p = 2.35e-9`)
| Variant | Assigned Users | Reached Checkout (`add_to_cart`) | Placed Order (`order_placed`) | Checkout Conversion Rate | 95% CI Half-Width | Guardrail AOV |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Control (Legacy 3-Step)** | `2,485` (`49.70%`) | `1,730` (`69.62%`) | `1,230` | **`71.10%`** | `&plusmn;2.14 pp` | `$35.60` |
| **Treatment (Express One-Tap)** | `2,515` (`50.30%`) | `1,704` (`67.75%`) | `1,361` | **`79.87%`** | `&plusmn;1.90 pp` | `$35.63` |

- **Validity & Sample Ratio Mismatch (SRM) Check:** Traffic split `2,485` (`49.70%`) vs. `2,515` (`50.30%`) shows no Sample Ratio Mismatch ($\chi^2 = 0.18, p = 0.671$), and pre-checkout cart-entry rates (`69.62%` vs. `67.75%`) confirm balanced upstream exposure prior to the checkout page.
- **Two-Proportion Z-Test Output:**
  - **Absolute Lift:** **`+8.77 percentage points`** (95% Confidence Interval: **`[+5.91 pp, +11.63 pp]`**)
  - **Relative Lift:** **`+12.34%`**
  - **Pooled Conversion Rate ($\hat{p}_{\text{pool}}$):** `75.45%` (`2,591 / 3,434`)
  - **Pooled Standard Error ($SE_{\text{pool}}$):** `1.4689 pp`
  - **Test Statistic & P-Value:** **`z = 5.9723`**, two-tailed **`p = 2.35 × 10⁻⁹`** ($p \ll 0.0001$)
  - **AOV Guardrail:** `$35.60` (Control) vs. `$35.63` (Treatment) — zero basket-size degradation.
- **Device-Level Heterogeneity (SQL Sandbox Breakdown):**
  - **`Web`:** `60.26%` (`229` cart users) $\to$ `72.88%` (`236` cart users) = **`+12.62 pp` lift** (`z = 2.89, p = 0.0039` on the Web slice) — largest gain because Express Checkout eliminates multi-field desktop/mobile-web form friction.
  - **`iOS`:** `75.31%` (`806` cart users) $\to$ `83.58%` (`822` cart users) = **`+8.27 pp` lift**.
  - **`Android`:** `69.78%` (`695` cart users) $\to$ `77.71%` (`646` cart users) = **`+7.92 pp` lift**.

---

## 4. Product & Marketing Recommendations

1. **Ship the One-Tap Express Checkout to 100% of Traffic Immediately:**
   - The treatment delivers a highly significant **`+8.77 pp` (`+12.34%` relative) lift** (`p = 2.35 × 10⁻⁹`) with a 95% confidence lower bound of `+5.91 pp` and zero AOV erosion (`$35.63` vs. `$35.60`). Rolling out to the `1,730` Control cart users over an equivalent 6-month window projects ~`152` incremental converting buyers (`1,730 × 0.0877`) and >`$11,000` in incremental GMV at current buyer order frequency.
2. **Reallocate Paid Acquisition Spend Away from Influencer & Broad Paid Social Toward Referral & App Store Ads:**
   - `Referral` generates **`$78.41` ARPU** (4.8× `Paid Social` at `$16.25` and 7.0× `Influencer` at `$11.24`) and a **`66.73%` repeat buyer rate**. Double down on two-sided referral credits (triggered immediately after a user's first high-rated delivery) and shift underperforming Influencer/Paid Social budget into high-intent `App Store Ads` (`$37.25` ARPU, `56.90%` buyer conversion) unless Paid Social CAC is less than one-third of App Store Ads CAC.
3. **Target the `24.03%` Restaurant-to-Cart Drop-Off Next:**
   - Once Express Checkout lifts cart-to-order conversion to ~`80%`, `view_restaurant → add_to_cart` (`75.97%` step conversion; `1,086` lost users) becomes the #1 remaining funnel bottleneck. Test upfront delivery-fee transparency, "Popular Near You" quick-add item cards, and personalized minimum-basket free-delivery badges on restaurant menu pages.
4. **Close the `M0 → M+1` Onboarding Gap & Web App Gap:**
   - Nearly half of every signup cohort (`~46%–48%`) drops inactive before `M+1`, whereas users surviving to `M+2/M+3` retain strongly (`>30%` through `M+5`). Introduce a 14-day second-order streak incentive (e.g., `$0 delivery fee on order #2 within 14 days`) and smart deep-link prompts encouraging `Web` users (`40.90%` overall buyer conversion vs. `51.82%` platform average) to install the native `iOS`/`Android` app.

---

## Project Files

- `index.html` — Single-file interactive Product Analytics Dashboard (`HTML` + `CSS` + `JavaScript` + `sql.js` & `Chart.js` via `cdnjs`).
- `README.md` — Executive report covering problem, methodology, actual SQLite findings, and recommendations.
- `NOTES.md` — Plain-English guide to every product metric, line-by-line explanation of every SQL query, and 15 product analytics interview questions with detailed answers.
