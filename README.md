# Factory 360 — the business as a clickable 3D factory

> A three.js world where business segments are machines, top overdue customers are trucks, collectors are loading bays and salespeople are workers. Sized by sales and coloured by overdue share.

**Live demo (synthetic data):** https://chitransh1410.github.io/factory-360-3d/

![Factory 360](docs/images/app.png)

## The business problem

Management reviews were dense tables. The CEO wanted to *see* the business at a glance: where sales come from, and where cash is stuck. He also wanted something staff would actually explore, not skim past.

## Who uses it

- **CEO / leadership**: reviews and town-halls
- **Sales & collections teams**: see their own part of the business in context

## Use case: how it works day to day

1. Open the page and orbit the factory. Taller machines mean more sales this year, and red means a higher overdue share.
2. Trucks on the road are the customers with the largest overdue balances. A truck's size reflects that customer's sales.
3. Click any object to open its card: sales YTD, growth vs last year, open orders, overdue share, and a one-line insight.

## What I built

- three.js scene generated from a single data spec (`D`): KPIs, metric definitions, slots and notes
- A generic mapping (fixtures / movers / terminals / actors), so the same engine can render other domains
- A diverging health colour scale and click-to-inspect cards

## Architecture

![Architecture](docs/images/architecture.png)

## How I delivered it (FDE approach)

- Built as a companion to the Customer 360 dashboard. It's the entry point that gets people curious, and the dashboard is where they go for the detail

## Outcome

- Gave leadership a shared mental model of the business (segments, customers, collectors, salespeople) that they could use in reviews

## Screenshots

**Click any machine, truck or worker for its card**

![Click any machine, truck or worker for its card](docs/images/card.png)

## Tech stack

three.js · ES modules · single HTML file

## Run it

```bash
python -m http.server 8000
# open http://localhost:8000
```

## About the data

Built for and used inside a mid-size manufacturer in the GCC. **Everything shown is demo data.** Companies, people, products, item codes and every figure are generated from scratch.

## Author

**Chitransh Meena** — Data Analyst working as a forward-deployed builder inside a manufacturing business: sitting with the people who run sales, the plant, procurement and finance, then shipping the tool that fixes their problem.

[GitHub](https://github.com/Chitransh1410) · [LinkedIn](https://www.linkedin.com/in/chitransh141) · [Portfolio](https://chitransh1410.github.io)
