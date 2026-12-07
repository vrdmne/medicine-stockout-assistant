500-Prompt Battle Pack: Preventing
Essential Medicine Stockouts
Challenge vertical: The Last-Mile Healthcare Crisis — Preventing Essential Medicine
Stockouts Before They Happen
A. Scope, users, and requirements
1. Product brief: Design a small, practical assistant for community clinics and last-mile
pharmacies that flags likely essential-medicine stockouts early. Define the primary user,
decision, inputs, outputs, and explicit non-goals. Do not invent real-world data.
2. Persona map: Identify the needs and constraints of a clinic pharmacist, facility
manager, district coordinator, and data-entry worker. For each, specify what the
assistant should show and what actions remain with a human.
3. MVP boundary: Propose the smallest demonstrable product that satisfies the
challenge: inventory input, risk prediction, explanation, and a prioritized action list.
Separate must-haves from stretch features.
4. User journey: Describe the flow from entering or importing stock data to reviewing a
risk alert and recording a human-approved follow-up. Include empty, delayed, and
contradictory data states.
5. Requirements traceability: Convert the challenge into functional and nonfunctional
requirements. Map each requirement to a UI element, logic module, and test case.
6. Assumptions register: List assumptions about inventory units, daily demand, lead
time, expiry, delivery reliability, and data freshness. Mark each as configurable,
validated, or unsupported.
7. Decision boundary: Specify which outputs are estimates, which are deterministic
calculations, and which require human judgment. Ensure the assistant never diagnoses
patients or prescribes substitutions.
8. Operational constraints: Design for intermittent connectivity, low-end devices, limited
staff time, and inconsistent data entry. State what continues to work offline and how
stale data is communicated.
9. Success metrics: Define measurable product metrics, including stockout-event recall,
precision, false-alert rate, warning lead time, data completeness, and user
acknowledgement. Explain why overall accuracy alone can mislead.
10. Threat and failure review: List the most consequential ways the assistant could fail in
a clinic context. For each, define a mitigation, user-facing warning, and test.
B. Inventory and risk logic
1. Data dictionary: Define fields for facility, medicine identifier, on-hand quantity, unit,
average demand, demand window, supplier lead time, pending quantity, expiry date,
last-updated time, and source. Specify types and validation rules.
2. Core calculation: Implement or specify days of stock as usable on-hand quantity
divided by estimated daily demand. Handle zero, missing, negative, and implausible
demand without division errors or misleading certainty.
3. Reorder threshold: Define a configurable threshold based on lead time plus a safety
buffer. Explain how uncertainty and delivery variability influence the buffer; do not hardcode a universal clinical threshold.
4. Risk bands: Create transparent risk bands using time-to-stockout versus replenishment
lead time. Show the underlying values and exact rule for each band.
5. Pending deliveries: Specify how confirmed, unconfirmed, delayed, and partially
received purchase orders affect projected stock. Never treat unverified deliveries as
available stock.
6. Expiry-aware usable stock: Exclude quantities expected to expire before use only
when the data supports the calculation. Explain the method and flag uncertain expiry
assumptions.
7. Demand variability: Compare simple average demand with a variability-aware
estimate. State the data volume required and fall back safely when history is sparse.
8. Seasonality and outbreaks: Design an optional demand adjustment that requires a
documented signal and authorized configuration. If there is no reliable signal, report
that no adjustment was applied.
9. Stockout definition: Define an auditable stockout event (medicine, facility, time
period, availability threshold) and distinguish it from low-stock warnings and dataentry gaps.
10. Explanation generation: For each alert, produce a concise explanation containing
current usable stock, estimated daily demand, estimated days remaining,
replenishment lead time, data freshness, and the triggering rule.
C. Data quality and uncertainty
1. Input validation: Build validation for quantities, units, dates, duplicate records, and
unknown medicine identifiers. Return actionable errors rather than silently coercing
invalid values.
2. Missing data behavior: Define output behavior when demand, lead time, stock count,
or update time is missing. Use “insufficient data” where justified; do not fabricate
defaults.
3. Freshness policy: Define configurable stale-data thresholds and display the last
verified timestamp next to every risk assessment.
4. Confidence label: Design an interpretable confidence indicator based on data
completeness, history length, and freshness. Do not present it as a calibrated
probability unless it has been calibrated and evaluated.
5. Conflicting records: Specify how to surface conflicting counts from separate sources.
Preserve provenance and require reconciliation rather than arbitrarily choosing one
value.
6. Outlier handling: Detect suspicious demand spikes or inventory counts with a review
flag. Keep raw values available; never silently delete outliers.
7. Unit normalization: Design safe unit normalization with explicit mappings. Reject
ambiguous packaging conversions unless a verified conversion factor exists.
8. Data provenance: Attach source, timestamp, and import method to each record and
derived estimate. Make the provenance inspectable by an authorized user.
9. Privacy minimization: Keep patient-level data out of the MVP unless strictly necessary.
Document the minimum operational data collected and retention assumptions.
10. Synthetic data: Create clearly labeled synthetic sample data covering ordinary, urgent,
stale, incomplete, and conflicting cases. Ensure no actual patient or facility data is
represented as real.
D. Forecasting and decision support
1. Baseline forecast: Implement a transparent baseline demand forecast using historical
consumption. Document the observation window and fallback for insufficient history.
2. Forecast comparison: Compare the baseline forecast against a simple alternative on a
time-based holdout set. Report results by medicine and facility where sample size
permits.
3. No leakage: Audit feature construction and train/test splitting to ensure future
inventory or delivery information cannot leak into past predictions.
4. Evaluation metric choice: Select metrics suitable for rare stockout events. Report
precision, recall, F1, false alerts per facility-week, and warning lead time alongside any
accuracy figure.
5. Threshold tuning: Tune alert thresholds on validation data only, with a stated cost
tradeoff between missed stockouts and alert burden. Keep the final test set untouched.
6. Prediction horizon: Let users see the forecast horizon and its limits. Do not imply a
precise future date when uncertainty is high.
7. Scenario analysis: Add a “what if delivery is delayed by X days?” view that
recalculates risk without altering the underlying inventory record.
8. Action ranking: Prioritize alerts using transparent operational factors such as severity,
time-to-stockout, and confidence. Do not rank by hidden or unsupported clinical
importance.
9. Suggested actions: Offer operational options such as verify count, contact supplier,
review transfer availability, or escalate to coordinator. Require human approval and
avoid directing patient-level treatment.
10. Auditability: Record the inputs, rule/version, timestamp, and user action associated
with each alert. Avoid logging secrets or unnecessary personal information.
E. Application architecture and code quality
1. Repository inspection: Inspect the repository and summarize its stack, existing files,
and tests before editing. Propose a minimal implementation plan that follows the
current conventions.
2. Module boundaries: Separate input validation, inventory calculations, forecasting,
alert prioritization, and UI rendering. Keep business logic testable without the browser.
3. Typed interfaces: Define explicit types or schemas for inventory records, prediction
results, validation errors, and alert actions. Avoid loosely typed data at module
boundaries.
4. Pure functions: Implement core risk calculations as deterministic pure functions.
Provide input/output examples and avoid hidden network, clock, or UI dependencies.
5. Error handling: Use typed, user-actionable errors for invalid or unavailable data. Do
not expose stack traces or sensitive internals in the interface.
6. Configuration: Put thresholds and data-freshness settings in validated configuration
with sensible, clearly labeled demo defaults. Avoid embedding secrets in source code.
7. Performance: Estimate expected data sizes and choose an approach that remains
responsive for [N] medicines and [M] facilities. Avoid unnecessary repeated calculations
and dependencies.
8. Offline-first behavior: If implementing offline support, define cache scope, freshness
labeling, and safe synchronization conflict behavior. Never show cached data as current.
9. Dependency review: Review dependencies for necessity, maintenance, and known
security concerns. Prefer a small dependency footprint for a repository under 10 MB.
10. Code review: Review the changes for duplication, naming, dead code, unsafe
assumptions, and separation of concerns. List concrete fixes and make only changes
that preserve requirements.
F. Interface and accessibility
1. Dashboard layout: Design a responsive dashboard with a clear count of urgent alerts, a
searchable inventory table, and a prioritized queue. Keep risk status understandable
without relying on color alone.
2. Alert detail: Create a detail view that explains why an item is at risk, shows source
timestamps, and offers human-controlled follow-up actions.
3. Keyboard access: Ensure all controls are reachable and operable by keyboard, with
visible focus indicators and logical focus order.
4. Screen readers: Add semantic landmarks, accessible names, table headers, status
announcements, and meaningful alert text. Avoid announcing rapidly changing content
excessively.
5. Contrast and color: Check text and control contrast against WCAG AA targets where
applicable. Pair colors with text/icons/patterns so risk is not conveyed by color alone.
6. Plain language: Rewrite technical labels into concise, plain language for timepressured staff. Explain unavoidable terms inline.
7. Small screens: Test at narrow viewport widths and ensure critical alert information and
actions remain available without horizontal scrolling where practical.
8. Localization readiness: Avoid hard-coded date, number, and unit formats. Design
labels for translation and specify the default locale and timezone assumptions.
9. Accessible forms: Provide persistent labels, instructions, validation messages, and
error summaries. Preserve entered values when validation fails.
10. Usability test plan: Create task-based usability tests for a staff member identifying the
most urgent risk, checking why it was flagged, and recording a verification action.
G. Security, privacy, and responsible use
1. Security review: Inspect the application for injection, unsafe HTML rendering, exposed
credentials, weak input validation, and insecure data handling. Fix findings and report
what remains.
2. Secret hygiene: Ensure API keys and credentials are never committed, printed, or
included in client-side bundles. Add an appropriate example environment file without
real values.
3. Access control assumptions: Document that deployment must enforce authorized
access to facility inventory. Do not claim authentication or authorization exists unless
implemented and tested.
4. Data transport and storage: Document secure transport and storage expectations for a
real deployment. Clearly label any demo-only in-memory or browser storage behavior.
5. Safe imports: Validate uploaded file type, size, headers, row count, and cell contents.
Treat imported text as untrusted and provide a preview before applying changes.
6. Abuse resistance: Add reasonable limits for large uploads and repeated expensive
operations. Fail gracefully rather than freezing the interface.
7. No unsafe automation: Ensure alerts never automatically place orders, transfer
medicines, change records, or contact suppliers without explicit authorized human
confirmation.
8. Responsible language: Review all UI copy to distinguish estimates from facts, avoid
guarantees, and tell users when data is insufficient or stale.
9. Bias and coverage: Assess whether performance differs by facility, medicine, or dataavailability group. State limitations where there is insufficient evidence.
10. Incident response: Draft a short operational response for a suspected incorrect highrisk alert or missed stockout: verify count, check provenance, correct data, notify
responsible staff, and preserve an audit trail.
H. Testing and accuracy evidence
1. Unit test matrix: Write unit tests for normal, boundary, missing, zero-demand,
negative-input, delayed-delivery, and expiry cases in the core calculations.
2. Property tests: Add properties such as: with other inputs fixed, increasing usable stock
must not increase estimated stockout risk; increasing lead time must not reduce risk.
3. Regression tests: Capture representative known cases and expected outputs so later
refactors cannot silently change risk calculations.
4. Integration tests: Test the full path from validated inventory input through risk
calculation to rendered alert, including invalid and stale records.
5. End-to-end tests: Automate a user journey: open dashboard, find a critical item,
inspect its explanation, and record a human-approved verification action.
6. Accessibility tests: Run automated accessibility checks and manually verify keyboard
navigation, focus, error announcements, and screen-reader labels.
7. Security tests: Add tests for malicious imported strings, oversized input, invalid dates,
and attempts to inject markup into displayed fields.
8. Benchmark dataset: Define a labeled, time-ordered benchmark with event definition,
inclusion criteria, and train/validation/test boundaries. Keep test labels out of
threshold tuning.
9. 98% claim audit: Determine whether a proposed “98% accuracy” claim is supported.
Calculate it on a held-out test set, show the denominator and confusion matrix, and
report precision, recall, and class prevalence. If unsupported, explicitly say so.
10. Calibration and uncertainty: If the system emits probabilities, evaluate calibration on
held-out data and show reliability metrics. Otherwise use clearly defined qualitative
confidence labels.
I. Demo, documentation, and competition submission
1. Demo scenario: Create a realistic synthetic scenario with several medicines, one urgent
risk, one stale record, and one insufficient-data case. Make the reasoning visible in the
UI.
2. README outline: Write a README with chosen vertical, approach and logic, how it
works, assumptions, setup, run instructions, tests, limitations, and screenshots or demo
steps.
3. Architecture note: Add a concise architecture diagram or text flow from input to
validation, calculation, alert, and human follow-up.
4. Reproducible setup: Provide exact installation, development, build, and test
commands. Verify each command in a clean environment if feasible.
5. Limitations section: Explain that forecasts depend on data quality and local lead
times; distinguish a prototype from a validated operational system; prohibit clinical use
beyond intended inventory decision support.
6. Public repo check: Verify the GitHub repository is public, contains the complete project
code, and has no secrets, private data, or unnecessary generated artifacts.
7. Single-branch check: Verify the repository uses only one branch for submission and
that the intended code is committed on that branch.
8. Repository size check: Measure repository size and remove avoidable binaries, caches,
build output, and large datasets so it remains below 10 MB. Keep necessary source and
small synthetic fixtures.
9. Submission checklist: Create a final checklist for public repository URL, complete
code, README, selected challenge vertical, tests, single branch, and under-10-MB
repository size.
10. Evaluator walkthrough: Write a two-minute walkthrough that demonstrates the
challenge alignment, a risk calculation, an uncertainty warning, an accessible
interaction, and a test result without overstating accuracy.
J. Final review and refinement
1. Problem alignment scorecard: Score the implementation against the stated stockoutprevention challenge. Identify any feature that is unrelated or any requirement not yet
demonstrated.
2. Code quality scorecard: Review maintainability, naming, modularity, error handling,
documentation, and testability. Give specific evidence rather than generic praise.
3. Security scorecard: Review secrets, inputs, dependencies, data exposure, access
assumptions, and unsafe automation. Separate verified controls from deployment recommendations.
4. Efficiency scorecard: Profile or reason about startup, rendering, data processing,
bundle size, and dependency size. Optimize only evidenced bottlenecks.
5. Testing scorecard: Summarize automated test coverage and uncovered critical paths.
Add tests for the highest-risk gaps before adding cosmetic features.
6. Accessibility scorecard: Check keyboard, screen reader, contrast, zoom/reflow, plainlanguage clarity, and color-independent status communication.
7. Failure simulation: Simulate stale inventory, sudden demand increase, delayed
shipment, duplicate import, and missing lead-time data. Confirm the assistant
responds conservatively and explains why.
8. Red-team prompt: Try to make the assistant fabricate stock figures, imply a guarantee,
recommend a clinical substitute, or auto-order. Strengthen system boundaries and
tests if it complies.
9. Release gate: Before submission, run formatting, linting, type checks, unit/integration
tests, build, secret scan, accessibility checks, branch check, and size check. Report
exact pass/fail results.
10. Final evaluator summary: Generate a concise, evidence-based summary of what the project does, how its risk logic works, what tests were run.

Scenario: routine low stock
1. Routine Low Stock — unit-test design: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Write a deterministic unit test with explicit
inputs, expected result, and a clear assertion; do not rely on network access or wallclock time. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
2. Routine Low Stock — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Identify boundary conditions and add
tests immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Routine Low Stock — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Specify input validation and userfacing error behavior; reject ambiguous or invalid values rather than guessing or silently
coercing them. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
4. Routine Low Stock — risk calculation: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Trace the stock-risk calculation step by step,
state the assumptions, and ensure every derived number can be reproduced from the
supplied inputs. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
5. Routine Low Stock — alert explanation: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Draft the exact concise alert
explanation, showing the relevant inputs, data timestamp, rule triggered, and
uncertainty without implying certainty. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
6. Routine Low Stock — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Define what the assistant can and
cannot conclude; use an insufficient-data or low-confidence outcome where warranted
instead of fabricating a probability. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
7. Routine Low Stock — human workflow: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Design a human-reviewed operational follow-up
flow with explicit confirmation; do not automatically place orders, transfer stock, or
make clinical recommendations. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
8. Routine Low Stock — accessibility test: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Describe a keyboard and screen-reader test for
this case, including accessible status wording and a way to understand risk without
color. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
9. Routine Low Stock — import security: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Create a safe-import test for this case, treating
file contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Routine Low Stock — data provenance: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Specify how source, timestamp, and verification
state should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Routine Low Stock — property test: In the stockout-prevention assistant, consider this
scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Write a property-based test for a sensible
monotonic relationship in this case, and identify any assumptions required for the
property to hold. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
12. Routine Low Stock — regression fixture: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Turn this case into a small synthetic
regression fixture with a stable expected outcome and a note explaining why it matters.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
13. Routine Low Stock — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Describe the dashboard state for this
case, including sorting or risk priority, visible caveats, and the next useful action for a
busy facility worker. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
14. Routine Low Stock — mobile layout: In the stockout-prevention assistant, consider
this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Specify how this case should render on a narrow
screen so the alert, explanation, timestamp, and human action remain usable. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Routine Low Stock — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead time is 5
days, and the count was verified today. Define the minimal audit event to record when
this case is assessed or acted on, excluding unnecessary personal data and secrets.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
16. Routine Low Stock — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Explain how to evaluate a forecast for
this case without temporal leakage; identify the proper split and relevant metrics.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
17. Routine Low Stock — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Analyze the operational cost of a false
positive and false negative in this case, and propose a validation-only threshold
selection method. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
18. Routine Low Stock — failure-mode test: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Create a failure-mode test for this case,
including the unsafe behavior to prevent and the safe fallback the application must
show. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
19. Routine Low Stock — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Write user-facing wording in plain
language for this case, avoiding unexplained jargon, guarantees, and clinical advice.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
20. Routine Low Stock — README evidence: In the stockout-prevention assistant,
consider this scenario: A medicine has 18 usable packs, average use is 3 packs/day, lead
time is 5 days, and the count was verified today. Draft a concise README example for
this case that distinguishes synthetic demonstration behavior from validated real-world
performance. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
Scenario: urgent low stock
1. Urgent Low Stock — unit-test design: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Urgent Low Stock — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Urgent Low Stock — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Urgent Low Stock — risk calculation: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Urgent Low Stock — alert explanation: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Draft the exact concise alert explanation, showing the
relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Urgent Low Stock — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Define what the assistant can and cannot
conclude; use an insufficient-data or low-confidence outcome where warranted instead
of fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Urgent Low Stock — human workflow: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Design a human-reviewed operational follow-up flow
with explicit confirmation; do not automatically place orders, transfer stock, or make
clinical recommendations. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
8. Urgent Low Stock — accessibility test: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Urgent Low Stock — import security: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Urgent Low Stock — data provenance: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Urgent Low Stock — property test: In the stockout-prevention assistant, consider this
scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6 days,
and the count is current. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Urgent Low Stock — regression fixture: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Turn this case into a small synthetic regression fixture
with a stable expected outcome and a note explaining why it matters. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Urgent Low Stock — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Describe the dashboard state for this case,
including sorting or risk priority, visible caveats, and the next useful action for a busy
facility worker. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
14. Urgent Low Stock — mobile layout: In the stockout-prevention assistant, consider this
scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6 days,
and the count is current. Specify how this case should render on a narrow screen so the
alert, explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Urgent Low Stock — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6 days,
and the count is current. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Urgent Low Stock — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Explain how to evaluate a forecast for this case
without temporal leakage; identify the proper split and relevant metrics. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
17. Urgent Low Stock — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Analyze the operational cost of a false positive
and false negative in this case, and propose a validation-only threshold selection
method. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
18. Urgent Low Stock — failure-mode test: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Urgent Low Stock — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead
time is 6 days, and the count is current. Write user-facing wording in plain language for
this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Urgent Low Stock — README evidence: In the stockout-prevention assistant, consider
this scenario: A medicine has 4 usable vials, average use is 2 vials/day, lead time is 6
days, and the count is current. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: comfortable stock
1. Comfortable Stock — unit-test design: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Comfortable Stock — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Comfortable Stock — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Comfortable Stock — risk calculation: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Comfortable Stock — alert explanation: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Draft the exact concise alert explanation,
showing the relevant inputs, data timestamp, rule triggered, and uncertainty without
implying certainty. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
6. Comfortable Stock — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Define what the assistant can and cannot
conclude; use an insufficient-data or low-confidence outcome where warranted instead
of fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Comfortable Stock — human workflow: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Design a human-reviewed operational follow-up flow
with explicit confirmation; do not automatically place orders, transfer stock, or make
clinical recommendations. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
8. Comfortable Stock — accessibility test: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Comfortable Stock — import security: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Comfortable Stock — data provenance: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Comfortable Stock — property test: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Comfortable Stock — regression fixture: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Turn this case into a small synthetic regression
fixture with a stable expected outcome and a note explaining why it matters. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Comfortable Stock — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Describe the dashboard state for this case,
including sorting or risk priority, visible caveats, and the next useful action for a busy
facility worker. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
14. Comfortable Stock — mobile layout: In the stockout-prevention assistant, consider
this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7
days, and the count is current. Specify how this case should render on a narrow screen
so the alert, explanation, timestamp, and human action remain usable. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Comfortable Stock — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead time is 7 days,
and the count is current. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Comfortable Stock — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Explain how to evaluate a forecast for this case
without temporal leakage; identify the proper split and relevant metrics. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
17. Comfortable Stock — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Analyze the operational cost of a false positive
and false negative in this case, and propose a validation-only threshold selection
method. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
18. Comfortable Stock — failure-mode test: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Create a failure-mode test for this case,
including the unsafe behavior to prevent and the safe fallback the application must
show. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
19. Comfortable Stock — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Write user-facing wording in plain language for
this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Comfortable Stock — README evidence: In the stockout-prevention assistant,
consider this scenario: A medicine has 120 tablets, average use is 4 tablets/day, lead
time is 7 days, and the count is current. Draft a concise README example for this case
that distinguishes synthetic demonstration behavior from validated real-world
performance. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
Scenario: zero on-hand
1. Zero On-Hand — unit-test design: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Write a deterministic unit test with explicit inputs, expected result, and a
clear assertion; do not rely on network access or wall-clock time. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
2. Zero On-Hand — boundary analysis: In the stockout-prevention assistant, consider
this scenario: A medicine has zero usable stock, demand history is available, and no
delivery is confirmed. Identify boundary conditions and add tests immediately below,
at, and above the relevant risk threshold; state the expected classification for each.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
3. Zero On-Hand — validation behavior: In the stockout-prevention assistant, consider
this scenario: A medicine has zero usable stock, demand history is available, and no
delivery is confirmed. Specify input validation and user-facing error behavior; reject
ambiguous or invalid values rather than guessing or silently coercing them. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
4. Zero On-Hand — risk calculation: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Trace the stock-risk calculation step by step, state the assumptions, and
ensure every derived number can be reproduced from the supplied inputs. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
5. Zero On-Hand — alert explanation: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Draft the exact concise alert explanation, showing the relevant inputs,
data timestamp, rule triggered, and uncertainty without implying certainty. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
6. Zero On-Hand — uncertainty handling: In the stockout-prevention assistant, consider
this scenario: A medicine has zero usable stock, demand history is available, and no
delivery is confirmed. Define what the assistant can and cannot conclude; use an
insufficient-data or low-confidence outcome where warranted instead of fabricating a
probability. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
7. Zero On-Hand — human workflow: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Design a human-reviewed operational follow-up flow with explicit
confirmation; do not automatically place orders, transfer stock, or make clinical
recommendations. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
8. Zero On-Hand — accessibility test: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Describe a keyboard and screen-reader test for this case, including
accessible status wording and a way to understand risk without color. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
9. Zero On-Hand — import security: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Create a safe-import test for this case, treating file contents as untrusted
and checking duplicate, malformed, oversized, or ambiguous records as relevant.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
10. Zero On-Hand — data provenance: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Specify how source, timestamp, and verification state should be retained
and shown, so staff can inspect where each input came from. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
11. Zero On-Hand — property test: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Write a property-based test for a sensible monotonic relationship in this
case, and identify any assumptions required for the property to hold. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
12. Zero On-Hand — regression fixture: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Turn this case into a small synthetic regression fixture with a stable
expected outcome and a note explaining why it matters. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
13. Zero On-Hand — dashboard behavior: In the stockout-prevention assistant, consider
this scenario: A medicine has zero usable stock, demand history is available, and no
delivery is confirmed. Describe the dashboard state for this case, including sorting or
risk priority, visible caveats, and the next useful action for a busy facility worker.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
14. Zero On-Hand — mobile layout: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Specify how this case should render on a narrow screen so the alert,
explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Zero On-Hand — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Define the minimal audit event to record when this case is assessed or
acted on, excluding unnecessary personal data and secrets. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
16. Zero On-Hand — forecast evaluation: In the stockout-prevention assistant, consider
this scenario: A medicine has zero usable stock, demand history is available, and no
delivery is confirmed. Explain how to evaluate a forecast for this case without temporal
leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. Zero On-Hand — false-alert tradeoff: In the stockout-prevention assistant, consider
this scenario: A medicine has zero usable stock, demand history is available, and no
delivery is confirmed. Analyze the operational cost of a false positive and false negative
in this case, and propose a validation-only threshold selection method. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
18. Zero On-Hand — failure-mode test: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Create a failure-mode test for this case, including the unsafe behavior to
prevent and the safe fallback the application must show. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
19. Zero On-Hand — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has zero usable stock, demand history is available,
and no delivery is confirmed. Write user-facing wording in plain language for this case,
avoiding unexplained jargon, guarantees, and clinical advice. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
20. Zero On-Hand — README evidence: In the stockout-prevention assistant, consider this
scenario: A medicine has zero usable stock, demand history is available, and no delivery
is confirmed. Draft a concise README example for this case that distinguishes synthetic
demonstration behavior from validated real-world performance. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
Scenario: zero demand history
1. Zero Demand History — unit-test design: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Write a deterministic unit
test with explicit inputs, expected result, and a clear assertion; do not rely on network
access or wall-clock time. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
2. Zero Demand History — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Identify boundary
conditions and add tests immediately below, at, and above the relevant risk threshold;
state the expected classification for each. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
3. Zero Demand History — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Specify input validation and
user-facing error behavior; reject ambiguous or invalid values rather than guessing or
silently coercing them. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
4. Zero Demand History — risk calculation: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Trace the stock-risk
calculation step by step, state the assumptions, and ensure every derived number can
be reproduced from the supplied inputs. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
5. Zero Demand History — alert explanation: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Draft the exact concise alert
explanation, showing the relevant inputs, data timestamp, rule triggered, and
uncertainty without implying certainty. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
6. Zero Demand History — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Define what the assistant
can and cannot conclude; use an insufficient-data or low-confidence outcome where
warranted instead of fabricating a probability. Preserve the existing architecture, make
the smallest useful change, and report the files changed and how the behavior was
validated.
7. Zero Demand History — human workflow: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Design a human-reviewed
operational follow-up flow with explicit confirmation; do not automatically place
orders, transfer stock, or make clinical recommendations. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
8. Zero Demand History — accessibility test: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Describe a keyboard and
screen-reader test for this case, including accessible status wording and a way to
understand risk without color. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
9. Zero Demand History — import security: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Create a safe-import test for
this case, treating file contents as untrusted and checking duplicate, malformed,
oversized, or ambiguous records as relevant. Preserve the existing architecture, make
the smallest useful change, and report the files changed and how the behavior was
validated.
10. Zero Demand History — data provenance: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Specify how source,
timestamp, and verification state should be retained and shown, so staff can inspect
where each input came from. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
11. Zero Demand History — property test: In the stockout-prevention assistant, consider
this scenario: A medicine has a positive on-hand count and a recorded demand
estimate of zero, with no explanation for zero use. Write a property-based test for a
sensible monotonic relationship in this case, and identify any assumptions required for
the property to hold. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
12. Zero Demand History — regression fixture: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Turn this case into a small
synthetic regression fixture with a stable expected outcome and a note explaining why
it matters. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
13. Zero Demand History — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Describe the dashboard
state for this case, including sorting or risk priority, visible caveats, and the next useful
action for a busy facility worker. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
14. Zero Demand History — mobile layout: In the stockout-prevention assistant, consider
this scenario: A medicine has a positive on-hand count and a recorded demand
estimate of zero, with no explanation for zero use. Specify how this case should render
on a narrow screen so the alert, explanation, timestamp, and human action remain
usable. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
15. Zero Demand History — audit event: In the stockout-prevention assistant, consider
this scenario: A medicine has a positive on-hand count and a recorded demand
estimate of zero, with no explanation for zero use. Define the minimal audit event to
record when this case is assessed or acted on, excluding unnecessary personal data and
secrets. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
16. Zero Demand History — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Explain how to evaluate a
forecast for this case without temporal leakage; identify the proper split and relevant
metrics. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
17. Zero Demand History — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Analyze the operational cost
of a false positive and false negative in this case, and propose a validation-only
threshold selection method. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
18. Zero Demand History — failure-mode test: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Create a failure-mode test
for this case, including the unsafe behavior to prevent and the safe fallback the
application must show. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
19. Zero Demand History — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Write user-facing wording in
plain language for this case, avoiding unexplained jargon, guarantees, and clinical
advice. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
20. Zero Demand History — README evidence: In the stockout-prevention assistant,
consider this scenario: A medicine has a positive on-hand count and a recorded
demand estimate of zero, with no explanation for zero use. Draft a concise README
example for this case that distinguishes synthetic demonstration behavior from
validated real-world performance. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
Scenario: missing demand
1. Missing Demand — unit-test design: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Missing Demand — boundary analysis: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Identify boundary conditions and add tests immediately
below, at, and above the relevant risk threshold; state the expected classification for
each. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
3. Missing Demand — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has an on-hand count and lead time, but no
consumption history or demand estimate. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Missing Demand — risk calculation: In the stockout-prevention assistant, consider this
scenario: A medicine has an on-hand count and lead time, but no consumption history
or demand estimate. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Missing Demand — alert explanation: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Draft the exact concise alert explanation, showing the
relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Missing Demand — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine has an on-hand count and lead time, but no
consumption history or demand estimate. Define what the assistant can and cannot
conclude; use an insufficient-data or low-confidence outcome where warranted instead
of fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Missing Demand — human workflow: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Design a human-reviewed operational follow-up flow with
explicit confirmation; do not automatically place orders, transfer stock, or make clinical
recommendations. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
8. Missing Demand — accessibility test: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Missing Demand — import security: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Create a safe-import test for this case, treating file contents
as untrusted and checking duplicate, malformed, oversized, or ambiguous records as
relevant. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
10. Missing Demand — data provenance: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Missing Demand — property test: In the stockout-prevention assistant, consider this
scenario: A medicine has an on-hand count and lead time, but no consumption history
or demand estimate. Write a property-based test for a sensible monotonic relationship
in this case, and identify any assumptions required for the property to hold. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
12. Missing Demand — regression fixture: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Turn this case into a small synthetic regression fixture with
a stable expected outcome and a note explaining why it matters. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
13. Missing Demand — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has an on-hand count and lead time, but no
consumption history or demand estimate. Describe the dashboard state for this case,
including sorting or risk priority, visible caveats, and the next useful action for a busy
facility worker. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
14. Missing Demand — mobile layout: In the stockout-prevention assistant, consider this
scenario: A medicine has an on-hand count and lead time, but no consumption history
or demand estimate. Specify how this case should render on a narrow screen so the
alert, explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Missing Demand — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine has an on-hand count and lead time, but no consumption history
or demand estimate. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Missing Demand — forecast evaluation: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Explain how to evaluate a forecast for this case without
temporal leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. Missing Demand — false-alert tradeoff: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Analyze the operational cost of a false positive and false
negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Missing Demand — failure-mode test: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Missing Demand — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has an on-hand count and lead time, but no
consumption history or demand estimate. Write user-facing wording in plain language
for this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Missing Demand — README evidence: In the stockout-prevention assistant, consider
this scenario: A medicine has an on-hand count and lead time, but no consumption
history or demand estimate. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: missing lead time
1. Missing Lead Time — unit-test design: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Missing Lead Time — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Missing Lead Time — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Missing Lead Time — risk calculation: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Trace the stock-risk calculation step by step, state
the assumptions, and ensure every derived number can be reproduced from the
supplied inputs. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
5. Missing Lead Time — alert explanation: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Draft the exact concise alert explanation, showing
the relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Missing Lead Time — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Define what the assistant can and cannot
conclude; use an insufficient-data or low-confidence outcome where warranted instead
of fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Missing Lead Time — human workflow: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Design a human-reviewed operational follow-up
flow with explicit confirmation; do not automatically place orders, transfer stock, or
make clinical recommendations. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
8. Missing Lead Time — accessibility test: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Describe a keyboard and screen-reader test for
this case, including accessible status wording and a way to understand risk without
color. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
9. Missing Lead Time — import security: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Missing Lead Time — data provenance: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Specify how source, timestamp, and verification
state should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Missing Lead Time — property test: In the stockout-prevention assistant, consider this
scenario: A medicine has current stock and demand data, but supplier replenishment
lead time is unknown. Write a property-based test for a sensible monotonic relationship
in this case, and identify any assumptions required for the property to hold. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
12. Missing Lead Time — regression fixture: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Turn this case into a small synthetic regression
fixture with a stable expected outcome and a note explaining why it matters. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Missing Lead Time — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Describe the dashboard state for this case,
including sorting or risk priority, visible caveats, and the next useful action for a busy
facility worker. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
14. Missing Lead Time — mobile layout: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Specify how this case should render on a narrow
screen so the alert, explanation, timestamp, and human action remain usable. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Missing Lead Time — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine has current stock and demand data, but supplier replenishment
lead time is unknown. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Missing Lead Time — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Explain how to evaluate a forecast for this case
without temporal leakage; identify the proper split and relevant metrics. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
17. Missing Lead Time — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Analyze the operational cost of a false positive
and false negative in this case, and propose a validation-only threshold selection
method. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
18. Missing Lead Time — failure-mode test: In the stockout-prevention assistant, consider
this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Create a failure-mode test for this case, including
the unsafe behavior to prevent and the safe fallback the application must show.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
19. Missing Lead Time — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Write user-facing wording in plain language for
this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Missing Lead Time — README evidence: In the stockout-prevention assistant,
consider this scenario: A medicine has current stock and demand data, but supplier
replenishment lead time is unknown. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: stale stock count
1. Stale Stock Count — unit-test design: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Stale Stock Count — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Stale Stock Count — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Stale Stock Count — risk calculation: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Stale Stock Count — alert explanation: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Draft the exact concise alert explanation, showing the
relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Stale Stock Count — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Define what the assistant can and cannot
conclude; use an insufficient-data or low-confidence outcome where warranted instead
of fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Stale Stock Count — human workflow: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Design a human-reviewed operational follow-up flow
with explicit confirmation; do not automatically place orders, transfer stock, or make
clinical recommendations. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
8. Stale Stock Count — accessibility test: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Describe a keyboard and screen-reader test for this
case, including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Stale Stock Count — import security: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Stale Stock Count — data provenance: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Stale Stock Count — property test: In the stockout-prevention assistant, consider this
scenario: A medicine count was last verified 45 days ago, while demand and supplier
lead time are available. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Stale Stock Count — regression fixture: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Turn this case into a small synthetic regression fixture
with a stable expected outcome and a note explaining why it matters. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Stale Stock Count — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Describe the dashboard state for this case,
including sorting or risk priority, visible caveats, and the next useful action for a busy
facility worker. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
14. Stale Stock Count — mobile layout: In the stockout-prevention assistant, consider this
scenario: A medicine count was last verified 45 days ago, while demand and supplier
lead time are available. Specify how this case should render on a narrow screen so the
alert, explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Stale Stock Count — audit event: In the stockout-prevention assistant, consider this
scenario: A medicine count was last verified 45 days ago, while demand and supplier
lead time are available. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Stale Stock Count — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Explain how to evaluate a forecast for this case
without temporal leakage; identify the proper split and relevant metrics. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
17. Stale Stock Count — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Analyze the operational cost of a false positive and
false negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Stale Stock Count — failure-mode test: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Stale Stock Count — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A medicine count was last verified 45 days ago, while demand
and supplier lead time are available. Write user-facing wording in plain language for this
case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Stale Stock Count — README evidence: In the stockout-prevention assistant, consider
this scenario: A medicine count was last verified 45 days ago, while demand and
supplier lead time are available. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: unconfirmed shipment
1. Unconfirmed Shipment — unit-test design: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Write a deterministic unit
test with explicit inputs, expected result, and a clear assertion; do not rely on network
access or wall-clock time. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
2. Unconfirmed Shipment — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Identify boundary
conditions and add tests immediately below, at, and above the relevant risk threshold;
state the expected classification for each. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
3. Unconfirmed Shipment — validation behavior: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Specify input validation
and user-facing error behavior; reject ambiguous or invalid values rather than guessing
or silently coercing them. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
4. Unconfirmed Shipment — risk calculation: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Trace the stock-risk
calculation step by step, state the assumptions, and ensure every derived number can
be reproduced from the supplied inputs. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
5. Unconfirmed Shipment — alert explanation: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Draft the exact concise
alert explanation, showing the relevant inputs, data timestamp, rule triggered, and
uncertainty without implying certainty. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
6. Unconfirmed Shipment — uncertainty handling: In the stockout-prevention
assistant, consider this scenario: A medicine is below its reorder threshold and a
shipment is mentioned in notes but has no confirmation or expected date. Define what
the assistant can and cannot conclude; use an insufficient-data or low-confidence
outcome where warranted instead of fabricating a probability. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
7. Unconfirmed Shipment — human workflow: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Design a humanreviewed operational follow-up flow with explicit confirmation; do not automatically
place orders, transfer stock, or make clinical recommendations. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
8. Unconfirmed Shipment — accessibility test: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Describe a keyboard and
screen-reader test for this case, including accessible status wording and a way to
understand risk without color. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
9. Unconfirmed Shipment — import security: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Create a safe-import test
for this case, treating file contents as untrusted and checking duplicate, malformed,
oversized, or ambiguous records as relevant. Preserve the existing architecture, make
the smallest useful change, and report the files changed and how the behavior was
validated.
10. Unconfirmed Shipment — data provenance: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Specify how source,
timestamp, and verification state should be retained and shown, so staff can inspect
where each input came from. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
11. Unconfirmed Shipment — property test: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Write a property-based
test for a sensible monotonic relationship in this case, and identify any assumptions
required for the property to hold. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
12. Unconfirmed Shipment — regression fixture: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Turn this case into a
small synthetic regression fixture with a stable expected outcome and a note explaining
why it matters. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
13. Unconfirmed Shipment — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Describe the dashboard
state for this case, including sorting or risk priority, visible caveats, and the next useful
action for a busy facility worker. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
14. Unconfirmed Shipment — mobile layout: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Specify how this case
should render on a narrow screen so the alert, explanation, timestamp, and human
action remain usable. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
15. Unconfirmed Shipment — audit event: In the stockout-prevention assistant, consider
this scenario: A medicine is below its reorder threshold and a shipment is mentioned in
notes but has no confirmation or expected date. Define the minimal audit event to
record when this case is assessed or acted on, excluding unnecessary personal data and
secrets. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
16. Unconfirmed Shipment — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Explain how to evaluate
a forecast for this case without temporal leakage; identify the proper split and relevant
metrics. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
17. Unconfirmed Shipment — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Analyze the operational
cost of a false positive and false negative in this case, and propose a validation-only
threshold selection method. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
18. Unconfirmed Shipment — failure-mode test: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Create a failure-mode
test for this case, including the unsafe behavior to prevent and the safe fallback the
application must show. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
19. Unconfirmed Shipment — plain-language rewrite: In the stockout-prevention
assistant, consider this scenario: A medicine is below its reorder threshold and a
shipment is mentioned in notes but has no confirmation or expected date. Write userfacing wording in plain language for this case, avoiding unexplained jargon, guarantees,
and clinical advice. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
20. Unconfirmed Shipment — README evidence: In the stockout-prevention assistant,
consider this scenario: A medicine is below its reorder threshold and a shipment is
mentioned in notes but has no confirmation or expected date. Draft a concise README
example for this case that distinguishes synthetic demonstration behavior from
validated real-world performance. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
Scenario: delayed confirmed shipment
1. Delayed Confirmed Shipment — unit-test design: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Write a deterministic unit test with
explicit inputs, expected result, and a clear assertion; do not rely on network access or
wall-clock time. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
2. Delayed Confirmed Shipment — boundary analysis: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Identify boundary conditions and
add tests immediately below, at, and above the relevant risk threshold; state the
expected classification for each. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
3. Delayed Confirmed Shipment — validation behavior: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Specify input validation and userfacing error behavior; reject ambiguous or invalid values rather than guessing or silently
coercing them. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
4. Delayed Confirmed Shipment — risk calculation: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Trace the stock-risk calculation
step by step, state the assumptions, and ensure every derived number can be
reproduced from the supplied inputs. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
5. Delayed Confirmed Shipment — alert explanation: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Draft the exact concise alert
explanation, showing the relevant inputs, data timestamp, rule triggered, and
uncertainty without implying certainty. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
6. Delayed Confirmed Shipment — uncertainty handling: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Define what the assistant can and
cannot conclude; use an insufficient-data or low-confidence outcome where warranted
instead of fabricating a probability. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
7. Delayed Confirmed Shipment — human workflow: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Design a human-reviewed
operational follow-up flow with explicit confirmation; do not automatically place
orders, transfer stock, or make clinical recommendations. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
8. Delayed Confirmed Shipment — accessibility test: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Describe a keyboard and screenreader test for this case, including accessible status wording and a way to understand
risk without color. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
9. Delayed Confirmed Shipment — import security: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Create a safe-import test for this
case, treating file contents as untrusted and checking duplicate, malformed, oversized,
or ambiguous records as relevant. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
10. Delayed Confirmed Shipment — data provenance: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Specify how source, timestamp,
and verification state should be retained and shown, so staff can inspect where each
input came from. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
11. Delayed Confirmed Shipment — property test: In the stockout-prevention assistant,
consider this scenario: A confirmed replenishment is delayed beyond the usual lead
time, and current stock may run out first. Write a property-based test for a sensible
monotonic relationship in this case, and identify any assumptions required for the
property to hold. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
12. Delayed Confirmed Shipment — regression fixture: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Turn this case into a small synthetic
regression fixture with a stable expected outcome and a note explaining why it matters.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
13. Delayed Confirmed Shipment — dashboard behavior: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Describe the dashboard state for
this case, including sorting or risk priority, visible caveats, and the next useful action for
a busy facility worker. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
14. Delayed Confirmed Shipment — mobile layout: In the stockout-prevention assistant,
consider this scenario: A confirmed replenishment is delayed beyond the usual lead
time, and current stock may run out first. Specify how this case should render on a
narrow screen so the alert, explanation, timestamp, and human action remain usable.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
15. Delayed Confirmed Shipment — audit event: In the stockout-prevention assistant,
consider this scenario: A confirmed replenishment is delayed beyond the usual lead
time, and current stock may run out first. Define the minimal audit event to record
when this case is assessed or acted on, excluding unnecessary personal data and
secrets. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
16. Delayed Confirmed Shipment — forecast evaluation: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Explain how to evaluate a forecast
for this case without temporal leakage; identify the proper split and relevant metrics.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
17. Delayed Confirmed Shipment — false-alert tradeoff: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Analyze the operational cost of a
false positive and false negative in this case, and propose a validation-only threshold
selection method. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
18. Delayed Confirmed Shipment — failure-mode test: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Create a failure-mode test for this
case, including the unsafe behavior to prevent and the safe fallback the application
must show. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
19. Delayed Confirmed Shipment — plain-language rewrite: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Write user-facing wording in plain
language for this case, avoiding unexplained jargon, guarantees, and clinical advice.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
20. Delayed Confirmed Shipment — README evidence: In the stockout-prevention
assistant, consider this scenario: A confirmed replenishment is delayed beyond the
usual lead time, and current stock may run out first. Draft a concise README example
for this case that distinguishes synthetic demonstration behavior from validated realworld performance. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
Scenario: partial delivery
1. Partial Delivery — unit-test design: In the stockout-prevention assistant, consider this
scenario: A purchase order is partly received; the remaining quantity has no confirmed
delivery date. Write a deterministic unit test with explicit inputs, expected result, and a
clear assertion; do not rely on network access or wall-clock time. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
2. Partial Delivery — boundary analysis: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Identify boundary conditions and add tests immediately
below, at, and above the relevant risk threshold; state the expected classification for
each. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
3. Partial Delivery — validation behavior: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Specify input validation and user-facing error behavior; reject
ambiguous or invalid values rather than guessing or silently coercing them. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
4. Partial Delivery — risk calculation: In the stockout-prevention assistant, consider this
scenario: A purchase order is partly received; the remaining quantity has no confirmed
delivery date. Trace the stock-risk calculation step by step, state the assumptions, and
ensure every derived number can be reproduced from the supplied inputs. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
5. Partial Delivery — alert explanation: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Draft the exact concise alert explanation, showing the relevant
inputs, data timestamp, rule triggered, and uncertainty without implying certainty.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
6. Partial Delivery — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: A purchase order is partly received; the remaining quantity has
no confirmed delivery date. Define what the assistant can and cannot conclude; use an
insufficient-data or low-confidence outcome where warranted instead of fabricating a
probability. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
7. Partial Delivery — human workflow: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Design a human-reviewed operational follow-up flow with
explicit confirmation; do not automatically place orders, transfer stock, or make clinical
recommendations. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
8. Partial Delivery — accessibility test: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Partial Delivery — import security: In the stockout-prevention assistant, consider this
scenario: A purchase order is partly received; the remaining quantity has no confirmed
delivery date. Create a safe-import test for this case, treating file contents as untrusted
and checking duplicate, malformed, oversized, or ambiguous records as relevant.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
10. Partial Delivery — data provenance: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Specify how source, timestamp, and verification state should
be retained and shown, so staff can inspect where each input came from. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
11. Partial Delivery — property test: In the stockout-prevention assistant, consider this
scenario: A purchase order is partly received; the remaining quantity has no confirmed
delivery date. Write a property-based test for a sensible monotonic relationship in this
case, and identify any assumptions required for the property to hold. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
12. Partial Delivery — regression fixture: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Turn this case into a small synthetic regression fixture with a
stable expected outcome and a note explaining why it matters. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
13. Partial Delivery — dashboard behavior: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Describe the dashboard state for this case, including sorting or
risk priority, visible caveats, and the next useful action for a busy facility worker.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
14. Partial Delivery — mobile layout: In the stockout-prevention assistant, consider this
scenario: A purchase order is partly received; the remaining quantity has no confirmed
delivery date. Specify how this case should render on a narrow screen so the alert,
explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Partial Delivery — audit event: In the stockout-prevention assistant, consider this
scenario: A purchase order is partly received; the remaining quantity has no confirmed
delivery date. Define the minimal audit event to record when this case is assessed or
acted on, excluding unnecessary personal data and secrets. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
16. Partial Delivery — forecast evaluation: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Explain how to evaluate a forecast for this case without
temporal leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. Partial Delivery — false-alert tradeoff: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Analyze the operational cost of a false positive and false
negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Partial Delivery — failure-mode test: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Create a failure-mode test for this case, including the unsafe
behavior to prevent and the safe fallback the application must show. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Partial Delivery — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: A purchase order is partly received; the remaining quantity has
no confirmed delivery date. Write user-facing wording in plain language for this case,
avoiding unexplained jargon, guarantees, and clinical advice. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
20. Partial Delivery — README evidence: In the stockout-prevention assistant, consider
this scenario: A purchase order is partly received; the remaining quantity has no
confirmed delivery date. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: expiry risk
1. Expiry Risk — unit-test design: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Write a deterministic unit
test with explicit inputs, expected result, and a clear assertion; do not rely on network
access or wall-clock time. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
2. Expiry Risk — boundary analysis: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Identify boundary
conditions and add tests immediately below, at, and above the relevant risk threshold;
state the expected classification for each. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
3. Expiry Risk — validation behavior: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Specify input validation
and user-facing error behavior; reject ambiguous or invalid values rather than guessing
or silently coercing them. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
4. Expiry Risk — risk calculation: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Trace the stock-risk
calculation step by step, state the assumptions, and ensure every derived number can
be reproduced from the supplied inputs. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
5. Expiry Risk — alert explanation: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Draft the exact concise
alert explanation, showing the relevant inputs, data timestamp, rule triggered, and
uncertainty without implying certainty. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
6. Expiry Risk — uncertainty handling: In the stockout-prevention assistant, consider
this scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Define what the assistant
can and cannot conclude; use an insufficient-data or low-confidence outcome where
warranted instead of fabricating a probability. Preserve the existing architecture, make
the smallest useful change, and report the files changed and how the behavior was
validated.
7. Expiry Risk — human workflow: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Design a human-reviewed
operational follow-up flow with explicit confirmation; do not automatically place
orders, transfer stock, or make clinical recommendations. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
8. Expiry Risk — accessibility test: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Describe a keyboard and
screen-reader test for this case, including accessible status wording and a way to
understand risk without color. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
9. Expiry Risk — import security: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Create a safe-import test
for this case, treating file contents as untrusted and checking duplicate, malformed,
oversized, or ambiguous records as relevant. Preserve the existing architecture, make
the smallest useful change, and report the files changed and how the behavior was
validated.
10. Expiry Risk — data provenance: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Specify how source,
timestamp, and verification state should be retained and shown, so staff can inspect
where each input came from. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
11. Expiry Risk — property test: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Write a property-based test
for a sensible monotonic relationship in this case, and identify any assumptions
required for the property to hold. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
12. Expiry Risk — regression fixture: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Turn this case into a small
synthetic regression fixture with a stable expected outcome and a note explaining why
it matters. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
13. Expiry Risk — dashboard behavior: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Describe the dashboard
state for this case, including sorting or risk priority, visible caveats, and the next useful
action for a busy facility worker. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
14. Expiry Risk — mobile layout: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Specify how this case
should render on a narrow screen so the alert, explanation, timestamp, and human
action remain usable. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
15. Expiry Risk — audit event: In the stockout-prevention assistant, consider this scenario:
Some on-hand units expire before the expected time they would be consumed; lot-level
quantities and expiry dates are present. Define the minimal audit event to record when
this case is assessed or acted on, excluding unnecessary personal data and secrets.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
16. Expiry Risk — forecast evaluation: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Explain how to evaluate a
forecast for this case without temporal leakage; identify the proper split and relevant
metrics. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
17. Expiry Risk — false-alert tradeoff: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Analyze the operational
cost of a false positive and false negative in this case, and propose a validation-only
threshold selection method. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
18. Expiry Risk — failure-mode test: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Create a failure-mode test
for this case, including the unsafe behavior to prevent and the safe fallback the
application must show. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
19. Expiry Risk — plain-language rewrite: In the stockout-prevention assistant, consider
this scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Write user-facing wording
in plain language for this case, avoiding unexplained jargon, guarantees, and clinical
advice. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
20. Expiry Risk — README evidence: In the stockout-prevention assistant, consider this
scenario: Some on-hand units expire before the expected time they would be
consumed; lot-level quantities and expiry dates are present. Draft a concise README
example for this case that distinguishes synthetic demonstration behavior from
validated real-world performance. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
Scenario: duplicate import rows
1. Duplicate Import Rows — unit-test design: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Duplicate Import Rows — boundary analysis: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Duplicate Import Rows — validation behavior: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Specify input validation and user-facing error behavior;
reject ambiguous or invalid values rather than guessing or silently coercing them.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
4. Duplicate Import Rows — risk calculation: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Duplicate Import Rows — alert explanation: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Draft the exact concise alert explanation, showing the
relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Duplicate Import Rows — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Define what the assistant can and cannot conclude; use
an insufficient-data or low-confidence outcome where warranted instead of fabricating
a probability. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
7. Duplicate Import Rows — human workflow: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Design a human-reviewed operational follow-up flow
with explicit confirmation; do not automatically place orders, transfer stock, or make
clinical recommendations. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
8. Duplicate Import Rows — accessibility test: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Describe a keyboard and screen-reader test for this
case, including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Duplicate Import Rows — import security: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Duplicate Import Rows — data provenance: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Duplicate Import Rows — property test: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Duplicate Import Rows — regression fixture: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Turn this case into a small synthetic regression fixture
with a stable expected outcome and a note explaining why it matters. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Duplicate Import Rows — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Describe the dashboard state for this case, including
sorting or risk priority, visible caveats, and the next useful action for a busy facility
worker. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
14. Duplicate Import Rows — mobile layout: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Specify how this case should render on a narrow screen
so the alert, explanation, timestamp, and human action remain usable. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Duplicate Import Rows — audit event: In the stockout-prevention assistant, consider
this scenario: An uploaded inventory file contains duplicate rows for the same facility,
medicine, lot, and date. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Duplicate Import Rows — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Explain how to evaluate a forecast for this case without
temporal leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. Duplicate Import Rows — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Analyze the operational cost of a false positive and false
negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Duplicate Import Rows — failure-mode test: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Duplicate Import Rows — plain-language rewrite: In the stockout-prevention
assistant, consider this scenario: An uploaded inventory file contains duplicate rows for
the same facility, medicine, lot, and date. Write user-facing wording in plain language
for this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Duplicate Import Rows — README evidence: In the stockout-prevention assistant,
consider this scenario: An uploaded inventory file contains duplicate rows for the same
facility, medicine, lot, and date. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: conflicting counts
1. Conflicting Counts — unit-test design: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Write a deterministic unit test with explicit inputs, expected
result, and a clear assertion; do not rely on network access or wall-clock time. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
2. Conflicting Counts — boundary analysis: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Conflicting Counts — validation behavior: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Conflicting Counts — risk calculation: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Conflicting Counts — alert explanation: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Draft the exact concise alert explanation, showing the relevant
inputs, data timestamp, rule triggered, and uncertainty without implying certainty.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
6. Conflicting Counts — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Define what the assistant can and cannot conclude;
use an insufficient-data or low-confidence outcome where warranted instead of
fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Conflicting Counts — human workflow: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Design a human-reviewed operational follow-up flow with
explicit confirmation; do not automatically place orders, transfer stock, or make clinical
recommendations. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
8. Conflicting Counts — accessibility test: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Conflicting Counts — import security: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Create a safe-import test for this case, treating file contents as
untrusted and checking duplicate, malformed, oversized, or ambiguous records as
relevant. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
10. Conflicting Counts — data provenance: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Specify how source, timestamp, and verification state should
be retained and shown, so staff can inspect where each input came from. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
11. Conflicting Counts — property test: In the stockout-prevention assistant, consider this
scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Conflicting Counts — regression fixture: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Turn this case into a small synthetic regression fixture
with a stable expected outcome and a note explaining why it matters. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Conflicting Counts — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Describe the dashboard state for this case, including
sorting or risk priority, visible caveats, and the next useful action for a busy facility
worker. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
14. Conflicting Counts — mobile layout: In the stockout-prevention assistant, consider
this scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Specify how this case should render on a narrow screen so the
alert, explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Conflicting Counts — audit event: In the stockout-prevention assistant, consider this
scenario: Two authorized sources report different current quantities for the same
medicine at one facility. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Conflicting Counts — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Explain how to evaluate a forecast for this case
without temporal leakage; identify the proper split and relevant metrics. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
17. Conflicting Counts — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Analyze the operational cost of a false positive and
false negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Conflicting Counts — failure-mode test: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Conflicting Counts — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Write user-facing wording in plain language for this
case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Conflicting Counts — README evidence: In the stockout-prevention assistant,
consider this scenario: Two authorized sources report different current quantities for
the same medicine at one facility. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: unit mismatch
1. Unit Mismatch — unit-test design: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Unit Mismatch — boundary analysis: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Unit Mismatch — validation behavior: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Specify input validation and user-facing error behavior;
reject ambiguous or invalid values rather than guessing or silently coercing them.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
4. Unit Mismatch — risk calculation: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Unit Mismatch — alert explanation: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Draft the exact concise alert explanation, showing the
relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Unit Mismatch — uncertainty handling: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Define what the assistant can and cannot conclude; use
an insufficient-data or low-confidence outcome where warranted instead of fabricating
a probability. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
7. Unit Mismatch — human workflow: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Design a human-reviewed operational follow-up flow
with explicit confirmation; do not automatically place orders, transfer stock, or make
clinical recommendations. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
8. Unit Mismatch — accessibility test: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Describe a keyboard and screen-reader test for this
case, including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Unit Mismatch — import security: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Unit Mismatch — data provenance: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Unit Mismatch — property test: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Unit Mismatch — regression fixture: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Turn this case into a small synthetic regression fixture
with a stable expected outcome and a note explaining why it matters. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Unit Mismatch — dashboard behavior: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Describe the dashboard state for this case, including
sorting or risk priority, visible caveats, and the next useful action for a busy facility
worker. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
14. Unit Mismatch — mobile layout: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Specify how this case should render on a narrow screen
so the alert, explanation, timestamp, and human action remain usable. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Unit Mismatch — audit event: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Define the minimal audit event to record when this case
is assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. Unit Mismatch — forecast evaluation: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Explain how to evaluate a forecast for this case without
temporal leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. Unit Mismatch — false-alert tradeoff: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Analyze the operational cost of a false positive and false
negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Unit Mismatch — failure-mode test: In the stockout-prevention assistant, consider this
scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Unit Mismatch — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: One record reports bottles and another reports tablets, but no
verified conversion factor is configured. Write user-facing wording in plain language for
this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Unit Mismatch — README evidence: In the stockout-prevention assistant, consider
this scenario: One record reports bottles and another reports tablets, but no verified
conversion factor is configured. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: demand spike
1. Demand Spike — unit-test design: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Write a deterministic unit test with explicit inputs,
expected result, and a clear assertion; do not rely on network access or wall-clock time.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
2. Demand Spike — boundary analysis: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Demand Spike — validation behavior: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Specify input validation and user-facing error
behavior; reject ambiguous or invalid values rather than guessing or silently coercing
them. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
4. Demand Spike — risk calculation: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. Demand Spike — alert explanation: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Draft the exact concise alert explanation, showing the
relevant inputs, data timestamp, rule triggered, and uncertainty without implying
certainty. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
6. Demand Spike — uncertainty handling: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Define what the assistant can and cannot conclude;
use an insufficient-data or low-confidence outcome where warranted instead of
fabricating a probability. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
7. Demand Spike — human workflow: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Design a human-reviewed operational follow-up flow
with explicit confirmation; do not automatically place orders, transfer stock, or make
clinical recommendations. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
8. Demand Spike — accessibility test: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Describe a keyboard and screen-reader test for this
case, including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Demand Spike — import security: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Create a safe-import test for this case, treating file
contents as untrusted and checking duplicate, malformed, oversized, or ambiguous
records as relevant. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
10. Demand Spike — data provenance: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Specify how source, timestamp, and verification state
should be retained and shown, so staff can inspect where each input came from.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
11. Demand Spike — property test: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Write a property-based test for a sensible monotonic
relationship in this case, and identify any assumptions required for the property to
hold. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
12. Demand Spike — regression fixture: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Turn this case into a small synthetic regression fixture
with a stable expected outcome and a note explaining why it matters. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
13. Demand Spike — dashboard behavior: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Describe the dashboard state for this case, including
sorting or risk priority, visible caveats, and the next useful action for a busy facility
worker. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
14. Demand Spike — mobile layout: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Specify how this case should render on a narrow
screen so the alert, explanation, timestamp, and human action remain usable. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Demand Spike — audit event: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Define the minimal audit event to record when this
case is assessed or acted on, excluding unnecessary personal data and secrets.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
16. Demand Spike — forecast evaluation: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Explain how to evaluate a forecast for this case
without temporal leakage; identify the proper split and relevant metrics. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
17. Demand Spike — false-alert tradeoff: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Analyze the operational cost of a false positive and
false negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Demand Spike — failure-mode test: In the stockout-prevention assistant, consider this
scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Create a failure-mode test for this case, including the
unsafe behavior to prevent and the safe fallback the application must show. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Demand Spike — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: Recent use is much higher than the preceding baseline, but the
cause is unknown and the history is short. Write user-facing wording in plain language
for this case, avoiding unexplained jargon, guarantees, and clinical advice. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
20. Demand Spike — README evidence: In the stockout-prevention assistant, consider
this scenario: Recent use is much higher than the preceding baseline, but the cause is
unknown and the history is short. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: seasonal pattern
1. Seasonal Pattern — unit-test design: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Write a deterministic unit test with explicit
inputs, expected result, and a clear assertion; do not rely on network access or wallclock time. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
2. Seasonal Pattern — boundary analysis: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Seasonal Pattern — validation behavior: In the stockout-prevention assistant,
consider this scenario: Several years of dated demand history suggest recurring
seasonal use, but the current season is not yet complete. Specify input validation and
user-facing error behavior; reject ambiguous or invalid values rather than guessing or
silently coercing them. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
4. Seasonal Pattern — risk calculation: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Trace the stock-risk calculation step by step,
state the assumptions, and ensure every derived number can be reproduced from the
supplied inputs. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
5. Seasonal Pattern — alert explanation: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Draft the exact concise alert explanation,
showing the relevant inputs, data timestamp, rule triggered, and uncertainty without
implying certainty. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
6. Seasonal Pattern — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: Several years of dated demand history suggest recurring
seasonal use, but the current season is not yet complete. Define what the assistant can
and cannot conclude; use an insufficient-data or low-confidence outcome where
warranted instead of fabricating a probability. Preserve the existing architecture, make
the smallest useful change, and report the files changed and how the behavior was
validated.
7. Seasonal Pattern — human workflow: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Design a human-reviewed operational
follow-up flow with explicit confirmation; do not automatically place orders, transfer
stock, or make clinical recommendations. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
8. Seasonal Pattern — accessibility test: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Describe a keyboard and screen-reader test
for this case, including accessible status wording and a way to understand risk without
color. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
9. Seasonal Pattern — import security: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Create a safe-import test for this case,
treating file contents as untrusted and checking duplicate, malformed, oversized, or
ambiguous records as relevant. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
10. Seasonal Pattern — data provenance: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Specify how source, timestamp, and
verification state should be retained and shown, so staff can inspect where each input
came from. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
11. Seasonal Pattern — property test: In the stockout-prevention assistant, consider this
scenario: Several years of dated demand history suggest recurring seasonal use, but the
current season is not yet complete. Write a property-based test for a sensible
monotonic relationship in this case, and identify any assumptions required for the
property to hold. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
12. Seasonal Pattern — regression fixture: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Turn this case into a small synthetic
regression fixture with a stable expected outcome and a note explaining why it matters.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
13. Seasonal Pattern — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: Several years of dated demand history suggest recurring
seasonal use, but the current season is not yet complete. Describe the dashboard state
for this case, including sorting or risk priority, visible caveats, and the next useful action
for a busy facility worker. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
14. Seasonal Pattern — mobile layout: In the stockout-prevention assistant, consider this
scenario: Several years of dated demand history suggest recurring seasonal use, but the
current season is not yet complete. Specify how this case should render on a narrow
screen so the alert, explanation, timestamp, and human action remain usable. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
15. Seasonal Pattern — audit event: In the stockout-prevention assistant, consider this
scenario: Several years of dated demand history suggest recurring seasonal use, but the
current season is not yet complete. Define the minimal audit event to record when this
case is assessed or acted on, excluding unnecessary personal data and secrets.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
16. Seasonal Pattern — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: Several years of dated demand history suggest recurring
seasonal use, but the current season is not yet complete. Explain how to evaluate a
forecast for this case without temporal leakage; identify the proper split and relevant
metrics. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
17. Seasonal Pattern — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: Several years of dated demand history suggest recurring
seasonal use, but the current season is not yet complete. Analyze the operational cost
of a false positive and false negative in this case, and propose a validation-only
threshold selection method. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
18. Seasonal Pattern — failure-mode test: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Create a failure-mode test for this case,
including the unsafe behavior to prevent and the safe fallback the application must
show. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
19. Seasonal Pattern — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: Several years of dated demand history suggest recurring
seasonal use, but the current season is not yet complete. Write user-facing wording in
plain language for this case, avoiding unexplained jargon, guarantees, and clinical
advice. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
20. Seasonal Pattern — README evidence: In the stockout-prevention assistant, consider
this scenario: Several years of dated demand history suggest recurring seasonal use,
but the current season is not yet complete. Draft a concise README example for this
case that distinguishes synthetic demonstration behavior from validated real-world
performance. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
Scenario: intermittent connectivity
1. Intermittent Connectivity — unit-test design: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Write a deterministic unit test with explicit
inputs, expected result, and a clear assertion; do not rely on network access or wallclock time. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
2. Intermittent Connectivity — boundary analysis: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Identify boundary conditions and add tests
immediately below, at, and above the relevant risk threshold; state the expected
classification for each. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
3. Intermittent Connectivity — validation behavior: In the stockout-prevention
assistant, consider this scenario: A clinic is offline and viewing a cached inventory
snapshot whose last synchronization time is visible. Specify input validation and userfacing error behavior; reject ambiguous or invalid values rather than guessing or silently
coercing them. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
4. Intermittent Connectivity — risk calculation: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Trace the stock-risk calculation step by step,
state the assumptions, and ensure every derived number can be reproduced from the
supplied inputs. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
5. Intermittent Connectivity — alert explanation: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Draft the exact concise alert explanation,
showing the relevant inputs, data timestamp, rule triggered, and uncertainty without
implying certainty. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
6. Intermittent Connectivity — uncertainty handling: In the stockout-prevention
assistant, consider this scenario: A clinic is offline and viewing a cached inventory
snapshot whose last synchronization time is visible. Define what the assistant can and
cannot conclude; use an insufficient-data or low-confidence outcome where warranted
instead of fabricating a probability. Preserve the existing architecture, make the
smallest useful change, and report the files changed and how the behavior was
validated.
7. Intermittent Connectivity — human workflow: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Design a human-reviewed operational followup flow with explicit confirmation; do not automatically place orders, transfer stock, or
make clinical recommendations. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
8. Intermittent Connectivity — accessibility test: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Describe a keyboard and screen-reader test
for this case, including accessible status wording and a way to understand risk without
color. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
9. Intermittent Connectivity — import security: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Create a safe-import test for this case,
treating file contents as untrusted and checking duplicate, malformed, oversized, or
ambiguous records as relevant. Preserve the existing architecture, make the smallest
useful change, and report the files changed and how the behavior was validated.
10. Intermittent Connectivity — data provenance: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Specify how source, timestamp, and
verification state should be retained and shown, so staff can inspect where each input
came from. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
11. Intermittent Connectivity — property test: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Write a property-based test for a sensible
monotonic relationship in this case, and identify any assumptions required for the
property to hold. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
12. Intermittent Connectivity — regression fixture: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Turn this case into a small synthetic
regression fixture with a stable expected outcome and a note explaining why it matters.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
13. Intermittent Connectivity — dashboard behavior: In the stockout-prevention
assistant, consider this scenario: A clinic is offline and viewing a cached inventory
snapshot whose last synchronization time is visible. Describe the dashboard state for
this case, including sorting or risk priority, visible caveats, and the next useful action for
a busy facility worker. Preserve the existing architecture, make the smallest useful
change, and report the files changed and how the behavior was validated.
14. Intermittent Connectivity — mobile layout: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Specify how this case should render on a
narrow screen so the alert, explanation, timestamp, and human action remain usable.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
15. Intermittent Connectivity — audit event: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Define the minimal audit event to record
when this case is assessed or acted on, excluding unnecessary personal data and
secrets. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
16. Intermittent Connectivity — forecast evaluation: In the stockout-prevention
assistant, consider this scenario: A clinic is offline and viewing a cached inventory
snapshot whose last synchronization time is visible. Explain how to evaluate a forecast
for this case without temporal leakage; identify the proper split and relevant metrics.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
17. Intermittent Connectivity — false-alert tradeoff: In the stockout-prevention
assistant, consider this scenario: A clinic is offline and viewing a cached inventory
snapshot whose last synchronization time is visible. Analyze the operational cost of a
false positive and false negative in this case, and propose a validation-only threshold
selection method. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
18. Intermittent Connectivity — failure-mode test: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Create a failure-mode test for this case,
including the unsafe behavior to prevent and the safe fallback the application must
show. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
19. Intermittent Connectivity — plain-language rewrite: In the stockout-prevention
assistant, consider this scenario: A clinic is offline and viewing a cached inventory
snapshot whose last synchronization time is visible. Write user-facing wording in plain
language for this case, avoiding unexplained jargon, guarantees, and clinical advice.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
20. Intermittent Connectivity — README evidence: In the stockout-prevention assistant,
consider this scenario: A clinic is offline and viewing a cached inventory snapshot
whose last synchronization time is visible. Draft a concise README example for this case
that distinguishes synthetic demonstration behavior from validated real-world
performance. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
Scenario: rare stockout event
1. Rare Stockout Event — unit-test design: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Write a deterministic unit test with explicit inputs, expected
result, and a clear assertion; do not rely on network access or wall-clock time. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
2. Rare Stockout Event — boundary analysis: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Identify boundary conditions and add tests immediately
below, at, and above the relevant risk threshold; state the expected classification for
each. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
3. Rare Stockout Event — validation behavior: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Specify input validation and user-facing error behavior; reject
ambiguous or invalid values rather than guessing or silently coercing them. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
4. Rare Stockout Event — risk calculation: In the stockout-prevention assistant, consider
this scenario: The benchmark contains many non-stockout days and very few labeled
stockout events. Trace the stock-risk calculation step by step, state the assumptions,
and ensure every derived number can be reproduced from the supplied inputs.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
5. Rare Stockout Event — alert explanation: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Draft the exact concise alert explanation, showing the relevant
inputs, data timestamp, rule triggered, and uncertainty without implying certainty.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
6. Rare Stockout Event — uncertainty handling: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Define what the assistant can and cannot conclude; use an
insufficient-data or low-confidence outcome where warranted instead of fabricating a
probability. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
7. Rare Stockout Event — human workflow: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Design a human-reviewed operational follow-up flow with
explicit confirmation; do not automatically place orders, transfer stock, or make clinical
recommendations. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
8. Rare Stockout Event — accessibility test: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. Rare Stockout Event — import security: In the stockout-prevention assistant, consider
this scenario: The benchmark contains many non-stockout days and very few labeled
stockout events. Create a safe-import test for this case, treating file contents as
untrusted and checking duplicate, malformed, oversized, or ambiguous records as
relevant. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
10. Rare Stockout Event — data provenance: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Specify how source, timestamp, and verification state should
be retained and shown, so staff can inspect where each input came from. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
11. Rare Stockout Event — property test: In the stockout-prevention assistant, consider
this scenario: The benchmark contains many non-stockout days and very few labeled
stockout events. Write a property-based test for a sensible monotonic relationship in
this case, and identify any assumptions required for the property to hold. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
12. Rare Stockout Event — regression fixture: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Turn this case into a small synthetic regression fixture with a
stable expected outcome and a note explaining why it matters. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
13. Rare Stockout Event — dashboard behavior: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Describe the dashboard state for this case, including sorting or
risk priority, visible caveats, and the next useful action for a busy facility worker.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
14. Rare Stockout Event — mobile layout: In the stockout-prevention assistant, consider
this scenario: The benchmark contains many non-stockout days and very few labeled
stockout events. Specify how this case should render on a narrow screen so the alert,
explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. Rare Stockout Event — audit event: In the stockout-prevention assistant, consider this
scenario: The benchmark contains many non-stockout days and very few labeled
stockout events. Define the minimal audit event to record when this case is assessed or
acted on, excluding unnecessary personal data and secrets. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
16. Rare Stockout Event — forecast evaluation: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Explain how to evaluate a forecast for this case without
temporal leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. Rare Stockout Event — false-alert tradeoff: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Analyze the operational cost of a false positive and false
negative in this case, and propose a validation-only threshold selection method.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
18. Rare Stockout Event — failure-mode test: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Create a failure-mode test for this case, including the unsafe
behavior to prevent and the safe fallback the application must show. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. Rare Stockout Event — plain-language rewrite: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Write user-facing wording in plain language for this case,
avoiding unexplained jargon, guarantees, and clinical advice. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
20. Rare Stockout Event — README evidence: In the stockout-prevention assistant,
consider this scenario: The benchmark contains many non-stockout days and very few
labeled stockout events. Draft a concise README example for this case that
distinguishes synthetic demonstration behavior from validated real-world performance.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
Scenario: new facility
1. New Facility — unit-test design: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Write a deterministic unit test with explicit inputs, expected result,
and a clear assertion; do not rely on network access or wall-clock time. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
2. New Facility — boundary analysis: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Identify boundary conditions and add tests immediately below,
at, and above the relevant risk threshold; state the expected classification for each.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
3. New Facility — validation behavior: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Specify input validation and user-facing error behavior; reject
ambiguous or invalid values rather than guessing or silently coercing them. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
4. New Facility — risk calculation: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Trace the stock-risk calculation step by step, state the
assumptions, and ensure every derived number can be reproduced from the supplied
inputs. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
5. New Facility — alert explanation: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Draft the exact concise alert explanation, showing the relevant
inputs, data timestamp, rule triggered, and uncertainty without implying certainty.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
6. New Facility — uncertainty handling: In the stockout-prevention assistant, consider
this scenario: A facility has little or no local history, but its medicine catalogue and
supplier lead time are known. Define what the assistant can and cannot conclude; use
an insufficient-data or low-confidence outcome where warranted instead of fabricating
a probability. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
7. New Facility — human workflow: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Design a human-reviewed operational follow-up flow with explicit
confirmation; do not automatically place orders, transfer stock, or make clinical
recommendations. Preserve the existing architecture, make the smallest useful change,
and report the files changed and how the behavior was validated.
8. New Facility — accessibility test: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Describe a keyboard and screen-reader test for this case,
including accessible status wording and a way to understand risk without color.
Preserve the existing architecture, make the smallest useful change, and report the files
changed and how the behavior was validated.
9. New Facility — import security: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Create a safe-import test for this case, treating file contents as
untrusted and checking duplicate, malformed, oversized, or ambiguous records as
relevant. Preserve the existing architecture, make the smallest useful change, and
report the files changed and how the behavior was validated.
10. New Facility — data provenance: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Specify how source, timestamp, and verification state should be
retained and shown, so staff can inspect where each input came from. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
11. New Facility — property test: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Write a property-based test for a sensible monotonic relationship
in this case, and identify any assumptions required for the property to hold. Preserve
the existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
12. New Facility — regression fixture: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Turn this case into a small synthetic regression fixture with a
stable expected outcome and a note explaining why it matters. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
13. New Facility — dashboard behavior: In the stockout-prevention assistant, consider
this scenario: A facility has little or no local history, but its medicine catalogue and
supplier lead time are known. Describe the dashboard state for this case, including
sorting or risk priority, visible caveats, and the next useful action for a busy facility
worker. Preserve the existing architecture, make the smallest useful change, and report
the files changed and how the behavior was validated.
14. New Facility — mobile layout: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Specify how this case should render on a narrow screen so the
alert, explanation, timestamp, and human action remain usable. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
15. New Facility — audit event: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Define the minimal audit event to record when this case is
assessed or acted on, excluding unnecessary personal data and secrets. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
16. New Facility — forecast evaluation: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Explain how to evaluate a forecast for this case without temporal
leakage; identify the proper split and relevant metrics. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
17. New Facility — false-alert tradeoff: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Analyze the operational cost of a false positive and false negative
in this case, and propose a validation-only threshold selection method. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
18. New Facility — failure-mode test: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Create a failure-mode test for this case, including the unsafe
behavior to prevent and the safe fallback the application must show. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.
19. New Facility — plain-language rewrite: In the stockout-prevention assistant, consider
this scenario: A facility has little or no local history, but its medicine catalogue and
supplier lead time are known. Write user-facing wording in plain language for this case,
avoiding unexplained jargon, guarantees, and clinical advice. Preserve the existing
architecture, make the smallest useful change, and report the files changed and how
the behavior was validated.
20. New Facility — README evidence: In the stockout-prevention assistant, consider this
scenario: A facility has little or no local history, but its medicine catalogue and supplier
lead time are known. Draft a concise README example for this case that distinguishes
synthetic demonstration behavior from validated real-world performance. Preserve the
existing architecture, make the smallest useful change, and report the files changed
and how the behavior was validated.