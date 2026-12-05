# PaisaParivaar — Family Budget Dashboard

PaisaParivaar is a friendly family-budget dashboard prototype. It brings a household’s monthly budget, spending, transactions, and savings goals into one place to make money easier to review and discuss together.

The name combines **Paisa** (money) and **Parivaar** (family).

## Features

- Monthly budget snapshot with income, spending, and remaining balance
- Overview cards for income, expenses, savings, and spending categories
- CSS animated flip cards that reveal extra details on hover or keyboard focus
- CSS pie charts for budget usage and savings-goal progress
- Sample recent transactions with categories and dates
- Progress bars for an emergency fund and a family trip
- A sample spending suggestion to encourage mindful spending
- December 2026 month picker
- Family illustration and a family-focused planning message
- Responsive layout for desktop, tablet, and mobile screens
- In-page navigation and expandable notes

## Built with

- HTML5 for the page structure and content
- CSS3 for the purple theme, layouts, responsive behavior, charts, progress bars, and flip-card animation

This prototype does not use JavaScript, a framework, or a database.

## Run locally

1. Download or clone this repository.
2. Open the `outputs/paisa-parivaar` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

Keep the image in the path below so it appears on the page:

```text
assets/images/paisaparivaar.png
```

## Project structure

```text
paisa-parivaar/
├── index.html
├── README.md
├── COMPETITION_NOTES.md
├── css/
│   └── style.css
└── assets/
    └── images/
        └── paisaparivaar.png
```

## Workflow

1. Select a month using the month picker.
2. Review the monthly budget snapshot.
3. Look over spending categories and recent transactions.
4. Check progress toward savings goals.
5. Read the spending suggestion and discuss the family’s next money priorities.

## Prototype limitations

This is a visual front-end prototype. The displayed amounts, transactions, chart percentages, and goal progress are sample content. Choosing a different month does not update the dashboard. The suggestion is example text and does not detect unusual spending. The page does not accept or save real expenses, recalculate totals, or provide accounts or an AI assistant.

Those capabilities would need JavaScript and a data-storage solution beyond this HTML/CSS-only version.

## Competition notes

See [`COMPETITION_NOTES.md`](COMPETITION_NOTES.md) for the project explanation, HTML and CSS concepts, presentation script, and sample questions and answers.
