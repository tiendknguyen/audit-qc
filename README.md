# Audit Automation POC: Termination Control

A single-page HTML proof of concept. It tests whether terminated employees (Workday) have their access removed from Active Directory, Salesforce and AWS within **45 business days**.

## Run it
Open `index.html` in any modern browser. No install or server needed.

## Demo flow
1. **Overview**: review parameters, click **Run test**. See KPIs, chart and results by system.
2. **Population**: every termination per system; filter, search, export CSV.
3. **Exceptions**: set a status and comment for each.
4. **Workpaper & Sign-off**: conclusion, preparer then reviewer sign-off, export or print.
5. **Approach & Value**: leadership value tiles, data flow, rule logic and roadmap for engineering.

Use **Reset demo** (top right) to clear saved comments and sign-offs before presenting.

## Slides
Open `slides.html`: slide 1 for leadership, slide 2 for engineering. Use arrow keys; press P to print or save as PDF.

## Notes
- All data is mock and generated in the browser. Nothing is sent anywhere.
- Review comments and sign-offs are stored in your browser's `localStorage`.
- Value figures on the Approach tab are illustrative; replace them with your own baseline.
- Design choices and open questions are in [DECISIONS.md](DECISIONS.md).
