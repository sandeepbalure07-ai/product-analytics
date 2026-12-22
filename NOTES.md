# Product Analytics Notes — Metrics, SQL Walkthroughs & 15 Interview Questions

> **Note on Simulated Data:** All data referenced in these notes comes from the deterministic in-browser simulation (`SEED = 42`, `5,000` users, `50,344` events from `2026-01-01` to `2026-06-30`) analyzed inside SQLite (`sql.js`) in `index.html`.

---

## Part 1: Plain-English Guide to Every Metric

### 1. Conversion Funnel Metrics
- **Unique Users at Stage:** The count of distinct people (`COUNT(DISTINCT user_id)`) who completed a given action (`app_open`, `view_restaurant`, `add_to_cart`, or `order_placed`) at least once during the 6-month window. Counting unique people prevents a single power user who opens the app 30 times from disguising drop-off among new users.
- **% of Top (`pct_of_top`):** What share of everyone who opened the app (`5,000` users) eventually reached that step. At `order_placed`, `2,591 / 5,000 = 51.82%` (`End-to-End Buyer Conversion`).
- **Step Conversion (`step_conv_pct`):** Among the users who reached the *previous* step, what percentage made it to the *current* step. For example, `3,434` cart users divided by `4,520` restaurant viewers = `75.97%`.
- **Step Drop-off (`step_dropoff_pct`):** `100% - Step Conversion`. It pinpoints where friction is highest (`24.03%` drop-off from viewing a restaurant to adding to cart, and `24.55%` drop-off from adding to cart to placing an order).

### 2. Monthly Cohort Retention Metrics
- **Signup Cohort (`cohort_month`):** A group of users who signed up in the same calendar month (e.g., all `685` users who joined in `2026-01`). Grouping by signup month prevents new user growth in May or June from hiding churn among older users from January.
- **Month Offset (`M0, M+1, ..., M+5`):** How many calendar months have passed since a user's signup month. `M0` is their signup month (`100%` active by definition); `M+1` is the very next calendar month; `M+5` is five months later (`2026-06` for the `2026-01` cohort).
- **Retention Rate (`retention_pct`):** $\frac{\text{Distinct users from cohort active in Month } +k}{\text{Total users in that cohort}} \times 100$. For the `2026-01` cohort at `M+5`, `209 / 685 = 30.51%`.

### 3. Engagement & Stickiness Metrics (`DAU`, `MAU`, `DAU / MAU`)
- **DAU (Daily Active Users):** Number of distinct users who performed at least one app event on a specific calendar date.
- **Rolling 30-Day MAU (`rolling_30d_mau`):** On any date $d$, the number of distinct users active at least once during the 30-day window $[d - 29\text{ days}, d]$. Unlike calendar MAU, rolling 30-day MAU can be tracked every single day without resetting to zero on the 1st of each month.
- **Calendar MAU (`calendar_mau`):** Number of distinct users active at least once during a calendar month (`2026-01` through `2026-06`).
- **DAU / MAU Stickiness (`stickiness_pct`):** $\frac{\text{DAU}}{\text{MAU}} \times 100$. It measures **how frequently active monthly users return**. Multiply `DAU / MAU` by `30` to estimate average active days per month: CraveCart's `7.35%` steady-state rolling stickiness means active users open the app on roughly `0.0735 × 30 ≈ 2.2` days per month.
- **30-Day Burn-In Window:** Because the simulated dataset begins on `2026-01-01`, on `2026-01-01` `DAU` equals `Rolling 30d MAU` (`100%` ratio!), and for `Jan 1–29` the denominator has fewer than 30 days of history. Therefore, steady-state rolling stickiness (`7.35%`) is evaluated starting `2026-01-30` (Day 30 onward).

### 4. Acquisition Channel Metrics
- **Buyer Conversion Rate (`buyer_conv_pct`):** Percentage of acquired users in a channel who placed at least 1 order (`73.48%` for `Referral` vs. `25.88%` for `Influencer`).
- **Repeat Buyer Rate (`repeat_buyer_pct`):** Percentage of *buyers* (`order_count >= 1`) who came back to place a **2nd or subsequent order** (`order_count >= 2`). It separates one-and-done promo hunters from loyal customers (`66.73%` in `Referral` vs. `18.80%` in `Influencer`).
- **Orders per User (`orders_per_user`):** Total orders divided by *all* acquired users in that channel (including non-buyers).
- **Average Order Value (`AOV`):** Total gross order dollars (`SUM(order_value)`) divided by total completed orders (`~$35.62` overall).
- **ARPU (Average Revenue Per User):** Total gross order dollars divided by *all acquired users* in that channel (`Orders per User × AOV`). ARPU summarizes conversion, repeat frequency, and basket size in a single dollar figure (`$78.41` for `Referral` vs. `$11.24` for `Influencer`) that can be compared directly against Customer Acquisition Cost (CAC).

### 5. Checkout A/B Test & Two-Proportion Z-Test Metrics
- **Unit of Analysis (User-Level Checkout Conversion):** Because users—not individual sessions—were randomly split 50/50 into `control` and `treatment`, testing at the **user level** ($\hat{p} = \frac{\text{Users placing } \ge 1 \text{ order}}{\text{Users reaching } \ge 1 \text{ cart}}$) ensures every observation is statistically independent.
- **Absolute Lift vs. Relative Lift:**
  - **Absolute Lift:** $\hat{p}_t - \hat{p}_c = 79.87\% - 71.10\% = +8.77\text{ percentage points (pp)}$.
  - **Relative Lift:** $\frac{\hat{p}_t - \hat{p}_c}{\hat{p}_c} = \frac{8.77}{71.10} = +12.34\%$.
- **Pooled Proportion ($\hat{p}_{\text{pool}}$) & Pooled Standard Error ($SE_{\text{pool}}$):** Under the null hypothesis ($H_0: p_t = p_c$), both groups share one underlying conversion rate estimated by pooling successes and trials: $\hat{p}_{\text{pool}} = \frac{x_c + x_t}{n_c + n_t} = \frac{1230 + 1361}{1730 + 1704} = 75.45\%$. That gives $SE_{\text{pool}} = \sqrt{\hat{p}_{\text{pool}}(1 - \hat{p}_{\text{pool}})(\frac{1}{n_c} + \frac{1}{n_t})} = 1.4689\text{ pp}$.
- **Z-Score (`z_score`):** How many standard errors the observed lift sits away from zero: $z = \frac{79.87\% - 71.10\%}{1.4689\%} = 5.9723$.
- **Two-Tailed P-Value (`p_value`):** The probability of seeing a difference at least as extreme as $\pm 8.77\text{ pp}$ purely by random chance if the new checkout actually had zero effect. Here $p = 2.35 \times 10^{-9}$, far below the standard $\alpha = 0.05$ threshold.
- **95% Confidence Interval (`[+5.91 pp, +11.63 pp]`):** Computed using the *unpooled* standard error $\sqrt{\frac{\hat{p}_c(1-\hat{p}_c)}{n_c} + \frac{\hat{p}_t(1-\hat{p}_t)}{n_t}}$; we are 95% confident the true lift lies between `+5.91 pp` and `+11.63 pp`.

---

## Part 2: Plain-English Walkthrough of Every SQL Query

### Query 1: User Conversion Funnel (`#sqlFunnel`)
1. **`filtered_events` CTE:** Joins `events` to `users` and applies any active `City`, `Device`, or `Channel` `WHERE` filter so every downstream step reflects the selected user slice.
2. **`stage_counts` CTE:** Uses four `SELECT ... UNION ALL` blocks ordered `1..4` (`app_open`, `view_restaurant`, `add_to_cart`, `order_placed`) to calculate `COUNT(DISTINCT user_id)` (unique people) and `COUNT(*)` (total events) for each stage.
3. **`with_lags` CTE:** Uses SQL window functions:
   - `FIRST_VALUE(unique_users) OVER (ORDER BY step_order)` grabs the top-of-funnel `app_open` count (`top_users`).
   - `LAG(unique_users) OVER (ORDER BY step_order)` grabs the immediately preceding step's user count (`prev_users`).
4. **Final `SELECT`:** Divides `100.0 * unique_users` by `NULLIF(top_users, 0)` and `NULLIF(COALESCE(prev_users, unique_users), 0)` (`100.0 *` forces floating-point division instead of SQLite integer truncation, and `NULLIF(..., 0)` prevents divide-by-zero crashes on empty slices).

### Query 2: Monthly Cohort Retention (`#sqlRetention`)
1. **`filtered_users` & `cohort_sizes` CTEs:** Counts how many total users belong to each `cohort_month` (`2026-01` through `2026-06`). This denominator stays fixed for that cohort across all future months.
2. **`user_active_months` CTE:** Joins `filtered_users` to `events` and converts `YYYY-MM` strings into linear month numbers using `(YEAR * 12 + MONTH)`. Subtracting the user's signup month integer from the event's month integer produces `month_offset` (`0, 1, 2, 3, 4, 5`), neatly handling year boundaries too. `SELECT DISTINCT` collapses multiple events by the same user in the same month into a single active user-month row.
3. **Final `SELECT`:** Groups by `cohort_month` and `month_offset`, counting retained users and dividing by `cohort_users`.

### Query 3: Daily DAU, Rolling 30-Day MAU & Stickiness (`#sqlDauMau` & Monthly Summary)
1. **`daily_user_activity` CTE:** Deduplicates multiple same-day events into one `(event_date, event_month, user_id)` row per active user per day (honoring any active `City`, `Device`, or `Channel` filter).
2. **`calendar_days` CTE:** Produces the 181-day spine (`2026-01-01` to `2026-06-30`) and precomputes `DATE(event_date, '-29 days') AS window_start` once per calendar day (avoiding millions of per-row date function calls inside the join loop).
3. **Range `LEFT JOIN` (`ON dua.event_date BETWEEN cd.window_start AND cd.event_date`):** Matches each calendar date `cd` to every active user record in the trailing 30-day window (today plus the prior 29 days = 30 days inclusive).
4. **Conditional Distinct Counting:**
   - `COUNT(DISTINCT CASE WHEN dua.event_date = cd.event_date THEN dua.user_id END)` counts only users active **on that exact date** (`DAU`).
   - `COUNT(DISTINCT dua.user_id)` counts distinct users active **anywhere in the 30-day window** (`Rolling 30d MAU`).
   - Their ratio gives daily `stickiness_pct`, and the companion monthly summary query uses SQL window functions (`OVER ()`) to compute steady-state rolling stickiness (`event_date >= '2026-01-30'`) and average calendar `DAU / MAU` in a single pass.

### Query 4: Acquisition Channel Comparison (`#sqlChannel`)
1. **`user_orders` CTE:** Starts from `users u` and uses a **`LEFT JOIN` to `events e`** grouped at the `user_id` level. Using `LEFT JOIN` is essential: an inner `JOIN` restricted to `order_placed` would silently drop users with zero orders and inflate conversion rates to `100%`!
2. **Final `SELECT`:** Aggregates the per-user summary by `acquisition_channel`:
   - `SUM(CASE WHEN order_count >= 1 THEN 1 ELSE 0 END)` counts buyers.
   - `SUM(CASE WHEN order_count >= 2 THEN 1 ELSE 0 END)` divided by buyers gives repeat buyer percentage.
   - `SUM(total_spend) / NULLIF(SUM(order_count), 0)` computes **AOV**, while `SUM(total_spend) / NULLIF(COUNT(*), 0)` computes **ARPU**.

### Query 5: Checkout A/B Test & Two-Proportion Z-Test (`#sqlAbTest`)
1. **`user_funnel` CTE:** Aggregates each user to binary flags: `reached_checkout` (`MAX(CASE WHEN event_type = 'add_to_cart' THEN 1 ELSE 0 END)`) and `placed_order` (`MAX(CASE WHEN event_type = 'order_placed' THEN 1 ELSE 0 END)`), plus order count and spend for AOV guardrail verification.
2. **`variant_agg` & `z_calc` CTEs:** Pivots `control` and `treatment` counts into a single row (`assigned_c`, `assigned_t`, `n_c`, `x_c`, `n_t`, `x_t`, `p_c`, `p_t`, and `p_pool`).
3. **`z_stats` & `z_final` CTEs:** Computes `se_pool` (for the null-hypothesis $z$-test), `se_unpooled` (for the 95% confidence interval), `z_score = (p_t - p_c) / se_pool`, and the intermediate variable `t_poly = 1 / (1 + 0.2316419 * |z|)` for the normal tail integral.
4. **Final `SELECT`:** Outputs conversion rates, absolute and relative lifts, 95% confidence intervals, `z_score`, guardrail AOVs, and the two-tailed `p_value` via the 5-term Abramowitz & Stegun formula 26.2.17 polynomial multiplied by the standard normal density $\frac{1}{\sqrt{2\pi}} e^{-z^2/2}$ (accurate to $< 7.5 \times 10^{-8}$).

---

## Part 3: 15 Product Analytics Interview Questions & Answers

### 1. Why did you measure the conversion funnel using `COUNT(DISTINCT user_id)` instead of total event counts, and when would you use session-level funnels instead?
- **Answer:** A user-level funnel answers *"What share of acquired users ever overcome each barrier?"* whereas an event or session funnel answers *"On a given visit, how often does a browse turn into an order?"* In our data, `51.82%` of users (`2,591 / 5,000`) eventually placed an order, whereas across `20,157` `app_open` sessions only `5,396` (`26.77%`) ended in an order because users frequently browse menus without buying immediately. User-level funnels are best for diagnosing first-time activation and experiment analysis (preserving independence across users), while session-level funnels are better for monitoring day-to-day operational friction like payment gateway outages.

### 2. Why is it critical to check Sample Ratio Mismatch (SRM) before trusting a statistically significant A/B test result?
- **Answer:** In a 50/50 randomized experiment, seeing a lopsided split (say 52.5% vs. 47.5% on 5,000 users) indicates instrumentation loss, bot traffic, redirect failures, or buggy assignment logic—which invalidates `p`-values regardless of how large the `z`-score looks. In CraveCart's experiment, `2,485` Control (`49.70%`) vs. `2,515` Treatment (`50.30%`) yields $\chi^2 = 0.18$ ($p = 0.671$), confirming randomization worked cleanly.

### 3. Why did you restrict the A/B test denominator to users who reached `add_to_cart` (`n_c = 1,730`, `n_t = 1,704`) rather than all `5,000` assigned users?
- **Answer:** Users who never added an item to their cart (`~31.3%` of users) **never saw either checkout page**. Including unexposed users dilutes the treatment effect with pure upstream noise and inflates standard errors, reducing statistical power. However, triggering on `add_to_cart` is only valid if the treatment could not affect `add_to_cart` rates—which we verified in the SRM & Pre-Checkout Balance SQL preset (`69.62%` Control vs. `67.75%` Treatment cart entry, no significant difference).

### 4. Why couldn't we run the two-proportion z-test on session-level carts (`5,396` orders / `8,997` carts) instead of unique users?
- **Answer:** A standard two-proportion z-test assumes **independent Bernoulli trials**. Repeat sessions from the same loyal user are positively correlated; treating `8,997` cart events from `3,434` users as `8,997` independent people underestimates the true variance (producing an artificially tiny standard error and false-positive Type I errors). When randomization is at the `user_id` level, either aggregate to a binary per-user metric (as we did) or use cluster-robust / delta-method standard errors for ratio metrics.

### 5. What is the difference between `SE_pooled` and `SE_unpooled` in a two-proportion z-test, and why does our SQL query compute both?
- **Answer:** The **hypothesis test** ($z$-score and $p$-value) evaluates the data *assuming the null hypothesis $H_0: p_t = p_c$ is true*; under $H_0$ there is only one shared variance $p(1-p)$, best estimated by pooling both samples (`SE_pool = 1.4689 pp`). Conversely, a **95% confidence interval** estimates the range of a *non-zero* difference $p_t - p_c$ without assuming $p_t = p_c$, so it uses the unpooled variance $\frac{\hat{p}_c(1-\hat{p}_c)}{n_c} + \frac{\hat{p}_t(1-\hat{p}_t)}{n_t}$ (`[+5.91 pp, +11.63 pp]`).

### 6. Why was Rolling 30-Day `DAU / MAU` `19.31%` in January 2026 but `6.84%–8.09%` from February through June? Did user engagement collapse?
- **Answer:** No—engagement did *not* collapse! Calendar `DAU / MAU` actually *rose* from `5.70%` in January to `6.71%` in February and held steady at `6.49%–6.58%` through June. January's `19.31%` rolling 30-day figure is a classic **cold-start denominator artifact**: on `Jan 1`, the trailing 30-day window contains only 1 day (`DAU / MAU = 100%`), on `Jan 2` only 2 days, etc. Only from `Jan 30` onward does the denominator span a full 30 days. Always exclude or annotate the initial 29-day burn-in window when reporting rolling stickiness.

### 7. Is a `7.35%` steady-state `DAU / MAU` good or bad for a food delivery app?
- **Answer:** Context matters by product category. A messaging or social app targets `50%+` `DAU / MAU`, whereas meal delivery is an episodic, high-ticket utility (`$35.62` AOV). A `7.35%` rolling stickiness equals ~`2.2` active days per 30 days among active monthly users—typical for consumer restaurant delivery where mainstream users order once every week or two, predominantly on Friday–Sunday evenings.

### 8. Looking at the funnel, both `view_restaurant → add_to_cart` (`-24.03%`) and `add_to_cart → order_placed` (`-24.55%`) lose ~24% of users. Why prioritize fixing checkout first?
- **Answer:** Users at `add_to_cart` have **explicit purchase intent**—they already picked a restaurant and configured a meal—so removing friction at checkout converts immediate revenue at minimal product complexity. Indeed, shipping Express Checkout lifts cart-to-order conversion from `71.10%` to `79.87%` (cutting checkout drop-off from `28.90%` in Control down to `20.13%` in Treatment). Once Express Checkout ships, `view_restaurant → add_to_cart` becomes the undisputed #1 bottleneck to tackle next.

### 9. `Organic Search` brought in the most orders (`1,894`), while `Referral` brought in `1,695`. Which channel is better, and how should marketing act on the channel table?
- **Answer:** `Organic Search` wins on free scale (`1,418` users, `$47.62` ARPU, near-zero marginal CAC), while `Referral` wins on unit economics (`$78.41` ARPU, `73.48%` buyer conversion, `66.73%` repeat buyers). Marketing cannot simply "buy more Organic Search" overnight, whereas `Referral` *can* be scaled via product loops (post-delivery referral prompts and two-sided credits). Meanwhile, `Paid Social` (`$16.25` ARPU) and `Influencer` (`$11.24` ARPU) require strict CAC caps: if CraveCart's gross contribution margin is ~25% of GMV (`~$4.06` on Paid Social's `$16.25` 6-month ARPU), any Paid Social CAC above `$4–$6` loses money on a 6-month payback horizon.

### 10. Average Order Value (AOV) was added as a "guardrail metric" in the Checkout A/B test (`$35.60` Control vs. `$35.63` Treatment). What else should be a guardrail metric before shipping Express Checkout?
- **Answer:** Key guardrails for a faster one-tap checkout include:
  1. **Order cancellation / refund rate within 5 minutes** (making checkout "too fast" can cause accidental orders or wrong delivery addresses!).
  2. **Payment failure / chargeback & fraud rate** (if CVV or address confirmation steps were streamlined).
  3. **Promo-code error / customer support ticket rate** (if users missed where to enter promo codes or delivery instructions).
  4. **Page latency (`p95` checkout load time)**.

### 11. Why did `Web` experience a `+12.62 pp` checkout conversion lift compared to `+8.27 pp` on `iOS` and `+7.92 pp` on `Android`? And beware: what statistical trap must we watch out for when slicing A/B tests by device, city, and channel?
- **Answer:** Product-wise, Legacy 3-Step Checkout suffered its lowest baseline conversion on `Web` (`60.26%` vs. `75.31%` on `iOS`) because typing address/card fields across three pages on a browser has more friction than native mobile autofill; streamlining it removed the biggest pain point. Statistically, slicing an experiment across `3 devices + 5 cities + 5 channels = 13 subgroups` triggers the **multiple comparisons problem**: at $\alpha = 0.05$, $1 - 0.95^{13} = 48.7\%$ chance of at least one false-positive subgroup anomaly! Subgroup findings should be pre-registered or adjusted (e.g., Benjamini–Hochberg / Bonferroni) when used for ship/no-ship decisions on subsets.

### 12. In our Cohort Retention SQL query, a user who signed up on `Jan 31` and returned on `Feb 1` (1 day later) counts as retained in `M+1`, just like someone who signed up `Jan 1` and returned `Feb 28` (58 days later). How would you refine this?
- **Answer:** Calendar-month cohorts are great for executive financial alignment, but suffer from **calendar boundary boundary effects**. For product lifecycle precision, complement calendar cohorts with **rolling N-day retention buckets** anchored to each user's exact `signup_ts`: e.g., `Day 1–7`, `Day 8–14`, `Day 15–30` (`M1 rolling`), `Day 31–60` (`M2 rolling`), using `CAST((JULIANDAY(e.event_date) - JULIANDAY(u.signup_date)) / 30 AS INTEGER)` in SQLite.

### 13. What would happen in Query 4 (`Acquisition Channel Comparison`) if someone wrote `FROM users u JOIN events e ON e.user_id = u.user_id WHERE e.event_type = 'order_placed'` instead of `LEFT JOIN` with conditional `CASE WHEN`?
- **Answer:** Putting `e.event_type = 'order_placed'` in the `WHERE` clause turns a `LEFT JOIN` into an `INNER JOIN`, completely discarding all `2,409` non-ordering users! Every channel's `Buyer Conversion Rate` would falsely read `100.00%`, and `Influencer` ARPU would jump from its true `$11.24` (`$5,777.60 / 514` acquired users) to `$43.44` (`$5,777.60 / 133` buyers), tricking marketing into over-investing in the worst-converting channel.

### 14. Our funnel counts any user who ever did `app_open`, `view_restaurant`, `add_to_cart`, and `order_placed` during the 6 months ("unordered/open funnel"). How does a "strictly ordered time-windowed funnel" differ in SQL?
- **Answer:** In our app, downstream events (`order_placed`) can only occur after `add_to_cart`, `view_restaurant`, and `app_open`, so stage sets are naturally nested. In real production telemetry, however, deep links (e.g., clicking a restaurant link straight to `view_restaurant` or reordering from a widget straight to `add_to_cart`) or dropped client logs can allow step 3 without step 2, or step 4 weeks after step 3. A strict funnel joins each step with `e2.user_id = e1.user_id AND e2.event_ts >= e1.event_ts AND e2.event_ts <= DATETIME(e1.event_ts, '+2 hours')` so conversions only count when completed sequentially within one ordering window.

### 15. Suppose we ship Express Checkout to 100% of users next month, and overall buyer conversion rises by `+5.2 pp` instead of the `+8.77 pp` checkout lift we saw in the A/B test. Did the feature degrade?
- **Answer:** Not necessarily—check the **denominator** first! `+8.77 pp` was the lift on **cart-to-order conversion** (among the `68.68%` of users who reached `add_to_cart`). Multiplying `+8.77 pp` checkout lift by the `68.68%` cart-reach rate predicts a **`0.6868 × 8.77 pp = +6.02 pp`** lift in *top-of-funnel end-to-end buyer conversion*! Any small remaining difference between `+6.02 pp` and `+5.2 pp` could simply come from a shift in acquisition channel mix (e.g., a Paid Social campaign bringing lower-intent traffic) or novelty decay, which you would separate by holding channel mix constant via standardization.
