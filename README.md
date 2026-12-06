# FINEXA

**Keep the taka moving.** FINEXA is an AI closed-loop merchant liquidity and low-friction payment engine for Bangladesh's mobile financial services. It is built by Team QUANTINEL for Category 2.4, Fintech & Financial Inclusion.

> **Round 1 submission:** this repository contains only the static frontend mockup and documentation. Following the competition rules, it has **no backend, database or AI code** before 11 December, 12:00 PM. Every person, shop, zone and KPI shown in the prototype is mock data.

**Live prototype:** `https://wwildcat.github.io/finexa-quantinel/`

## Team QUANTINEL

- Sadia Binta Ahmed
- Abdullah Bin Joynal
- Faria Sarker Ajanta

---

## The problem

Bangladesh is stuck in a cash-out loop. Wages and remittances arrive digitally, then leave as cash within hours, because landlords, wholesalers and local vendors still want notes.

- 67.2% of transactions were still made in cash in 2025 [1]
- Tk 6.60 lakh crore moved through MFS in Apr–Jun 2026, and the top 3 providers handled 99.15% of it [3]
- A standard agent cash-out costs Tk 18.50 per Tk 1,000 [8]
- Bangla QR payments up to Tk 1,000 have been free for both sides since 1 Oct 2026 [7]

Free QR fixed the counter. It did not fix the leak upstream, and nothing today predicts when a person or a shop is about to cash out.

## What FINEXA does

1. **Predicts the cash-out.** A propensity model scores each incoming salary for the risk of an agent cash-out in the next 24 hours.
2. **Offers a better reason to stay.** It suggests a nearby Bangla QR offer, a scheduled rent payment or money sent home, before the person walks to an agent.
3. **Fixes the leak upstream.** A merchant-to-supplier graph finds the wholesale hubs that still only take cash.
4. **Picks the cheapest channel.** It uses an in-app card when the app was opened recently, then a lite web link or one batched SMS, and USSD only as a last resort.

## Business model

- **Enterprise SaaS:** a monthly licence per 10,000 active merchants monitored, sold to MFS operators, banks and PSPs.
- **Outcome share:** 10–15% of verified savings from retained float and fewer USSD/SMS sessions.
- **Credit-readiness API:** a per-score fee from banks and NBFIs that lend working capital to thin-file merchants.

## SDG alignment

The project targets **SDG 8.10**: strengthen domestic financial institutions to widen access to banking and financial services for all. We track three KPIs:

- 24-hour digital float retention
- active Bangla QR micro-merchants retained
- thin-file merchants reaching a credit-readiness score

## AI tools disclosure

- **Claude (Anthropic)** helped us write and refactor the frontend code, draft this README and lay out the pitch deck. Every figure was checked by the team against our data pack.
- **The product itself uses no AI APIs in Round 1.** The prototype is static HTML, CSS and JavaScript, and every risk score and KPI on its screens is mock data.
- **Planned after 11 December:** LightGBM (MIT licence) and NetworkX (BSD licence), trained on synthetic data. We will not use an LLM API.

## Sources

1. Bangladesh Bank Annual Report; The Business Standard, 16 Jun 2026: payment mode split and printing cost.
2. The Business Standard, 6 Aug 2026: currency printing cost.
3. Bangladesh Bank Payment Systems Supervision Dept.; The Business Standard, 3 Dec 2026: Q2 2026 MFS volumes.
4. The Business Standard, 30 Sep 2026: bKash users and women's digital adoption.
5. The Business Standard, 2 Jul 2025: bKash merchant acceptance points.
6. The Business Standard, 9 Mar 2024: bKash agent network.
7. Bangladesh Bank Bangla QR circulars via The Business Standard, 11 Aug and 27 Sep 2026.
8. bKash tariff; Bangladesh Bank circulars via The Business Standard: cash-out fees.
9. United Nations Sustainable Development Goals framework, Target 8.10.

## Licence

MIT. See [LICENSE](LICENSE). The fonts (Fraunces, Plus Jakarta Sans and Hind Siliguri) are loaded from Google Fonts under the SIL Open Font License.
