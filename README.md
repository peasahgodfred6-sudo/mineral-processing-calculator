# Mineral Processing Calculator

A web app with 18 engineering calculators that follow a gold mine flowsheet, from blasting in the pit to the tailings dam. It also includes a time model for availability, utilisation and OEE.

**Live app:** https://peasahgodfred6-sudo.github.io/mineral-processing-calculator/

![Mineral Processing Calculator](screenshot.png)

## Features

- **18 unit calculators** in flowsheet order, grouped into Mine, Comminution, Recovery, Gold room, Tailings and Performance
- **Live results:** values update as you type, and each calculator shows the formula it uses
- **PDF reports:** save one unit, or the whole flowsheet with a summary table, as a formatted PDF
- **Saved inputs:** your last values stay in the browser between visits
- **Responsive design** for phone and desktop, with light and dark themes. It can be added to the iPhone Home Screen as "Mine Calc".

## Calculators

| Section | Unit | What it calculates |
|---|---|---|
| Mine | Blasting | Blast design and powder factor |
| Mine | Haulage | Truck fleet size |
| Comminution | Crushing | Crushing rate and energy |
| Comminution | Screening | Screen efficiency |
| Comminution | Milling | Ball mill energy (Bond) and critical speed |
| Comminution | Cyclones | Circulating load |
| Recovery | Gravity | Two-product gravity recovery |
| Recovery | Thickener | Thickener sizing and water recovery |
| Recovery | Pulp | Pulp density and % solids |
| Recovery | Leach | Cyanide addition and residence time |
| Recovery | CIL | Carbon loading in CIL |
| Gold room | Elution | Carbon stripping |
| Gold room | Electrowinning | Gold deposition |
| Gold room | Smelting | Smelting and doré |
| Gold room | Production | Gold production |
| Tailings | Detox | Cyanide destruction (SO₂/air) |
| Tailings | Tailings dam | Tailings storage facility life |
| Performance | Time model | Scheduled operating time, availability, utilisation and OEE |

## Tech

The app is a single HTML file with plain HTML, CSS and JavaScript and no build step. PDF export uses [jsPDF](https://github.com/parallax/jsPDF).

## Run locally

Clone the repository and open `index.html` in a browser, or serve the folder:

```bash
python -m http.server
```

## Author

**Peasah Godfred**, B.Sc. Metallurgical Engineering, KNUST, Kumasi, Ghana

## Disclaimer

These calculators are for education and quick estimates. Check results against site data and engineering standards before using them for design or operating decisions.

## Licence

MIT. See [LICENSE](LICENSE).
