# Connect the app to Google Sheets (free, no API key)

This uses a **Google Apps Script Web App**, which is completely free and doesn't need any paid API key. It works by giving your app a private URL that writes rows into your Sheet whenever a result is saved.

## Step 1 — Create the Sheet
1. Go to [sheets.google.com](https://sheets.google.com) and create a new blank spreadsheet.
2. Name it something like **HR Assessment Results**.

## Step 2 — Add the script
1. In the Sheet, go to **Extensions → Apps Script**.
2. Delete anything in the editor and paste in the code below.
3. Click the **Save** icon (or Ctrl/Cmd+S).

```javascript
function doPost(e) {
  var sheet = getOrCreateSheet();
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    new Date(data.timestamp || new Date()),
    data.employeeId || '',
    data.employeeName || '',
    data.testName || '',
    data.phase || '',
    data.earned || 0,
    data.max || 0,
    data.percent || 0,
    data.status || '',
    data.id || ''
  ]);

  return ContentService
    .createTextOutput(JSON.stringify({ result: 'success' }))
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet(e) {
  return ContentService
    .createTextOutput('HR Assessment sync endpoint is running.')
    .setMimeType(ContentService.MimeType.TEXT);
}

function getOrCreateSheet() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('Results');
  if (!sheet) {
    sheet = ss.insertSheet('Results');
    sheet.appendRow([
      'Timestamp', 'Employee ID', 'Employee Name', 'Test', 'Phase',
      'Score', 'Max Score', 'Percent', 'Status', 'Record ID'
    ]);
  }
  return sheet;
}
```

## Step 3 — Deploy it as a Web App
1. Click **Deploy → New deployment**.
2. Click the gear icon next to "Select type" and choose **Web app**.
3. Set:
   - **Execute as:** Me
   - **Who has access:** Anyone
4. Click **Deploy**.
5. The first time, Google will ask you to authorize the script — click through the "Advanced" / "Go to project (unsafe)" prompts. This is expected for scripts you write yourself; it's not actually unsafe.
6. Copy the **Web app URL** it gives you (ends in `/exec`).

## Step 4 — Connect it in the app
1. Open the HR Assessment Checker app → **Settings**.
2. Paste the URL into **Apps Script Web App URL**.
3. Click **Save**, then **Sync Pending Now** to test it.
4. Check your Google Sheet — a new "Results" tab should now have a row.

## Notes
- This is entirely free — Apps Script has generous daily quotas that a small HR team won't come close to hitting.
- If you ever change the script code, you must create **another** deployment (Deploy → Manage deployments → Edit → New version) for changes to take effect on the same URL.
- Results saved while offline are queued in the browser and sent automatically next time the app detects you're online (or when you click "Sync Pending Now").
