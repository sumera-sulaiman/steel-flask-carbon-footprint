# What does my steel flask cost the climate? A product carbon footprint in openLCA

I modelled the cradle-to-gate carbon footprint of a Milton Thermosteel 1 L flask, an everyday product, in openLCA. I wanted to see where the emissions come from and how much the answer depends on my assumptions.

![Carbon footprint of the steel flask, broken down by part](images/flask_footprint_infographic.png)

## Key findings

- **About 2.1 kg CO₂e per flask, cradle to gate.** That covers making the materials and manufacturing the flask, not transport, use or end of life.
- **The steel body is the biggest part, at 1.13 kg CO₂e (54%).** About 0.56 kg of steel, including about 10% lost as scrap in production.
- **Energy to make it comes close behind, at 0.94 kg CO₂e (45%).** About 2 kWh of electricity for forming, welding and creating the vacuum.
- **The plastic cap barely registers, at 0.04 kg CO₂e (2%).** 19 g of polypropylene.
- **2.1 kg is a lower bound.** The free ELCD database has no stainless steel and no Indian electricity grid, so I used regular steel as a stand-in and the European grid mix that ELCD has. With real stainless steel and India's grid, the footprint is closer to 3.7 kg.

## How much the assumptions matter

![Carbon receipt with scenario results](images/carbon_receipt.png)

| Scenario | kg CO₂e |
|---|---|
| Base case (regular steel, European grid) | 2.11 |
| Electricity −50% | 1.64 |
| Electricity +50% | 2.58 |
| Indian grid | 2.75 |
| Real stainless steel | 3.04 |
| Stainless steel and Indian grid | 3.68 |
| Stainless steel with low scrap content | 4.76 |

**What I learned:** for a metal product, the material choice and the electricity grid matter more than anything else, and a database gap can quietly push the result down. Saying clearly what the number leaves out is as important as the number itself.

## What I did

1. **Goal and scope.** One Milton Thermosteel 1 L flask (0.519 kg), cradle to gate
2. **Inventory.** Estimated the materials and energy from the product's weight and parts: steel body including production scrap, polypropylene cap and electricity for manufacturing
3. **Model.** Built the product system in openLCA with ELCD 3.2 datasets for steel, polypropylene and electricity
4. **Impact assessment.** Calculated climate impact with the IPCC 2021 method set up for ISO 14067
5. **Sensitivity.** Tested how the result changes with electricity use, the electricity grid and the type of steel. Since ELCD has no Indian grid or stainless steel datasets, I estimated those scenarios outside the model by adjusting the electricity and steel contributions.

## Files

| File | What it is |
|---|---|
| `data/openlca_results_milton_thermosteel_1l.xlsx` | The full results export from openLCA: setup, inventory, impacts and contributions by process |
| `data/contributions.csv` | The footprint split by process |
| `data/scenarios.csv` | The sensitivity scenarios |
| `images/flask_footprint_infographic.png` | Breakdown infographic |
| `images/carbon_receipt.png` | The "carbon receipt" with scenario results |

## Data and method

- **Software:** openLCA
- **Database:** ELCD 3.2 (GreenDelta version). Not included here because of its size; it is free to download from openLCA Nexus.
- **Impact method:** IPCC 2021 (ISO 14067)
- **Product information:** milton.in

## Limitations

- Regular hot-rolled steel stands in for stainless steel, and the European grid mix stands in for India's grid, because ELCD 3.2 has neither. So the base case underestimates the footprint
- The Indian grid and stainless steel scenarios are my estimates, not results from the openLCA model
- Material amounts and electricity use are my estimates from the product, not data from the manufacturer
- Cradle to gate only: no transport, use phase or end of life
- This is a learning project, not a verified product carbon footprint

## Tools

openLCA · ELCD 3.2 · IPCC 2021 · ISO 14067

---

*A self-directed learning project by Sumera Sulaiman S, MSc Science for Sustainable Development, Linköping University.*
