PLB — PILOT LOGBOOK v1.0
Private personal logbook / trial build

INSTALL ON GITHUB PAGES
1. Create a NEW repository named PLB (do not replace ITL).
2. Upload the files in this ZIP directly into its root (not inside a folder).
3. Settings > Pages > Deploy from a branch > main / (root) > Save.
4. Open the Pages URL after deployment. On iPhone use Safari > Share >
   Add to Home Screen. Reopen once online; the app will then cache offline.
5. Do not upload your actual spreadsheet, backup JSON or exported PDF
   to the repository. The app itself contains no personal flight records.
   The Garuda/SkyTeam print logo is included from the supplied asset.

MANUAL ENTRY
- Flight date is the date used for reporting. Enter the actual calendar date
  for each time event, including next-day or previous-day arrivals.
- Hours and minutes are independent scrolling selections; UTC is default.
  Local uses airport time zones for departure/arrival, with optional explicit
  UTC offsets for unknown airports or ambiguous daylight-saving times.
- Block off to block on = actual FT. Takeoff to landing = airborne time.
  Credited FT and instrument: 2 crew full, 3 crew 2/3, 4 crew 1/2,
  rounded up to the next whole minute for each flight. This is the agreed
  calculation rule, not an independently certified aviation regulation.
- For 3/4 crew choose 1st (active) or 2nd (enlarged); enter credited NIGHT
  time only; day = credited FT minus night. Takeoff/landing event counts
  are selected manually (none/day/night).
- Flight number is optional but recommended for duplicate detection.
  Logbook > Edit allows corrections and deletion.

IMPORT
- Garuda XLSX / CSV: report columns DEP DATE, A/C REG, FLT NO, DEP STN,
  ATD, ARV STN, ATA, FLT HOUR, DAY HOUR, NIGHT HOUR, INST TIME, PILOT STS,
  TO, LD, ENLARGED. Existing credited times are never scaled again.
- F/S maps to 1st/2nd pilot. ENLARGED Y is preserved separately.
  Missing status is assigned to first pilot and marked for review.
- Signed source durations remain signed and marked for review. Missing
  event indicators remain zero; no events are fabricated.
- Registration PK-GIA through PK-GIK inferred B777-300ER if source lacks type.
  Verify type; other unknown types are flagged. Aircraft type is editable.
- Possible duplicates are skipped; consult the import preview and check
  rejected/duplicate rows. Manual duplicate save requires confirmation.
- Legacy .xls is not supported; save as .xlsx or CSV first. If an older browser
  cannot unzip XLSX, CSV works without a decompression API.
- Garuda report period (when present) retains NIL months before/after flights.

PRINT
- Select month range; each new month begins a new page, including NIL.
  Over 22 flights in a month creates continuation pages.
- Brought forward includes opening balance plus records before selected
  period. Set opening balance ONLY for hours not stored in the app.
- Download PDF, landscape A4, actual size, duplex flip on short edge.
  Confirm paper direction in printer driver; PDF carries duplex preference.
- Only Chief Pilot signature line; no identifying/account information.
  Flight number, event clock times and review markers are not printed.
  Review all provisional/exception records before signing.

DATA
- Local storage only; no server syncing. JSON backup/restore contains all
  records and opening balance. CSV is an exchange export (not full backup).
  Keep backups before clearing data, reinstalling or changing devices.
- Monthly clear and all clear require confirmation.

VALIDATION OF TRIAL BUILD
- JavaScript syntax checked and functions tested with Node VM / DOM mocks.
- Garuda sample XLSX was parsed directly: all 716 records, no rejected rows;
  time totals matched source. Duplicate detection and manual 2/3/4 calculations,
  minute ceiling, overnight LT conversion and JSON validation passed.
- 138-page generated PDF: matched the approved v0.5 baseline across all
  138 monthly titles and rollforward totals, including 14 NIL months.
- Browser / actual iPhone rendering and installation must still be tested.
  No personal record data or test PDF is included in this ZIP.
