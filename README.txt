PLB — PILOT LOGBOOK v2.0.2
Private personal logbook / trial build

UPDATE EXISTING GITHUB PAGES
1. In the existing Pilot-Logbook app, go to Print & Data > Backup JSON.
   Save the backup locally before you change anything.
2. Extract this ZIP. In the EXISTING Pilot-Logbook repository, select
   Add file > Upload files. Upload the files directly to the repository
   root (not into a subfolder). Commit to the same deployment branch.
   Do not create a new repository or change the GitHub Pages URL.
3. Wait for GitHub Pages deployment. Close and reopen the installed app
   or refresh the existing browser tab while online until v2.0.2 appears.
   The service worker installs a new cache; open once online before
   using offline. Do not clear Safari/browser website data.
4. Verify the original flight records and opening balance are present.
   Use Restore backup only if needed (it replaces current records).
5. Do not upload a flight report, backup JSON or real exported PDF to
   GitHub. The app contains no personal flight records.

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
- Flight number has a fixed GA prefix. Enter the number only; a pasted
  full GA flight number is normalized. It remains optional.
- Registration has a fixed PK- prefix. Enter three letters, automatically
  uppercase (e.g. GIA -> PK-GIA). A pasted complete PK- registration
  is accepted. Existing non-standard imported registrations remain
  editable without forcing them into the three-letter format.
- Departure and arrival codes also convert to uppercase automatically.
- The existing local-storage key, v1 JSON schema and CSV format are
  retained for compatibility. Flight numbers remain normalized suffixes
  internally and in CSV; the logbook displays GA with the number.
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
- Physical PDF typography: Aptos Regular/Bold (when installed), otherwise
  Helvetica Regular/Bold. All headers/totals use Bold; the data uses Regular.
- Aptos setup is optional and one-time per device/browser: Print & Data >
  PDF font — Aptos setup. Download the official Microsoft Aptos Fonts
  4.40 package from https://www.microsoft.com/en-us/download/details.aspx?id=106087,
  extract it, select Aptos.ttf and Aptos-Bold.ttf together and click
  Install Aptos. Verified original font files are stored locally and
  embedded in the physical PDF so the printer need not install Aptos.
  The font files are not part of this source ZIP or uploaded to GitHub.
  Legacy A4 remains unchanged. If local font storage is unavailable, the
  font is available for the current session only.
- Physical book open spread: 400 x 170 mm, 190 mm usable region per
  side, 20 mm binding zone (10 mm each side of the center fold).
  A 5 mm outer margin is retained; column widths are estimated from
  the reference photographs. Print at Actual size / 100% on A3 or larger.
- Separate pages: 200 x 170 mm per physical leaf, matching the same
  spread geometry. PDF order is even-numbered left page then odd-numbered
  right page. Print actual size on A4 or larger, trim/position as needed.
- Legacy A4 landscape remains available (22 rows/page; duplex short edge).
- Select the month range and, for physical formats, the first even left
  page number. Each month begins a new spread, including NIL months.
  Physical spreads accommodate 30 flight rows. Extra records continue
  on the next paired spread for that month.
- Left: date, type of aircraft, registration, route. Right: Day and
  Night 1st/2nd pilot, Instrument (Actual/Sim.), Day/Night takeoff and
  landing, CAT II/III. No 3rd pilot columns. Hours/minutes are divided
  by dashed rules. Simulator and CAT II/III fields remain blank because
  the v1 data model does not record these values.
- The left Total row shows the spread flight time (HH:MM); the right
  Total row shows the corresponding subtotals. Footer shows brought
  forward and grand total; on continuation spreads, it also shows the
  running/final monthly total. Brought forward
  includes opening balance plus earlier stored records.
- Chief Pilot signature line retained. The new physical format follows
  the book and omits the logo; the legacy A4 format retains it.
- Review all provisional/exception records before printing or signing.
- Check a 100% test print against the physical book before certification.

DATA
- Local storage only; no server syncing. JSON backup/restore contains all
  records and opening balance. CSV is an exchange export (not full backup).
  Keep backups before clearing data, reinstalling or changing devices.
- Monthly clear and all clear require confirmation.

VALIDATION OF V2.0
- JavaScript syntax and Node VM/DOM-mock tests passed: prefix and case
  normalization, manual save and edit, v1 JSON compatibility, opening
  balance, 30-row continuation, NIL month and carry-forward totals.
- Generated PDFs verified at 400 x 170 mm and 200 x 170 mm; left/right
  row alignment, sample content and monthly/cumulative totals inspected.
- Actual browser/iPhone installation, cache migration and physical
  printer alignment still need confirmation on the user's device.
- No personal records or demo PDF included in this source ZIP.
