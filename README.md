# Plant-Room Graphics: BMS-Style HMI in Home Assistant (Design Stage)

**BMS graphics for the heating plant, built in Home Assistant: a schematic of the boiler, zone valves, cylinders and UFH plant with live values, states and alarms, designed to high-performance HMI principles (neutral backgrounds, colour reserved for abnormal states, consistent symbols and navigation), as a BMS graphics engineer would deliver.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-graphics%20HMI-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **Pages:** overview → boiler plant → DHW (2 cylinders) → UFH plant → zones (floor plans) → alarms.
> - **Live data:** temperatures, pressures, demands, boiler state, valve and pump states; FDD and alarm overlays.
> - **Standards:** grey/neutral palette; colour only for alarms and abnormal states; consistent symbols; units on every value; two-click navigation.
> - **Built with:** HA picture-elements over SVG schematics ⟨or a custom card; choose⟩.

**Portfolio position:** Management level · HMI/graphics. Data from: [plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [Evohome/RAMSES](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration) · [FDD](https://github.com/the-control-cabinet/fdd-rules-heating-plant) · [alarms](https://github.com/the-control-cabinet/alarm-and-trend-strategy)

---

## Documents

| Doc | Contents |
|---|---|
| [01 Graphics standards](docs/01-standards.md) | Palette, symbols, layout, navigation |
| [02 Page list](docs/02-pages.md) | Content per page |

## Roadmap
- [ ] Symbol library (SVG)
- [ ] Boiler-plant page first
- [ ] DHW and UFH pages
- [ ] Zone floor plans
- [ ] Alarm overlay from the FDD/alarm entities

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| HMI design | High-performance graphics principles |
| Plant schematics | Hydronic layout as live graphics |
| Usability | Consistent navigation and alarm presentation |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
