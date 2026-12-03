# Roster upload: test files and expected results

All names and emails are fake (example.com). Use a fresh test course for each file unless noted.
In every case where students are added, the manual "add student" option must still work.

| # | File | What it tests | Expected result |
|---|------|---------------|-----------------|
| 01 | 01-hebrew-headers.csv | Hebrew headers (שם, אימייל), UTF-8 with BOM | Header skipped. 5 students added, Hebrew names display correctly |
| 02 | 02-english-headers.csv | English headers (Name, Email) | Header skipped. 5 students added |
| 03 | 03-no-headers.csv | No header row | No row is skipped as a header. 5 students added (first row is a student, not lost) |
| 04 | 04-email-first-reversed.csv | Email column before name column | 5 students, each name matched to the right email |
| 05 | 05-semicolon-separator.csv | Semicolon separator (Hebrew Excel style) | 5 students added, name and email in the right fields |
| 06 | 06-excel-first-last-hebrew.xlsx | Excel, separate first and last name, Hebrew headers | 5 students, names joined as "First Last" (e.g. דנה כהן) |
| 07 | 07-first-last-english.csv | Separate first and last name, English headers | 5 students, names joined |
| 08 | 08-excel-extra-columns.xlsx | Extra columns: ID number, phone, notes | 5 students. ID numbers, phones and notes are NOT read or stored anywhere |
| 09 | 09-messy-duplicates-invalid.csv | Spaces, uppercase email, empty row, duplicate, invalid email, missing email | 5 added (Dana, Yossi, Omar, Anna, Michal), emails trimmed and lowercase. Skipped: 1 duplicate (DANA.COHEN...), 1 invalid email, 1 missing email. The empty row is ignored. Preview shows reasons |
| 10 | 10-excel-two-sheets.xlsx | Two sheets | Only the first sheet is read: 3 students (sheet1.a, .b, .c). Nobody from sheet 2 |
| 11 | 11-no-email-column.csv | No email column at all | Clear error message, nobody is added |
| 12 | 12-first-last-no-headers.csv | First + last name, email, no header | 5 students; ideally names joined. The preview lets you catch a wrong guess |
| 13 | 13-header-only-empty.csv | Header row only, no students | Clear message that no students were found, nothing added, no crash |
| 14 | 14-hebrew-no-bom.csv | Hebrew in UTF-8 without BOM | 5 students, Hebrew shows correctly (no garbled characters) |
| 15 | 15-overlap-with-file-02.csv | Run AFTER file 02 in the same course | 3 added (new.one, new.two, new.three). 2 skipped as already in the course (Dana, Omar) |
| 16 | 16-large-120-students.csv | 120 students | 120 added, reasonable speed, summary shows 120 |

Also check after the change (nothing else should have changed):
- Manual "add student" still works.
- Lecturer / student roles, check-in with QR and code, polls, comments and both exports behave as before.
- A student added by upload can log in with the uploaded email.
