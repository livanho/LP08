# Learning Practice: Defect Management

## Topics

- Defect identification
- Defect reports
- Severity and priority
- Defect status
- Defect tracking
- Root cause and process improvement

## Learning Objectives

- Identify when an actual result differs from an expected result.
- Distinguish between a product defect, test issue, and requested change.
- Write a clear and reproducible defect report.
- Assign an appropriate severity, priority, and status.
- Track a defect through retesting and closure.
- Identify possible causes and process improvements.

## The Product

The North Vacation Booking application allows users to create and view reservations.

The requirements state:

- A reservation may include 1–12 guests.
- A reservation may last 1–31 nights.
- Check-in must occur before checkout.
- All requested nights must be available.
- A valid reservation includes a one-time $50 cleaning fee.
- Invalid information must produce an error.

During testing, several unexpected results were observed that do not aline with the requirments!!!!. You will investigate and document them using the defect management process.

## Step 1: Classify the Findings

Find the defects in the application that do not match with the above requirments.
For each finding, decide whether it is most likely:

- A product defect
- A problem with the test
- A requested change
- Something that requires more investigation

Explain your decision.

<details>
<summary>Classification table</summary>

| Finding | Classification | Explanation |
| ------- | -------------- | ----------- |
| 1. A booking for **13 guests** is accepted and saved (Cozy Cabin, 2027-01-10, Guests = 13). | Product defect | The requirement says a reservation may include 1–12 guests. The guest field in `src/pages/AddBooking.tsx` only has `min="1"` and no `max`, so 13 or more guests are saved with no error. The guest field can also be left **empty** and the booking is still saved with a blank guest count. |
| 2. The form has only one **Date** field, so there is no way to enter a checkout date or the number of nights. | Product defect | The requirements say a stay may last 1–31 nights and check-in must be before checkout. The booking form and the `Booking` type (`src/types/index.ts`) only store `rental`, `date` and `guests`, so neither rule can be met or checked. The requirement exists, but the feature was never built, so this is a defect, not a requested change. |
| 3. The same rental can be booked twice for the same night (two "Cozy Cabin" bookings on 2027-01-10 were both accepted). | Product defect | "All requested nights must be available" is not checked. `addBooking` in `src/context/BookingContext.tsx` appends every booking without comparing it with existing ones. |
| 4. No price, total, or **$50 cleaning fee** is shown anywhere when booking or on the Bookings page. | Product defect | A valid reservation must include a one-time $50 cleaning fee. No code calculates or shows a total or fee, so the user never sees what they will pay. |
| 5. If the user keeps the first rental shown in the dropdown, the booking is saved with **no rental name** ("Rental: Date: 2027-01-10 Guests: 2"). | Product defect | The form state starts with `rental: ""`, but the dropdown visually shows the first rental. The value only updates when the user changes the selection, so the default choice is lost. The booking is saved with no rental and no error, which breaks "Invalid information must produce an error". |
| 6. A booking with a **past check-in date** (2020-01-01) is accepted. | Product defect | Invalid information must produce an error. A date in the past is not a valid reservation, but there is no `min` date or check on the date field. |
| 7. Submitting the form gives **no confirmation and no error message**. The page stays the same and the form is not cleared. | Needs more investigation | The requirements say invalid information must produce an error, but they say nothing about what a successful booking should look like. It needs to be confirmed with the product owner whether a success message or a redirect to Bookings is expected. If it is, this becomes a requested change. Missing error messages are already covered by findings 1, 3, 5 and 6. |
| 8. Opening `/bookings/add` directly (or refreshing that page) shows an **empty Rental dropdown**. Refreshing `/bookings` makes all bookings disappear. | Needs more investigation | Rentals are only loaded by the Home page, and bookings are only kept in memory (React state). It needs to be confirmed whether bookings are meant to be saved permanently (`db.json` has no `bookings` collection). It could be a defect, or it could be a known limitation of the prototype. Evidence: [empty dropdown](evidence/finding-direct-add-empty-dropdown.png). |
| 9. The Home page shows no rentals, and the Rental dropdown is empty, when the tester runs only `npm run dev`. | Problem with the test | The app reads rentals from `http://localhost:3001/rentals`, which is served by `json-server` from `db.json`. That server must be started separately (`npx json-server --watch db.json --port 3001`). If it is not running, the empty page comes from the test environment setup, not from the product. |
| 10. An automated test reported that entering **0 guests** or **2.5 guests** produced "no error", because it only looked for an error message on the page. | Problem with the test | The booking was not actually saved. The browser blocks these values with its own built-in pop-up ("Value must be greater than or equal to 1", "Please enter a valid value"), which is not part of the page text. The app behaves correctly here, so the test's check was wrong, not the product. |
| 11. Request to show the **Featured Rental** (Penthouse Suite) on the Home page. | Requested change | `src/components/Featured.tsx` exists but is not used anywhere. No requirement says it must be shown, so adding it is new behavior, not a defect fix. |

Evidence for findings 1, 3, 5 and 6 together: [Bookings page after the test run](evidence/all-findings-bookings-list.png).

</details>

## Step 2: Write a Defect Report

Choose **one product defect** from Step 1 and write a complete defect report.

Include:

- Unique identifier
- Title
- Date reported
- Reporter
- Application or feature
- Test environment
- Steps to reproduce
- Expected result
- Actual result
- Severity
- Priority
- Initial status
- Related requirement
- Supporting evidence that should be attached

Your steps should be detailed enough for another person to reproduce the problem.

<details>
<summary>Defect report template</summary>

| Field                            | Information |
| -------------------------------- | ----------- |
| Defect ID                        | DEF-001 |
| Title                            | Add Booking accepts more than 12 guests without an error |
| Date Reported                    | December 13, 2026 |
| Reporter                         | Livan |
| Application or Feature           | North Vacation Booking: Add Booking page (`/bookings/add`, `src/pages/AddBooking.tsx`) |
| Test Environment                 | Desktop, Google Chrome 158, Node.js 22, app started with `npm run dev` (Vite, http://localhost:5173) and rentals API started with `npx json-server --watch db.json --port 3001` |
| Preconditions                    | 1. `npm install` has been run in `airbnb-clone-ts`. <br> 2. The json-server rentals API is running on port 3001. <br> 3. The app is running at http://localhost:5173. <br> 4. No bookings exist yet (fresh page load). |
| Steps to Reproduce               | 1. Open http://localhost:5173/ and wait for the rental cards to load. <br> 2. Click **Add Booking** in the navigation bar. <br> 3. In **Rental**, select "Cozy Cabin". <br> 4. In **Date**, enter 01/10/2027. <br> 5. In **Number of Guests**, clear the field and type `13`. <br> 6. Click **Confirm Booking**. <br> 7. Click **Bookings** in the navigation bar. |
| Expected Result                  | At step 6, the booking is rejected and an error message is shown, such as "A reservation may include 1–12 guests". No booking is added, and the Bookings page does not list it. |
| Actual Result                    | At step 6 no error or message is shown, and the form stays the same. At step 7 the Bookings page lists "Rental: Cozy Cabin Date: 2027-01-10 Guests: 13". The same happens for any larger number, such as 50 or 500. |
| Severity                         | High |
| Priority                         | High |
| Status                           | New |
| Related Requirement or Test Case | Requirement: "A reservation may include 1–12 guests." and "Invalid information must produce an error." Boundary test case: guests = 13 (just above the upper limit), expected to be rejected. |
| Supporting Evidence              | Screenshots: [form filled with 13 guests](evidence/DEF-001-step-form-13-guests.png), [form after Confirm Booking with no error](evidence/DEF-001-after-submit-no-error.png), [Bookings page listing 13 guests](evidence/DEF-001-bookings-list-13-guests.png). Also attach: the browser console log, the browser and OS versions, and a short screen recording of steps 1–7. Likely cause: the guest input in `src/pages/AddBooking.tsx` has `min="1"` but no `max="12"`, and `handleSubmit` does not check the value before calling `addBooking`. |

</details>

## Step 3: Assign Severity and Priority

Assign a severity and priority to each product defect from Step 1.

Use the following levels:

### Severity

- **Critical:** The application or a major feature cannot be used.
- **High:** A major feature does not work correctly.
- **Medium:** A feature works, but it has a significant problem or workaround.
- **Low:** The problem has a small effect on normal use.

### Priority

- **Urgent:** Fix immediately.
- **High:** Fix before the next release.
- **Medium:** Fix when higher-priority work is complete.
- **Low:** The fix may be postponed.

Explain why you selected each severity and priority. Remember that severity describes the defect’s impact, while priority describes how soon it should be fixed.

<details>
<summary>Severity and priority table</summary>

| Defect | Severity | Priority | Explanation |
| ------ | -------- | -------- | ----------- |
| 1. More than 12 guests accepted (DEF-001) | High | High | Severity: bookings, a major feature, give the wrong result, because a stay larger than the property allows can be confirmed. There is a workaround (staff could cancel by hand), so it is not Critical. Priority: it is a direct requirement violation that customers can hit every day, and the fix is small (add a limit and a check), so it should be fixed before the next release. |
| 2. No checkout date / number of nights | Critical | Urgent | Severity: the user cannot book a stay of more than one night or say when they leave, so the main purpose of a reservation cannot be done. Two requirements (1–31 nights, check-in before checkout) cannot be met at all. Priority: the other rules (availability, pricing) depend on knowing the nights, so this blocks other fixes and must be done first. |
| 3. Same rental can be double-booked | Critical | Urgent | Severity: two guests can be confirmed for the same property on the same night, which makes the booking data wrong and causes real conflicts for customers. Priority: double bookings damage customer trust and cannot be undone after the guests arrive, so it must be fixed immediately. |
| 4. $50 cleaning fee and total not shown | High | High | Severity: the user is never told the cost, and the required fee is missing, so the booking is incorrect from a billing point of view. The booking itself can still be made, so it is not Critical. Priority: pricing must be correct before customers use the release, but it can follow the urgent fixes. |
| 5. Default rental is saved as blank | High | High | Severity: a user who keeps the first option gets a booking with no rental, so the booking is useless. The workaround is to pick a different rental and then pick back, which a normal user would not know. Priority: it is very likely to happen (the first option is the default), so it should be fixed before release. |
| 6. Past check-in date accepted | Medium | Medium | Severity: the feature works, but it accepts a booking that makes no sense. A user is unlikely to choose a past date on purpose, so the impact is smaller than the other defects. Priority: fix after the urgent and high-priority defects, since it is less likely to happen. |

</details>

## What to Submit

1. Create and initialize a GitHub repository.
2. Commit and push your work to the repository.
3. Make sure the repository is public. Private repositories will not receive credit.
4. Submit the URL on canvas

## AI Transparency

AI was used to help create portions of this file and to clean up its writing and formatting.
