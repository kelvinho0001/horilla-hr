# Biometric attendance (attendance_processing)

Attendance now lives on **Horilla's own Attendance > Attendances page**. This app only turns biometric punches into
ordinary Horilla attendance records.

```
device .dat file -> Biometric Import (upload, map IDs) -> Biometric Attendance > "Add punches to Attendances"
   -> Attendance > Attendances (Validate tab: validate in bulk, edit, add by hand) -> Payroll counts validated days
```

## What "Add punches to Attendances" does
For the chosen date range (any dates, or whole months; max 93 days; optionally one department / worker category) it creates
**one ordinary Horilla attendance record per worker per day** for every valid punch that has no record yet:
check-in = first punch of the day; check-out only when a later punch is at least an hour after the first.
It never touches an existing record (validated, edited or added by hand), so you can run it again after every upload.

* The day is the **Africa/Lagos calendar date** of the punch. Any number of punches in a day is one day.
* Days before the worker's joining date or after the contract end date are ignored; future days are never added.
* Only workers with a verified biometric mapping are processed.

## Attendance rules (windows)
A rule lists the time-of-day **windows** in which a punch counts, e.g. night shift `00:00-09:00` and afternoon shift `14:00-20:00`
(Attendance > Biometric Attendance > Attendance rules). The most specific rule wins: worker, worker category, department, shift,
everyone. With no rule any punch time counts. Punches outside every window, or punches in two different windows on one day, are **not added**;
they show as red dots ("needs attention"). Open the day to see the punches and **Add to Attendances anyway** if it is genuine.

## Validating (Horilla's own page)
Attendance > Attendances has the **Validate Attendances** tab (waiting), **Validated Attendances**, and **OT Attendances**.
Select records and validate them in bulk. **Payroll counts validated days only**; waiting days are flagged on the payroll line.
You can also create attendance there by hand (Create); once validated it counts like any other day.

**OT Attendances** is Horilla's overtime tab: validated records whose worked hours exceed the shift minimum. Casual workers who punch once a day
have no worked hours, so it stays empty. The payroll sheet does not use overtime.

## Overview grid (Biometric Attendance)
One row per worker, one column per day plus a column per 7 days (Wk1..): green = validated, amber = waiting for validation,
red = needs attention. Totals and filters (dates or months, department, worker category, "only workers needing attention").

## Roles
* **HR Officer / HR-Payroll Approver**: process punches, validate in Horilla (they carry Horilla's `view/add/change attendance`), rules (Approver edits).
* Approver edits rules; Accountant and Management can only view attendance.
* Assign roles per company (Horilla applies a group's permissions only in companies where the user holds that group).

## What changed from the first version
The separate daily-attendance table, weekly approval/lock, reopen and correction audit were removed in favour of Horilla's own validation.
The raw punches are untouched. If you had already approved attendance in the old screens, run **Add punches to Attendances** again for that range
and validate in Horilla.

## Night shifts: which day does a punch count for?

A punch normally counts for the **calendar date it was made on**. A night shift that starts in the evening and is marked the next morning would then land on the wrong day, so a window may **run overnight**.

Example for Groundnut Selecting (Attendance rules > window rows):

| Window | Meaning |
|---|---|
| `12:00 – 18:00` | Day shift. A 4pm mark on the 25th counts for the 25th. |
| `19:00 – 09:00` | Night shift (ends next morning). A 7pm mark on the 25th **and** a 4am mark on the 26th both count for the **25th**, as one day. |

- An overnight window is one whose end time is earlier than its start time. The rules page shows it as "(ends next morning)".
- A night worker's 7pm and 4am marks are one shift, not "two shifts in one day".
- Windows must not overlap, including across midnight (the form refuses `19:00-09:00` together with `05:00-10:00`).
- Keep the windows free of gaps that matter: a punch outside every window is flagged "needs attention", not counted.
- Old `00:00 – 09:00` windows still mean the calendar day. Change them to `19:00 – 09:00` for night-shift rules.

**Period ends.** A night shift that starts on the last day of a period finishes the next morning, so download the device data **one day past the period end** (for a period ending on the 26th, download through the 27th). That morning's punches count for the 26th and the 27th's own day shift is left for the next period.

## Many days "needing attention"? Check which rule applies, then use the bulk buttons

A day is flagged when a punch is outside every window of the rule that applies to that worker, or when it falls in two different windows (two shifts) on one day.

**Which rule applies:** the most specific one wins: worker, then worker category, then department, then shift, then everyone. **Several rules at the same level add their windows together**, so a "Day" rule (`15:00–19:00`) and a "Night" rule (`01:00–07:00`) both at "Everyone" work as one set of windows.

Common cause of a long flag list: workers **rotate between day and night weeks**, but a rule attached to their (single) Horilla **shift** only holds one of the two windows. Put **both windows** in the rule that applies to rotating workers (for example a rule for "Everyone" or for their department), or put one rule per shift at the same level.

To see what happened for one worker-day, open it from the review grid. The page lists each punch as inside/outside a window and names the **rule and windows used**.

Bulk buttons on **Biometric attendance** (for the selected dates and filters):
- **Add all N needing attention**: adds every flagged day that has punches to Attendance > Attendances (waiting for validation). Asks for confirmation first.
- **Validate all N waiting**: validates every waiting attendance in the range (the same flag as Horilla's Validate). Payroll counts only validated days, so this is the last step before calculating payroll.
