# 📣 Google Merchandise Store · Digital Marketing Analysis · GA4 + Looker Studio

🇪🇸 [Leer en español](README.es.md)

![Google Analytics 4](https://img.shields.io/badge/Google%20Analytics%204-E37400?logo=googleanalytics&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![Calculated fields](https://img.shields.io/badge/Calculated%20fields-CASE-5F6368)
![Git](https://img.shields.io/badge/Git%20%2B%20GitHub%20CLI-181717?logo=github&logoColor=white)

A simulated business case built on the public GA4 demo account of the Google Merchandise Store (September 1–30, 2026): **137,067 sessions, 1,921 purchases and USD 340,182 in revenue**. I defined three business questions, analyzed the data in Google Analytics 4, built a three-page dashboard in Looker Studio (English and Spanish) and wrote an executive summary with recommendations for a marketing director.

---

## 🎯 Key message

> **94% of purchases come from the United States, even though some countries have many sessions and almost no purchases. The store should confirm which countries it ships to before deciding on marketing actions. In addition, only 24% of users who begin checkout on mobile complete the purchase, versus 53% on desktop; testing the checkout on mobile and comparing it with desktop is recommended to find the cause.**

Full executive summary: [English](docs/executive_summary_EN.md) · [Español](docs/resumen_ejecutivo_ES.md)

## 🔗 Live dashboards

| Language | Link |
|---|---|
| English | [Open the dashboard](https://datastudio.google.com/s/nDGLvODaLdo) |
| Español | [Abrir el dashboard](https://datastudio.google.com/s/nOQR1zB3rPA) |

## 📊 Dashboard

**Page 1 · Channels**
![Channels page](images/en_1_channels.png)

**Page 2 · Purchase funnel**
![Funnel page](images/en_2_funnel.png)

**Page 3 · Devices and countries**
![Devices and countries page](images/en_3_device_country.png)

> The report exists in two copies, one in English and one in Spanish, with 3 pages each. Static PDF copies are in the [`dashboards/`](dashboards/) folder.

## ❓ Business questions

1. Which channels generate the most purchases and revenue, and which bring many sessions but few purchases?
2. At which step of the purchase journey (view product → add to cart → begin checkout → purchase) do people drop off the most?
3. Which devices and countries generate the most purchases, in total and relative to their sessions?

## 💡 Key findings

| Area | Finding |
|---|---|
| 📣 **Channels** | Direct and Organic Search bring **87% of sessions and 87% of revenue**. Paid Search and Unassigned bring 11% of sessions but only **3% of purchases**. |
| 🛒 **Purchase funnel** | **70%** of people who view a product do not add it to the cart; **52%** of those who begin checkout do not buy. |
| 📱 **Devices** | Of those who begin checkout, **24% buy on mobile and 53% on desktop**, and the gap holds within a single channel. Desktop converts 2.8% of its sessions into purchases and mobile 0.5%. |
| 🌎 **Countries** | The **United States accounts for 94% of purchases** with 39% of sessions. No other country with 1,000 sessions or more reaches the site average of 1.4% purchases per session. |
| ⚠️ **Unexpected finding** | **32% of sessions have no identified country** ("not set"), generated no purchases, and are almost all Direct + mobile. They inflate sessions, not purchases or revenue, so the dashboard excludes them when comparing devices and countries. |

## ✅ Recommendations

| # | Recommendation | Why (data) | What we don't know |
|---|---|---|---|
| 1a | **Paid Search:** compare ad costs with the revenue the channel generated; if the cost is similar or higher, consider reducing or redesigning the investment. | Paid Search + Unassigned: 11% of sessions, 3% of purchases. | Ad costs. Revenue is not profit. |
| 1b | **Unassigned:** ask the marketing team to review link tagging. | GA4 could not assign a channel to 7,296 sessions. | Why they have no channel; tagging is a hypothesis. |
| 2 | **Checkout on mobile:** test the process from a phone, compare payment methods with desktop and find where in checkout the purchase is lost. | 24% buy on mobile vs. 53% on desktop after beginning checkout. | The reason for the drop-off; the hypotheses are an unclear process or too few payment methods. |
| 3 | **Countries:** confirm which countries the store ships to before deciding where marketing should focus. | United States: 94% of purchases. | Which countries the store ships to. |
| 4 | **Sessions without a country:** review their origin and, meanwhile, report them separately and exclude them from the conversion calculation. | 32% of sessions, 0 purchases. | Whether it is automated traffic, missing location for privacy reasons, or mis-tagging. |

*No numeric targets or impact estimates are given because the demo account has no advertising or product costs. The baseline figures (24% vs. 53%, 3% vs. 11%, 2.8% vs. 0.5%) serve as a starting point to measure any improvement.*

## 🔧 Process

| Step | Tool | What I did |
|---|---|---|
| 1. Define the questions | — | Defined a simulated case (marketing director deciding where to focus next quarter), three business questions and my own hypotheses before looking at the data. |
| 2. Explore | Google Analytics 4 | Reviewed acquisition channels, the purchase journey and events in the demo account; fixed the period (September 1–30, 2026). |
| 3. Connect and validate | Looker Studio | Connected the GA4 data source and checked every figure against a known GA4 number (e.g. 137,067 sessions; channel table identical in 10 of 10 rows). |
| 4. Prepare fields | Looker Studio | Created calculated fields: purchases per session and a `CASE` field to label the funnel steps. |
| 5. Analyze | GA4 + Looker Studio | Compared channels, funnel, device × channel and countries; compared results with and without the doubtful "not set" group. |
| 6. Build the dashboard | Looker Studio | Three pages with finding-style titles, notes, dropdown filter, pivot table and bar charts with a reference line; English copy of the report. |
| 7. Document data quality | Markdown | Logged 16 data-quality findings with the decision taken for each. |
| 8. Recommend | Markdown | Wrote four recommendations, each with what we saw, what we recommend and what we don't know; executive summary in English and Spanish. |
| 9. Publish | Git + GitHub CLI | Published the repository with bilingual README, PDFs and screenshots. |

Technical documentation: [data-quality log](docs/data_quality_log.md)

## 🛠️ Skills demonstrated

`Google Analytics 4` · `Acquisition channels` · `Purchase funnel (open vs. closed)` · `Looker Studio` · `Calculated fields (CASE)` · `Chart-level filters` · `Pivot tables` · `Data validation against the source` · `Small-sample rule` · `Comparison within levels of another variable` · `Hypotheses vs. conclusions` · `Data-quality documentation` · `Executive summary and recommendations` · `Bilingual reporting (EN/ES)`

## 📁 Repository structure

```
├── README.md                  ← You are here (English)
├── README.es.md               ← Spanish version
├── images/                    ← Dashboard screenshots (EN & ES)
├── dashboards/
│   ├── dashboard_EN.pdf       ← PDF export, English report
│   └── dashboard_ES.pdf       ← PDF export, Spanish report
└── docs/
    ├── executive_summary_EN.md
    ├── resumen_ejecutivo_ES.md
    └── data_quality_log.md    ← 16 findings and decisions (EN + ES)
```

## ▶️ How to reproduce

1. Open the GA4 demo account (Google Merchandise Store) with any Google account; it is read-only.
2. Set the date range to **September 1–30, 2026**.
3. Compare the figures with the live dashboards above (sessions 137,067; purchases 1,921; revenue USD 340,182). The demo account rounds some values.
4. To rebuild the dashboard, create a Looker Studio report with the Google Analytics connector → Demo Account → "GA4 - Google Merch Shop", and use the dimension "Default channel group (session)" (see the [data-quality log](docs/data_quality_log.md) for why).

## ⚠️ Assumptions & limitations

- **Demo account:** data is read-only, with rounded figures; channel and device rows add up to slightly more than total sessions (140,051 and 137,980 vs. 137,067) and the cause could not be confirmed.
- **No cost data:** there are no ad or product costs, so **revenue is not profit** and profitability is not assessed.
- **Direct** means unknown origin, not necessarily someone typing the address. Some traffic may be internal to Google.
- **Small samples:** channels, countries and devices under 1,000 sessions are not used for recommendations (a judgment-based threshold, not an exact rule).
- **One month only:** seasonality and trends cannot be confirmed.
- **Correlation is not causation:** GA4 shows **where** a difference occurs, not **why**; the causes mentioned are hypotheses.
- The channel dropdown on page 2 of the English report shows its field name in Spanish, because Looker Studio keeps the name stored in the data source.

## 🚀 Next steps

Obtain advertising costs; confirm which countries the store ships to; review the steps inside checkout in GA4; analyze several months to confirm trends; review which sites generate Referral traffic; repeat the analysis with GA4 data in BigQuery (SQL).

## 👩‍💻 Author

**Dámaris Cubos Rosas** · Junior Data Analyst · [GitHub](https://github.com/damaris-cubos-rosas)

*Data: public GA4 demo account of the Google Merchandise Store, provided by Google.*
