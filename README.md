# Lender comparison worksheet

A single-page worksheet for comparing mortgage lenders on equal terms.

- **New quote:** enter a lender's rate, points, credits, fees, rate lock, and broker pay. Dollar and percent fields stay in sync. Totals update as you type.
- **Questions to ask:** a 23-item checklist with a field for each lender's answer.
- **Saved lenders:** every saved lender appears side by side. The best value in each row is highlighted, and a shared "years you will keep the loan" slider keeps the comparison fair.
- **Reports:** download one lender as a Markdown file, or all lenders as one comparison file. A JSON backup and restore is on the Saved lenders page.

Everything runs in the browser. Nothing is sent anywhere. Saved lenders are stored in this browser's local storage, so download a backup before clearing browser data.

## Run it

Open `index.html`, or serve the folder with any static server.

## How costs are calculated

- Total cost of borrowing = lender costs at closing + interest paid over the chosen number of years.
- Lender costs = fees + discount points + broker fee (if you pay it) + lock and float-down fees - lender credits.
- Third-party costs (appraisal, title) are recorded but left out of the comparison, since they are the same at every lender.
- Points break-even = cost of points / monthly payment saved versus the par rate.

These are estimates from the numbers you enter. Confirm everything against each lender's written Loan Estimate.
