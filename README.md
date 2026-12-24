# PayScaleX: Salary Hike Visualizer

Compare salary hikes side by side and see what each one means for your monthly pay. Built for Indian salaries, with amounts in rupees, lakhs and LPA.

**[Open the live app](https://rohan-payscale.vercel.app/)**

![PayScaleX dashboard comparing hikes on a current CTC of ₹8,00,000](images/dashboard.png)

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [How to use it](#how-to-use-it)
- [How the numbers are calculated](#how-the-numbers-are-calculated)
- [Tech stack](#tech-stack)
- [Run it locally](#run-it-locally)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Author](#author)

## Features

- **Two-way calculation:** enter a hike percentage to get the new CTC, or enter an offered CTC to get the hike percentage.
- **Side-by-side comparison:** starts with 30%, 50%, 70%, 90% and 100% hikes. You can add your own, remove any, and sort the list.
- **Two pay views:** switch between gross monthly pay and a quick estimate of in-hand pay.
- **Charts:** monthly pay before and after, annual CTC against hike percentage, and a breakdown of the selected offer.
- **Copy summary:** copies the whole comparison as plain text, ready to paste into a message or notes.
- **Works on mobile:** the comparison table becomes stacked cards on small screens.
- **Private:** calculations run in your browser. The app has no sign-up or backend, and doesn't save the figures you enter.

## Screenshots

### Charts

![Charts showing monthly pay before and after, annual CTC by hike, and the selected offer split](images/charts.png)

### Estimated in-hand view

![Dashboard switched to the estimated in-hand view](images/in-hand-view.png)

### Mobile

<img src="images/mobile.png" alt="PayScaleX on a mobile-width screen" width="300">

## How to use it

1. Enter your current annual CTC, or pick one of the quick amounts.
2. Choose a hike with the buttons, the slider or the **Hike %** box. If you already have an offer, type it into **New Annual CTC** instead.
3. Select **+ Add** to include a custom hike in the comparison.
4. Switch between **Gross CTC** and **Est. In-Hand** to change the monthly view.
5. Select **Copy Summary** to share the results, or **Reset** to start again.

## How the numbers are calculated

| Value | Formula |
| --- | --- |
| New annual CTC | Current CTC × (1 + hike % ÷ 100) |
| Hike % | (New CTC − current CTC) ÷ current CTC × 100 |
| Gross monthly pay | Annual CTC ÷ 12 |
| Estimated in-hand monthly pay | Annual CTC ÷ 14 |

**Example:** moving from ₹8,00,000 to ₹11,40,000 is a 42.5% hike.

| View | Before | After | Monthly increase |
| --- | ---: | ---: | ---: |
| Gross CTC | ₹66,667 | ₹95,000 | ₹28,333 |
| Est. in-hand | ₹57,143 | ₹81,429 | ₹24,286 |

> [!IMPORTANT]
> The in-hand figure is a rule of thumb, not a tax calculation. It doesn't work out income tax slabs, provident fund, professional tax, bonuses or variable pay. Check your offer letter or payslip before making a decision.

## Tech stack

- HTML and vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [Chart.js](https://www.chartjs.org/) for charts
- [Lucide](https://lucide.dev/) for icons
- [Vercel](https://vercel.com/) for hosting

The libraries load from CDNs, so there is nothing to install or build.

## Run it locally

You need a browser and an internet connection.

```bash
git clone https://github.com/aytid/Salary-Hike-Visualizer.git
cd Salary-Hike-Visualizer
```

Open `index.html` in your browser. If you have Python 3 and prefer a local server, run:

```bash
python3 -m http.server 8000
```

Then go to <http://localhost:8000>.

## Project structure

```text
Salary-Hike-Visualizer/
├── images/        README screenshots
├── index.html     The whole app: markup, styles and logic
├── verson.json    Hosting settings
└── README.md
```

## Limitations

- In-hand pay is a flat estimate that ignores tax slabs and individual deductions.
- The slider stops at 150%. Type a higher value into the **Hike %** box if you need one.
- Comparisons are lost when you refresh the page.

## Author

Made by [Rohan Aditya](https://www.linkedin.com/in/rohan-aditya-thirumala-6b8228264/). Found a bug or have an idea? [Open an issue](https://github.com/aytid/Salary-Hike-Visualizer/issues).
