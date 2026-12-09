# Plant-Room Graphics: BMS-Style HMI in Home Assistant
**BMS graphics for the heating plant, built in Home Assistant: a schematic of the boiler, zone valves, cylinders and UFH plant with live values, states and alarms, designed to high-performance HMI principles (neutral backgrounds, colour reserved for abnormal states, consistent symbols and navigation), as a BMS graphics engineer would deliver.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-graphics%20HMI-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **Pages:** overview → boiler plant → DHW (2 cylinders) → UFH plant → zones (floor plans) → alarms.
> - **Live data:** temperatures, pressures, demands, boiler state, valve and pump states; FDD and alarm overlays.
> - **Standards:** grey/neutral palette; colour only for alarms and abnormal states; consistent symbols; units on every value; two-click navigation.
> - **Built with:** HA picture-elements over SVG schematics ⟨or a custom card; choose⟩.
>
> **Where it stands (9 Dec 2026):** design stage: graphics standards and page list written, boiler-page data live in HA; the symbol library and pages are next to build.

**Portfolio position:** Management level · HMI/graphics. Data from: [plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [Evohome/RAMSES](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration) · [FDD](https://github.com/the-control-cabinet/fdd-rules-heating-plant) · [alarms](https://github.com/the-control-cabinet/alarm-and-trend-strategy)

---

## Status at a glance

| Item | Status |
|---|---|
| Graphics standards (palette, symbols, values, navigation) | ✅ Written ([doc 01](docs/01-standards.md)) |
| Page list and content per page | ✅ Written ([doc 02](docs/02-pages.md)) |
| Data sources for the boiler page (flow/return NTCs, pressure, RAMSES-II relay states) | ✅ Live in Home Assistant |
| Symbol library (SVG), boiler page, DHW and UFH pages, zone plans, alarm overlay | ⏳ To build |

## Why high-performance graphics

Most home dashboards are the opposite of a good BMS head end: bright colours everywhere, animated icons, numbers without units, and alarms that look like everything else. Operators of real plant learned (the hard way, in process control) that **colour should mean "abnormal"**, so a normal plant page is calm and grey and the one red item is impossible to miss. This project applies those principles, the same ones behind ISA-101 and the "high-performance HMI" approach, to the house's heating plant.

| Principle | What it means on these pages |
|---|---|
| **Colour = abnormal** | Normal plant in greys; red/amber only for alarms, always with a text label (never colour alone) |
| **Data, not decoration** | No 3D, gradients or animated pumps; a running pump is a subtle fill |
| **Values in context** | Every value with units and, where useful, its normal band (e.g. pressure 1.0-2.0 bar) |
| **Consistent symbols** | One library: boiler, pump, 2-port valve, cylinder, sensor, at fixed sizes |
| **Shallow navigation** | Every page within two clicks; breadcrumb on each page |
| **Alarms where the fault is** | The alarm overlay sits on the equipment it belongs to, and on the alarm page by priority |

## Page hierarchy

```mermaid
flowchart TB
    O["Overview<br/>plant summary · active alarms · outdoor temp"] --> B["Boiler plant<br/>flow / return · pressure · state · demands"]
    O --> D["DHW<br/>2 cylinders · outlet temps · valves · tundish"]
    O --> U["UFH plant<br/>mixing valve · pump · mixed flow / return"]
    O --> Z["Zones<br/>floor plans · temp vs setpoint · demand"]
    O --> A["Alarms<br/>active and recent, by priority"]
```

## What each page will show (from the points that exist today)

| Page | Live now | To come |
|---|---|---|
| **Boiler plant** | Flow and return temperatures (filtered NTCs), ΔT, system pressure, every BDR91 relay state from RAMSES-II | Boiler current and derived state (Off, Idle, Pump, Ignition, Firing, Overrun), opto demand inputs, OpenTherm values |
| **DHW** | Cylinder sensor temperatures and relay demand (RAMSES-II) | Outlet temperatures, inlet pressures, valve drive (opto), tundish plates |
| **UFH plant** | UFH relay state, zone demands (HCC80R via RAMSES-II) | Pump current, mixed flow/return |
| **Zones** | 18 zone temperatures, setpoints and heat demand (two Evohome controllers) | Floor-plan layout |
| **Alarms** | Plant alerts already in HA | Priorities and overlays from the [alarm register](https://github.com/the-control-cabinet/alarm-and-trend-strategy) and [FDD rules](https://github.com/the-control-cabinet/fdd-rules-heating-plant) |

## Design decisions

- **SVG schematics with HA overlays** (picture-elements or a custom card): the schematic is drawn once, values and states are overlaid, so the drawing can be reviewed like a P&ID.
- **Points by meaning, not name:** the pages are designed to bind to the [semantic tag model](https://github.com/the-control-cabinet/haystack-semantic-tagging) (e.g. "temp sensor on equip boiler"), so renaming an entity doesn't break a graphic.
- **Boiler page first:** it has the richest live data and exercises every symbol type.

## Acceptance tests (planned)

| Test | Pass when |
|---|---|
| Normal plant | No saturated colour anywhere on the overview |
| Induced alarm (e.g. low pressure simulated) | Red label on the equipment and on the alarm page within the alarm's delay |
| Stale data | The value shows a stale marker, not the last good number |
| Navigation | Any page reached in ≤ 2 clicks from the overview |
| Readability | Every value has units; temperatures to 1 decimal |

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
