# FitTrack — Fitness Tracking Dashboard
## 1. Software Requirements Specification
Purpose: record workouts and hydration and display daily activity. HTML5, CSS and vanilla JavaScript; no backend or external dependencies.

Inputs: exercise name (required, trimmed, maximum 100 characters), category (Cardio, Strength, Flexibility, Sports, Other), duration (positive whole minutes), date (required). Each entry has a unique ID. Users can delete entries. Dashboard date defaults to local today; daily totals use that selected date. History filters combine category and date; clearing filters shows all entries. History filters do not alter daily summary.

Workout goal: positive integer, default 60 minutes, shared across dates. Daily total is the sum of durations for the selected day; count is number of entries. Percentage = round(total / goal × 100). Progress bar is capped at 100%; actual percentage and minutes remain visible. Goal completion uses actual total >= goal.

Hydration: default target 2000 ml; glass adds 250 ml; custom positive whole ml accepted. Store individual amounts by date; undo removes latest amount; reset clears selected date after confirmation. Reset all restores defaults and clears workouts and hydration after confirmation.

Persistence: localStorage stores workouts, goal and water records as JSON; reload restores data. Storage failures are reported when saving. No cross-device sync. Responsive grid uses four, two or one metric columns depending on viewport. Semantic landmarks, labels, native controls, keyboard focus, status messages and accessible progress bars are required.

## 2. Test plan
All cases below are planned; browser execution was blocked by the environment. JavaScript syntax check passed.

| ID | Action | Expected |
|---|---|---|
| 01 | Add Walk, Cardio, 30 min today | Row appears; 30 min, 1 workout |
| 02 | Enter 0 minutes | Rejected |
| 03 | Enter -5 minutes | Rejected |
| 04 | Enter blank or whitespace name | Rejected |
| 05 | Add Strength, 30 min today | 60 minutes, 2 workouts |
| 06 | Goal 60, total 30 | 50% |
| 07 | Goal 60, total 60 | Goal achieved |
| 08 | Delete 30-minute entry | Total decreases by 30 |
| 09 | Add glass | +250 ml |
| 10 | Add 500 ml | +500 ml |
| 11 | Undo | Last amount removed |
| 12 | Reset water and confirm | Selected day water zero |
| 13 | Filter Strength | Only strength entries |
| 14 | Filter different date | Matching date only |
| 15 | Reload | Workouts, goal and water restored |
| 16 | Reset all and confirm | Empty records, goal 60 |
| 17 | View at 375px and 1280px | Responsive cards; no page overflow |
| 18 | Tab through controls | Visible keyboard focus |
| 19 | Enter negative water | Rejected |
| 20 | Total 80, goal 60 | 133%, bar capped at 100% |
| 21 | Select different dashboard date | Only that day's totals |
| 22 | Set goal 120, total 60 | 50% |
| 23 | Cancel reset confirmation | Records unchanged |

## 3. Iterative development
Implementation is supplied in index.html, style.css and script.js. The following prompts describe the development stages and can be reused for demonstration; they are not a verbatim historical transcript.

1. Convert the practical brief into an SRS covering data fields, validation, calculations, filters, persistence, reset and responsive behavior.
2. Generate positive, negative and boundary test cases for each requirement.
3. Build a semantic HTML5 dashboard with welcome panel, metric cards, workout form, hydration tracker and history table. Style using Grid and Flexbox.
4. Implement workout submission, deletion and daily totals with JavaScript arrays and DOM updates.
5. Add goal calculation, date-specific hydration, undo, reset and category/date filters. Persist data with localStorage.
6. Review the dashboard for safe text rendering, accessible labels, keyboard focus, mobile overflow and invalid numeric input.

## 4. Automated conformance review
Static review of the supplied code: required fields and min/step attributes provide browser validation; positive() additionally rejects non-integer, zero and negative values. trim() rejects whitespace names. filter() selects matching dates and categories and removes workouts by ID. reduce() calculates totals. Math.min caps bars without hiding actual values. Hydration uses date-keyed arrays and pop() for undo. Reset confirmation precedes mutation. JSON serialization persists state; textContent avoids interpreting user input as HTML. CSS breakpoints and table overflow support narrow screens. Labels, focus styles and role=status provide basic accessibility.

Limitations: node --check script.js passed. Browser testing was attempted using Chromium but navigation to both local file and localhost was blocked by administrator policy. No runtime pass results or full accessibility certification are claimed. Storage is browser/origin-specific; opening from file URLs may vary by browser. Extremely large cumulative numeric totals and externally corrupted storage are not comprehensively handled.

## 5. Code comprehension / viva
HTML defines the structure; CSS controls presentation and responsive layouts; JavaScript implements behavior. submit listeners call preventDefault() to avoid page reload. Input values are read from the DOM and converted to numbers. push() adds a workout or water entry; filter() creates a matching array or removes an ID; map() extracts durations; reduce() sums them; pop() removes the latest water amount. Dates are stored as YYYY-MM-DD strings and compared directly. today() uses local date components rather than UTC. render() recalculates metrics, updates progress elements and rebuilds the table using createElement and textContent. Event listeners respond to submit, click and change events. save() serializes the state with JSON.stringify; loading uses JSON.parse. CSS Grid lays out cards; Flexbox lays out navigation and controls. Media queries adapt columns to viewport size.

## 6. Manual verification
Open index.html in Chrome or use VS Code Live Server. Run the test cases above, record actual results and capture desktop/mobile screenshots. Use browser developer tools device toolbar for 375px mobile view. Refresh after adding workouts and water to verify persistence. Cancel a reset first, then confirm it and verify defaults. Manual verification must be completed on the actual practical computer; do not claim unperformed tests passed.
