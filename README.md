# DataLens

A spreadsheet-style viewer for reviewing Google Forms responses and other tabular data.

I built DataLens as a personal project because I wanted a faster way to scan form submissions, surface relevant answers, and keep the columns I cared about in view. Start with the spreadsheet linked to a Google Form, or import a CSV or Excel file directly.

- **Review responses.** Search across fields, sort and filter columns, and open a row to see its details.
- **Arrange the grid.** Show, hide, resize, or reorder columns and adjust row density.
- **Work with the data.** Edit cells, add columns, delete selected rows, and export an updated CSV. The Google Drive integration can import a Google Sheet and sync edits back to it.

Built with TypeScript, React, Vite, Tailwind CSS, and Motion. Papa Parse and SheetJS handle file imports. Express and the Google Auth Library support the optional Google Drive connection.

## Run locally

Use Node.js 24. Local CSV and Excel imports run in the browser and need no credentials.

```sh
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To build and preview the file viewer, run `npm run build` followed by `npm run preview`.

### Connect a Google Sheet

For direct import and sync, open the spreadsheet linked from the Google Form's **Responses** tab. Configure a Google Cloud OAuth web client with `http://localhost:3000/auth/callback` as an authorized redirect URI. Put `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_API_KEY` (for Google Picker), and `APP_URL=http://localhost:3000` in a local `.env` file using [`.env.example`](.env.example) as a reference. Restart the dev server, choose **Google Drive**, and select the response spreadsheet.

## Try it with sample responses

Save the following as `workshop-feedback.csv` and open it through **Local File**.

```csv
Workshop,Rating,Follow-up,Feedback
Web Prototyping,5,Pending,Share the starter project
Intro to SQL,4,Done,Add more practice queries
Web Prototyping,3,Done,Slow down the live walkthrough
```

Searching for **Web Prototyping** should leave two rows. Clear the search, filter **Follow-up** to **Pending**, and open the remaining row to see its feedback. Edit a cell and use **Export** to download the updated CSV.

There is no automated test suite. Run `npm run lint` for TypeScript checks, or use the sample above to exercise the import, filtering, editing, and export workflow.
