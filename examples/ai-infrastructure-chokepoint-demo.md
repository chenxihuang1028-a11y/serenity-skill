# Demo: AI Infrastructure Chokepoint Research

This is an abbreviated example of the expected output style. Run the Skill with live web/search/filing tools for current company facts and ticker-level rankings.

## Prompt

```text
Use serenity-skill to deeply research AI infrastructure opportunities.
Give me a verdict card, map the value chain, build a constraint ladder,
rank the research queue, show the evidence ledger, and name the downgrade trigger for each top idea.
```

## Example answer shape

My first-pass view: optical interconnect and advanced packaging should sit at the front of the queue; data-center power is the second lane; thermal management needs stricter filtering. These areas sit closer to real deployment constraints than the broad AI application layer, and they are easier to verify through orders, capacity, qualification, margins, and customer commitments.

Constraint ladder:

1. Optical interconnect. AI clusters keep pushing bandwidth and power limits, so the market eventually has to care about lasers, optical engines, DSP/ASICs, testing, packaging, substrates, and qualified manufacturing capacity.
2. Advanced packaging. More compute density raises the value of substrate, interposer, bonding, inspection, test, and packaging capacity.
3. Data-center power. AI capex eventually turns into power delivery, transformers, switchgear, power modules, backup systems, and grid connection work.
4. Thermal management. Liquid cooling and high-density racks can create opportunities, but many suppliers can claim exposure.

The strongest candidates usually control one of those narrow layers and show real customer evidence behind the AI exposure. I would rank a company higher if it has customer qualification, capacity expansion tied to real demand, margin evidence, and a role that customers cannot easily replace.

I would put broad AI software and generic component stories lower in the first pass. They can still work as stocks, but they usually reveal less about the physical expansion constraint than equipment, materials, packaging, power, and qualification bottlenecks.

## Compact ranking example

| Priority | Constraint lane | Why now | Evidence to check first | Downgrade trigger |
|---:|---|---|---|---|
| 1 | Optical interconnect | Bandwidth and power limits force upgrades | customer qualification, capacity bookings, product ramps, margin change | customers delay CPO/LPO adoption or qualify many alternate suppliers |
| 2 | Advanced packaging | Compute density depends on packaging and test capacity | capex tied to customer demand, utilization, backlog, yield progress | capacity expands faster than demand or pricing power stays weak |
| 3 | Data-center power | AI buildout needs power delivery and grid hardware | orders, backlog, lead times, utility/hyperscaler projects | revenue growth already fully priced or supply catches up |
| 4 | Thermal management | Rack density creates cooling demand | design wins, revenue mix, customer qualification | competition makes the product commodity-like |

## Final research move

I would verify the top layer first. For optical interconnect, check current company filings, product qualification updates, customer or partner announcements, capacity expansion, gross margin, and whether revenue is moving from legacy business into the AI infrastructure chain. A company moves up the priority list when the evidence shows real customer urgency behind the AI language.
