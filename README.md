# Net Salary — UoP / B2B (Poland)

A modern web application for estimating and comparing monthly net income in Poland under two employment models:

* **Umowa o Pracę (UoP)** – Employment Contract
* **B2B (Self-employed)**

The application provides an instant comparison of estimated net salary, taxes, social contributions, and the financial advantage of one model over the other.

---

## Features

### UoP Calculation

* Monthly gross salary input
* Estimated deductions (~30%)
* Net salary estimation
* Conversion from PLN to EUR
* Clean summary card

### B2B Calculation

Supports the three main Polish ZUS regimes:

* **Ulga na Start** (0–6 months)
* **Mały ZUS** (6 months–2 years)
* **Standard ZUS** (after 2 years)

The calculation includes:

* 12% flat tax
* ZUS social contributions
* ZUS health contribution (4.9%)
* Accountant fee (InFakt)
* Estimated monthly net income
* PLN and EUR display

---

## Comparison

After calculation the application automatically:

* Determines which option provides the highest net income.
* Highlights the best option.
* Displays the monthly difference.
* Displays the percentage difference.
* Animates a visual comparison bar.

---

## Exchange Rate

The application automatically retrieves the latest PLN → EUR exchange rate.

If the API is unavailable, a fallback exchange rate is used automatically to guarantee uninterrupted operation.

---

## User Interface

Designed with a modern fintech-inspired aesthetic.

### Technologies

* HTML5
* Tailwind CSS
* Vanilla JavaScript
* Google Fonts

  * Inter
  * Space Grotesk
  * JetBrains Mono

### UI Highlights

* Dark theme
* Responsive layout
* Animated cards
* Live exchange-rate indicator
* Modern typography
* Mobile friendly
* Accessible focus states
* Reduced-motion support

---

## Calculation Logic

### UoP

Estimated as:

Net Salary = Gross Salary − Estimated Employment Deductions

(Current implementation assumes approximately 30% deductions.)

---

### B2B

The following are deducted from the gross amount:

* Flat tax (12%)
* ZUS social contribution
* ZUS health contribution
* Accountant fee

The resulting amount is displayed as the estimated monthly net income.

---

## Responsive Design

The application adapts to:

* Desktop
* Laptop
* Tablet
* Mobile devices

---

## Browser Compatibility

Compatible with modern browsers including:

* Google Chrome
* Microsoft Edge
* Firefox
* Safari

The application also removes the native number input spinner to provide a consistent user experience across browsers.

---

## Disclaimer

This calculator provides **estimated values only**.

Tax regulations, ZUS contributions, health insurance, accountant fees, and exchange rates may change over time.

Always verify calculations with an accountant or the official Polish tax authorities before making financial or employment decisions.

---

## Future Improvements

Potential enhancements include:

* Progressive tax calculations
* Different taxation methods (Linear, Scale, Ryczałt)
* Tax reliefs and deductions
* Remove incoherences

---

## License

This project is provided for educational and estimation purposes.

No warranty is provided regarding the accuracy of tax calculations.
