# Masar: Delivery Profitability & Quick-Commerce Analytics

> **Unofficial case study · Synthetic data.** Built for analytical purposes only. The figures do not represent any real company.

## Executive summary

A Power BI analysis of where a delivery platform earns and loses margin: commissions and fees against delivery cost, discounts and compensation, alongside on-time performance and sales against budget.

**Tools:** Power BI, DAX

## Key metrics

| Metric | Value |
|---|---|
| GMV (delivered sales) | QAR 389K (-1.9% vs budget) |
| Platform revenue (commissions and fees) | ~QAR 107K |
| Total margin | QAR 36K (33.8% of platform revenue) |
| Average basket | QAR 136.93 |
| On-time delivery rate | 70.1% |
| Average delay (late orders) | 6.9 minutes |

## Key findings

- **Deep discounts destroy order economics.** 20% and 30% discounts turn average order margin negative.
- **Lateness is concentrated in the evening peak.** The on-time rate falls from about 90% in the morning to 45% in the evening.
- **The budget gap is mainly volume.** Sales are 1.9% below budget, driven by order volume rather than basket size.

## Recommendations

- Target preparation time at the slowest stores during peak hours.
- Set a margin floor before approving deep discounts.
- Track budget variance by order volume and basket value separately.

## Dashboard pages

### Commercial
![Commercial](Commercial.png)

### Delivery
![Delivery](Delivery.png)

### Budget vs Actual
![Budget vs Actual](Budget%20vs%20Actual.png)

## DAX

See [DAX_Measures.md](DAX_Measures.md) for the measure library.

## Author

Mohamed Sabri · [LinkedIn](https://www.linkedin.com/in/mohamed-sabri-aldeip) · [Portfolio](https://mohamed-sabri-analyst.github.io)
