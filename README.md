# Aurelia Wealth — FinTech Wealth Cockpit & Quantitative Simulator

[![Live App](https://img.shields.io/badge/Live%20Demo-Aurelia%20Wealth-D4AF37?style=for-the-badge)](https://halifaabdourahmane93-wq.github.io/aurelia-patrimoine/)

> **Launch the Live App**: **[https://halifaabdourahmane93-wq.github.io/aurelia-patrimoine/](https://halifaabdourahmane93-wq.github.io/aurelia-patrimoine/)**

**Aurelia Wealth** is a family-office-grade wealth cockpit and quantitative simulator built for individual investors and financial advisors. It unifies multi-regime rental real estate tax modeling, ETF portfolio covariance analytics, a stochastic Monte Carlo engine, a full FIRE roadmap, and executive white-label PDF wealth reports — running **100% client-side** in the browser with zero bank credentials required.

---

## Key Modules

1. **Global Wealth Cockpit**
   - Real-time consolidation of gross assets, liabilities, net worth, monthly cash flow, and savings rate.
   - Multi-asset **HHI Diversification Score** (0–100), 30-year stacked net worth projection, and automated optimization insights.
   - 3 curated investor presets + scenario duplication and JSON backup/restore.

2. **Rental Real Estate & 5-Regime Tax Comparator**
   - Side-by-side comparison across 5 tax structures: **Furnished Real (LMNP Depreciation)**, **Furnished 50% Flat-Rate**, **Unfurnished Real (Tax Deficit)**, **Unfurnished 30% Flat-Rate**, and **Corporate Real Estate (SCI Corporate Tax 15%/25%)**.
   - Exact monthly mortgage amortization, after-tax cash flow, net-net yield, and **20-Year IRR** calculation.

3. **ETF Portfolio & Tax-Wrapper Optimizer**
   - Interactive allocation across 9 asset classes (MSCI World, S&P 500, Emerging Markets, Europe 600, EUR Bonds, REITs/SCPI, Physical Gold, Bitcoin, Cash).
   - Covariance-based portfolio volatility, **Sharpe Ratio**, **PEA vs Life Insurance vs Standard Brokerage** tax optimizer, bank fee drag audit, and historical crisis stress tests (2008, 2020, 2022).

4. **Stochastic Monte Carlo Engine**
   - 1,000 to 5,000 **Geometric Brownian Motion** trajectories (Box-Muller Gaussian sampler) computed locally in milliseconds.
   - **P10–P90** probability fan chart, inflation-adjusted real Euros toggle, retirement withdrawal (decumulation) phase, and terminal wealth histogram.

5. **FIRE Financial Independence Planner**
   - Quantifies **Lean FIRE**, **Coast FIRE**, **Barista FIRE**, **Standard FIRE**, and **Fat FIRE** targets.
   - Passive income vs expenses crossover chart and concrete acceleration levers measured in years saved.

6. **Executive PDF Reports & B2B White-Label Studio**
   - Instant multi-page client-side PDF Wealth Report export (`jsPDF`).
   - Built-in Pro & Advisor B2B white-label branding and low-fee partner comparator.

---

## Tech Stack

- **Core**: React 19, TypeScript, Vite 8, Tailwind CSS v4
- **Charts & Reporting**: Recharts, Lucide Icons, jsPDF & jspdf-autotable
- **Verification**: Vitest quantitative engine test suite
- **Hosting**: GitHub Pages (HTTPS)

---

*Disclaimer: Aurelia Wealth is an educational and quantitative simulation tool for decision-support purposes only and does not constitute regulated financial or tax advice.*
