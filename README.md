# AI Supply Chain Rerouting

An AI-driven contingency rerouting app for China–Malaysia shipments. When a port is congested or an incident delays cargo, it recommends faster alternative routes (other ports, carriers or partial air freight) and shows them on a map with updated ETAs, time saved, cost and model confidence.

EY Young Technology Professional Challenge (YTPC) 2025 team project. 

🏆 Top 15 Semi-Finalist.


My role was **Strategic Lead**: I came up with the Malaysia–China trade rerouting idea.


**Tech stack:** SAP Build Apps (low-code), LLM, rule-based optimisation, Google Maps API, searoute API

![App](app_screenshot.png)

## How It Works
![Workflow](workflow.png)

1. **Input:** delayed shipments from China (ship ID, origin port, Malaysian destination, goods, delay and reason).
2. **Process:** an LLM turns the input into structured parameters. Rule-based optimisation then decides the reroute, for example by moving to a nearby port when congestion passes a threshold, or adding partial air transport when the delay is too long.
3. **Output:** a route map with the suggested paths and ETAs, plus the reroute reason, time saved, cost and model confidence.

**Simulated impact:** average delay cut from 10 to 5 days, about RM 0.8 million saved per shipment, and 40% less CO₂ from idle ships.

## Files
| File | Purpose |
|---|---|
| `sap_build_apps.mtar` | SAP Build Apps project export (frontend) |
| `app_screenshot.png` | Reroute recommendation screen |
| `workflow.png` | System workflow |

## Run
In SAP Build Apps, import `sap_build_apps.mtar`. Then replace `YOUR_GOOGLE_MAPS_API_KEY` and `YOUR_SEAROUTE_API_URL` in the map component with your own values.
