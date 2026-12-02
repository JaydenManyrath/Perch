# Comparing Black-Box, White-Box and Usage-Based Testing on Perch, a Housing and Social Platform for Interns

Jayden Manyrath and Koen Gennis | CS 5314/7314 Software Testing and Quality Assurance, Fall 2026 | Final Project Report

## Abstract

This report describes how we applied four formal testing techniques to Perch, a Next.js and Supabase web application that helps interns find sublets, friends and events in a new city, and what we learned by comparing them. Finite state machine testing (FSM, black-box) covered the booking lifecycle and the onboarding flow. Partition testing (PT, black-box) covered the affordability and housing-verdict rules. Control flow testing (CFT, white-box) covered the listing-expiry, booking-transition and data-fallback code. Usage-based statistical testing (UBST) driven by a Markov chain operational profile replayed randomly generated user sessions in a real browser. The repository's existing 499-case test suite served as the baseline. Across four test-fix-retest rounds we found 16 defects that the baseline missed entirely, 15 through the four techniques and one through a code walkthrough, three of them of high severity: hourly pay read as a yearly salary, a fabricated booking success when the server refused a request, and a negotiation feature that failed whenever the app ran without live keys. No defect was found by more than one technique, and each technique found the kind of defect its model targets. All 16 defects were fixed and retested, branch coverage of the targeted modules rose from 77.3% to 82.8%, and usage-based session reliability under the projected profile rose from 0.83 to 1.00. We conclude that the techniques are complementary rather than interchangeable, that building a model is itself an effective defect-finding activity, and that white-box and usage-based testing reach failures that black-box tests cannot see.

## 1. Introduction

Perch is a web application for students relocating for a summer internship. A new user onboards by uploading an offer letter, from which the app extracts the employer, role, dates and pay and computes an estimated take-home income and rent budget. The user then browses local events, swipes through a deck of short-term sublets, requests to book one, checks whether it fits their budget, lease dates and commute on a "negotiate" screen, messages other interns and views the city on a map. One of us developed Perch before the course; the other joined as an independent tester.

The goal was not only to test Perch but to compare testing techniques on it. We matched four techniques from the course to the parts of Perch whose risks they address, measured the existing test suite as a baseline, and compared the techniques on applicability, effectiveness and cost. Sections 2 to 4 describe the problem, strategy and baseline; Sections 5 to 8 present each technique's model, test cases and results; Section 9 analyzes the results across techniques; and Sections 10 to 12 cover lessons learned, follow-up actions and a summary. The full defect log and detailed test tables are in the appendix.

## 2. Background and Problem

Perch combines three kinds of behavior that are hard to test well. Booking is state-dependent: a request moves a listing through requested, approved and booked states, the listing becomes "taken" when a booking is confirmed, and the specification requires that stale or taken listings never surface and that at most one live hold exists per listing. Correctness therefore depends on the order of events and on who performs them. The housing-verdict rules are a deterministic rule engine over numbers and dates (rent against budget, take-home pay from salary and tax brackets, the lease window against the stay, walking minutes and safety flags), full of thresholds and boundaries. Finally, every data access in the client falls back to built-in "fixture" sample data when a live call fails or no keys are configured, which keeps the app usable as a demo but creates many branches that ordinary use rarely exercises.

Before the project, Perch had 499 automated Vitest cases, written alongside features rather than derived from models. Nobody knew which kinds of defects they could find, how much of the risky code they reached, or how reliable the app would be in typical use. Our problem was therefore twofold: to find defects systematically in the highest-risk features, and to learn which technique is most applicable, effective and cost-efficient for each kind of feature, using the existing suite as the point of comparison.

## 3. Strategy and Test Environment

Our strategy paired each technique with the behavior it suits best, while keeping booking as common ground that several techniques touch so results could be compared on the same code. FSM testing took the booking lifecycle and onboarding, which are sequences of states; PT took the finance and verdict rules, which are functions of numeric and date inputs; CFT took the expiry job, the booking-transition procedure and the client fallback, whose risk lies in rarely taken branches; and Markov-chain UBST covered the whole app, because it tests what users do most and yields a reliability estimate.

Every technique followed the same cycle. We built the model from the specification rather than the code, so that the model could disagree with the implementation; derived test cases with a stated coverage criterion; ran round 1 on the unmodified code; logged each defect with a severity and an Orthogonal Defect Classification (ODC) type and trigger [3]; fixed it; and retested, over four rounds in total. Each fix came with a test that fails on the old code, and a GitHub Actions workflow now runs all suites on every push.

Unit-level and route-level tests ran in Vitest against an in-memory fake of the Supabase database that enforces the "one live hold per listing" unique index, which made runs fast and repeatable. Browser-level tests (the onboarding FSM and all UBST sessions) ran in Chromium through Playwright against a production build in fixture mode, which needs no keys or login. During the initial code walkthrough we found that fixture mode is not a thin stub but a second implementation of the booking rules, used by default whenever keys are absent, so we ran the booking FSM against both the live API route handlers and the fixture data source. This turned out to matter a great deal (Section 5).

## 4. Baseline Measurement

Before writing any new test we measured the existing suite. It contains 499 test cases, of which 492 pass and 7 are skipped because they require live credentials, and it runs in about ten seconds. We measured branch coverage on the modules our techniques target using the V8 coverage tool. We targeted 14 modules; two of them, the book and confirm API routes, have bracketed paths that the coverage filter did not match, so all coverage figures in this report are over the remaining 12. Branch coverage was 76.7% when first measured and 77.3% when re-measured on the final code in the same run as our own suites, which is the figure we use for all comparisons. The baseline never executed the listing-expiry job at all (0% branch coverage on its route), covered only 62.5% of the safety scout and about two thirds of the data-fallback module, and never forced the server-side booking transition to fail. Most importantly, the baseline passed completely on the original code, so it detected none of the 16 defects reported below. It is the reference point for every comparison in Section 9.

## 5. Finite State Machine Testing: Booking Lifecycle and Onboarding

### 5.1 Model construction

The booking model was built from three specification sources: the deterministic booking state machine in the project contract (requested, approved, booked, with decline and cancel as releases), the README rule that stale or taken listings never surface, and the one-live-hold database rule. We defined a state as the pair (latest booking status, listing status), which gives seven states: listed (S0), requested (S1), approved (S2), booked with the listing taken (S3), declined (S4), cancelled (S5) and stale (S6). Thirteen valid transitions connect them over eight events: an intern's request, a second intern's request, approve, decline, confirm, cancel, relist and the daily expire job. Figure 1 shows the model.

![Figure 1. Booking lifecycle state machine. Each arrow is one valid transition (T01-T13); S3, booked with the listing taken, is highlighted.](report-figures/fig1-booking-fsm.png){w=4.8}

The onboarding model has eight states, one per screen from offer upload (O1) through review of the parsed fields (O2), account creation, Spotify, Google Maps Takeout, photo and "find your flock" to done (O8). Its most important element is the guard on leaving the review screen: Continue may be enabled only when the required fields are present, every low-confidence field has been reviewed by the user, and the end date is not before the start date. The full onboarding model and its test table are in Appendix C.

### 5.2 Test cases

We used four coverage criteria for the booking model. Transition coverage required every valid transition (T01 to T13) to be exercised at least once. For sneak paths we derived 18 invalid combinations of state, event and actor (I01 to I18), such as approving an already booked stay, a second intern requesting a held listing, or relisting a taken listing; each must be rejected with HTTP 403 (wrong actor) or 409 (wrong state) and must leave the state unchanged. Path coverage added five multi-event paths from S0 (P01 to P05) that end by checking the invariant "at most one live hold per listing". Finally, two concurrency cases checked races: two interns requesting the same listing at the same instant (C01), and an owner approving twice at once (C02). Table 1 summarizes the resulting suites.

| Suite | Implementation under test | Cases | Failed in round 1 | Defects |
| --- | --- | --- | --- | --- |
| Booking FSM, live path | API route handlers over the in-memory database | 40 | 2 | D01, D02 |
| Booking FSM, fixture path | Built-in fixture data source (default mode) | 24 | 8 | D03-D06 |
| Onboarding FSM | Production build in Chromium (Playwright) | 10 | 1 | D08 |
| Model construction | (found before any test ran) | - | - | D07 |

Table 1. FSM test suites and round 1 results (the fixture suite had 19 cases in round 1 and was extended to 24 when the missing cancel transition was added).

### 5.3 Results and discussion

In round 1, 11 FSM cases failed and traced to seven defects; an eighth was found by building the model. On the live path, sneak path I13 showed that a subletter could relist a listing while its booking was still booked, which would put a taken place back on the market (D01). Concurrency case C01 showed that when two interns requested the same listing at the same instant, the database correctly allowed only one hold, but the loser received a 500 server error instead of a clean 409 "already taken" response (D02). The fixture path fared much worse: it let booked or declined bookings be approved or declined again (D03), accepted requests on held, taken or stale listings and so ignored the one-live-hold rule (D04), relisted taken listings (D05), and used a 14-day freshness window instead of the specified 7 days (D06). In the browser, onboarding case OB-T12 showed that the review screen accepted an end date before the start date (D08).

The most instructive defect, D07, was found before any test ran. Drawing every transition required by the contract showed that the booker's cancel transitions (T06 to T08) existed in the booking library but had no API route and no fixture method, so a user could never actually cancel. Building the model, not executing it, exposed a missing function. Two further observations stand out. Half of all FSM defects (D03 to D06) were in the fixture path, which is the configuration the app actually runs in by default and which we would not have tested first without the code walkthrough. And every FSM defect depends on the order of events or on two actors interacting, which no single-input technique could express. After the fixes, including a new cancel route, all 74 FSM cases pass.

## 6. Partition Testing: Finance and Verdict Rules

### 6.1 Model construction

For PT we partitioned seven input dimensions into valid and invalid equivalence classes and chose test cases on both sides of every boundary. The dimensions were rent against the affordable budget, salary feeding the affordable rent, annual salary against tax brackets (computing take-home pay), the cost-of-living index (computing a rent ceiling), the pay period as written in the offer letter, the lease window against the intern's stay, walking minutes to the nearest anchor location, and the safety flags with their pass/flag/fail roll-up. All expected values were computed by hand from the specification and the published 2025 single-filer tax constants, not read back from the code, so that a test could disagree with the implementation. Table 2 shows two of the partition tables; the remaining tables are in Appendix D.

| Dimension | Equivalence class | Example input | Expected | Test case | Round 1 |
| --- | --- | --- | --- | --- | --- |
| Rent vs. $2,000 budget | V1 under budget | $2,000 (edge) | pass | PB-02 | pass |
| | V2 up to 10% over | $2,001 / $2,200 (edges) | flag | PB-03, PB-04 | pass |
| | V3 more than 10% over | $2,201 (edge) | fail | PB-05 | pass |
| Pay period in offer letter | V annual | "Base salary: $145,000" | 145,000 | PF-20 | pass |
| | V hourly | "$45.00 per hour" | 93,600, flagged | PF-23 | fail (D09) |
| | V monthly | "$8,000 per month" | 96,000, flagged | PF-25 | fail (D09) |
| | X missing | (no salary) | null, flagged | PF-22 | pass |

Table 2. Excerpt of the partition model: two input dimensions with their classes, boundary cases and round 1 results.

### 6.2 Test cases and results

The 78 PT cases found four defects through ten failing cases in round 1. Notably, all 19 hand-computed tax and rent values matched the code exactly; the arithmetic for ordinary inputs was correct, and every defect sat in an unusual or invalid class. The most serious was D09: an offer letter stating "$45.00 per hour" was parsed as an annual salary of $45, with high confidence and no flag for the user to check. A $45 salary produces zero take-home pay, so every listing then fails the budget check. Weekly and monthly pay had the same problem. Because internship offers are very often hourly, this is a common input rather than a corner case, which is why we rated it high severity. The fix detects the pay period, annualizes it (2,080 hours, 52 weeks or 12 months) and flags the field for review.

The other three PT defects were in the negotiation route and the lease scout. When an offer letter contained a salary, the route discarded a lower budget that the intern had typed in, instead of using the smaller of the two (D10, found by PN-01). The route accepted malformed dates and stays where move-out came before move-in (D11, PN-03 and PN-04), and the lease scout then reported "Gap of NaN days" for bad dates and full coverage for an inverted stay (D12, PL-13 to PL-15). All four were fixed and all 78 cases pass. The PT results illustrate the value of explicitly including invalid classes: none of these defects would have been found by testing typical values, however many of them.

## 7. Control Flow Testing: Expiry, Transitions and Fallbacks

### 7.1 Model construction

For CFT we drew six control flow graphs from the source code and used branch (decision) coverage as the criterion, measured with the V8 coverage tool. Each test case names the graph edge it forces. Table 3 lists the graphs. The graphs for the freshness planner and pass cover the daily job that expires listings and pings owners; the expiry cron route adds rate limiting and authorization; the transition function and the server-side transition procedure cover every actor and status guard, including database write failures; and CFG-6 models the client's decision between live data and the fixture fallback for every booking action.

| Graph | Code under test | Decisions covered | Cases | Failed in round 1 |
| --- | --- | --- | --- | --- |
| CFG-1 | Freshness planner (expire or ping each listing) | status, missing or unparseable expiry, expiry boundary, sourced vs. owner listing | 8 | 0 |
| CFG-2 | Freshness pass (database reads and writes) | read error, nothing to expire, write error | 4 | 0 |
| CFG-3 | Expiry cron route | rate limit, authorization, pass success and failure | 4 | 0 |
| CFG-4 | Booking transition function | default arm, wrong-actor and wrong-status arms | 4 | 0 |
| CFG-5 | Server-side booking transition | booking not found, actor roles, write errors, listing release | 7 | 0 |
| CFG-6 | Client live/fixture fallback for booking actions | keys present, fetch error, 5xx, 4xx, unusable body | 10 | 4 (D13) |

Table 3. Control flow graphs, the decisions they cover, and test results.

### 7.2 Results and discussion

The CFT suite found no defects in the expiry and transition code, but it covered code the baseline never reached, which is valuable on its own: those modules now have tests that will catch future regressions. Figure 2 compares branch coverage per module with the baseline alone and with our suites added. The expiry cron route went from 0% to 87.5%, the safety scout from 62.5% to 88.9%, the booking transition module from 75.4% to 85.6%, and the lease scout to 100%. Over all 12 measured target modules, branch coverage rose from 77.3% to 82.8%.

![Figure 2. Branch coverage per target module, baseline suite alone versus baseline plus the course suites (same run, final code).](report-figures/fig2-coverage.png){w=5.2}

The fallback graph, CFG-6, exposed the one CFT defect, D13, which was rated high severity. The client treated every non-success response from the server the same way it treated a network outage: it fell back to fixture data. That is correct for an outage, but when the live server deliberately refused a booking, for example with 409 "listing already held" or 403 "you cannot book your own listing", the client took the same edge, created the booking locally in fixture data, and showed the user a successful request that did not exist on the server. Cases CF-35 to CF-38 forced the 4xx edge and failed. The important point is that no black-box test could have detected this: the screen looks identical whichever internal edge produced it, so only a test designed from the control flow could tell them apart. The fix adds a separate edge for 4xx responses that surfaces the refusal to the user, while genuine outages still degrade to the fixture data as designed.

## 8. Usage-Based Statistical Testing with a Markov Operational Profile

### 8.1 Model construction and data collection

The usage model is a Markov chain over the nine main screens of Perch plus a start state and an absorbing exit state. Because Perch is a new product with no production users, we could not measure field data; instead, the transition probabilities form a projected profile derived from the designed user journey (onboarding first, then the feed, the sublet deck and booking as the core loop) and team estimates of how often users move between screens. Table 4 shows the transition matrix.

| From \ To | Onb. | Feed | Deck | Listing | Book | Neg. | Map | Msgs | Profile | Exit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Start | .60 | .40 | | | | | | | | |
| Onboarding | | .85 | | | | | | | | .15 |
| Feed | | .10 | .35 | | | | .15 | .15 | .10 | .15 |
| Deck | | .10 | .20 | .45 | | .10 | | | | .15 |
| Listing | | | .45 | | .30 | | | .10 | | .15 |
| Booking | | | .30 | | | | | .25 | .15 | .30 |
| Negotiate | | | .30 | .40 | | | | | | .30 |
| Map | | .35 | .20 | | | | .15 | | | .30 |
| Messages | | .25 | | | | | | .30 | .15 | .30 |
| Profile | | .35 | .20 | | | | | .15 | | .30 |

Table 4. Projected usage profile (version projected-v1): probability of moving from each screen (row) to the next (column). Every row sums to 1.

Five automated checks validate the model: every row is a probability distribution, exit is reachable from every state, every screen is reachable from the start, the session generator is reproducible for a fixed seed, and the visit frequencies of 20,000 simulated sessions match the expected visits computed from the fundamental matrix N = (I - Q)^-1. The analysis predicts 5.3 screens per session, with the feed (1.50 visits) and the sublet deck (1.24) used most and booking (0.18) and negotiation (0.12) least, so most generated sessions exercise the feed and the deck. To replace the projection with measured data later, we built an opt-in pilot logger that records only screen names and timestamps in a volunteer's own browser.

### 8.2 Test execution and oracle

Each round generated 60 sessions from the profile with a new fixed seed, and an executor replayed each session in a fresh Chromium context, performing the user action for each transition and checking that the expected screen was reached. A session fails if a screen is not reached, the page throws an uncaught exception, the server returns a 5xx response, or a feature displays an error. Reliability per round is the Nelson estimate R = 1 - f/n with a 95% Wilson confidence interval [5], which handles values near 1.0 better than the normal approximation. Every failure was triaged first: two (UB-015 and UB-032) were mistakes in our own test driver, so we excluded them and report the raw figures in Appendix F.

### 8.3 Results

Table 5 and Figure 3 summarize the four rounds. Round 1 found D15: ten of the 60 sessions failed, all at the negotiation screen, because the negotiation route always required a signed-in user even though every other screen falls back to fixture data when no keys are set. The FSM and PT suites had tested that route with credentials mocked in, so only realistic usage in the app's default configuration exposed the failure. After D15 was fixed, round 2 found D16 in a single session: the swipe deck offered "Request to book" on a listing another intern already held, and the app then refused the request. The fix hides listings held by others from the deck. Round 3 re-ran the round 2 code with a new seed and round 4 ran after the D16 fix; neither found a failure.

| Round | Code under test | Failed sessions | Reliability | 95% interval | Driver false positives | Defects found |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | original | 10 of 60 | 0.833 | 0.72-0.91 | 1 | D15 |
| 2 | D15 fixed | 1 of 60 | 0.983 | 0.91-1.00 | 1 | D16 |
| 3 | same as round 2 | 0 of 60 | 1.000 | 0.94-1.00 | 0 | none |
| 4 | D16 fixed | 0 of 60 | 1.000 | 0.94-1.00 | 0 | none |

Table 5. Usage-based test rounds: Nelson reliability with 95% Wilson intervals, excluding triaged driver false positives.

![Figure 3. (a) Session reliability per round with 95% Wilson intervals. (b) Cumulative failures against cumulative sessions with the fitted Goel-Okumoto reliability growth model.](report-figures/fig3-reliability.png){w=5.8}

Fitting the Goel-Okumoto model m(t) = a(1 - e^(-bt)) to cumulative failures against cumulative sessions [2] gives a = 11.05 expected total failures and b = 0.0395 per session, predicting about 0.05 remaining failures. With four data points this is indicative only, but it agrees with the 120 consecutive passing sessions after the D16 fix. Even so, a round with zero failures in 60 sessions only bounds reliability above 0.94 at 95% confidence, which shows how many sessions a strong reliability claim requires.

Because the profile is projected, we checked how sensitive the estimate is to it. From the round 1 data we estimated each transition's failure probability and recomputed the reliability the chain predicts with one usage probability scaled by 0.5 or 1.5. The baseline prediction was 0.89. Scaling the booking or onboarding-abandonment probability moved it by less than 0.01, while scaling how often users open the negotiate screen moved it to 0.94 or 0.84. The estimate is sensitive exactly where the failures were, which is why we report reliability as conditional on the profile.

## 9. Analysis of Results Across Techniques

### 9.1 Defects by technique

Table 6 brings the results of Sections 4 to 8 together, and Figure 4 shows the number of defects each technique found. We found 16 defects in total against the baseline's zero: 15 through the four techniques and one, D14 (the negotiate screen sent hard-coded stay dates instead of the intern's own dates), through our code walkthrough, which we count separately for completeness. The full defect log is in Appendix A.

| Technique | Test cases | Defects | High severity | Kind of defect found |
| --- | --- | --- | --- | --- |
| Baseline (existing suite) | 499 | 0 | 0 | none |
| FSM (black-box) | 74 | 8 | 0 | event order, two actors, a missing transition |
| PT (black-box) | 78 | 4 | 1 | unusual and invalid input classes |
| CFT (white-box) | 37 | 1 | 1 | a hidden fallback branch |
| Markov UBST | 240 sessions | 2 | 1 | failures on common user paths |
| Code walkthrough | - | 1 | 0 | hard-coded configuration |

Table 6. Results by technique over all four rounds.

![Figure 4. Defects found by each technique (16 in total). The baseline suite found none.](report-figures/fig4-defects.png){w=4.6}

### 9.2 Applicability, effectiveness and cost

The most striking result is that no defect was found by two techniques, and each technique found exactly the kind of defect its model targets. Every FSM defect depends on the order of events or on two actors interacting, which a single input cannot express. Every PT defect sat in an unusual or invalid input class, while all ordinary calculations were correct. The CFT defect lies on an internal edge with no visible difference on screen, and the two UBST defects appeared only when realistic sessions ran the default configuration end to end. This supports choosing techniques by risk type, and suggests that relying on any single technique would have missed most of the defects.

Effectiveness depends on the measure. By count, FSM was most effective with eight defects, but weighted by severity, PT, CFT and UBST each found one of the three high-severity defects and FSM found none, because the live booking path was largely correct. Coverage tells a different story again: each technique alone covered less of the target code than the baseline (63.3% for FSM, 73.2% for PT, 75.7% for CFT), yet together they raised combined coverage from 77.3% to 82.8% because they reach the branches the baseline misses. Coverage and defect detection did not move together either: CFT produced the largest coverage gains but one defect, while PT found four defects in code the baseline already covered well.

Execution cost was low throughout: the FSM, PT and CFT suites each run in about a second, the onboarding browser run in about 11 seconds and a 60-session UBST round in about four minutes. The real cost was human effort in building and validating models, computing PT's expected values by hand, and triaging UBST failures, two of whose 13 failing sessions were our own driver's mistakes. PT had the highest up-front effort per defect and UBST the highest ongoing cost.

### 9.3 Defect classification

Table 7 classifies the defects by ODC defect type [3] and technique. The largest group is Checking, with half the defects: rules that the specification states but that were not enforced on every path, such as the one-live-hold rule in the fixture source or date ordering in onboarding and the negotiation route. Three of these Checking defects were in the fixture path the app runs by default. Algorithm defects (D09, D10) came from PT, Function defects (a missing transition and two usage failures) from FSM model construction and UBST, and the single Interface defect was the client misreading the server's refusal. By ODC trigger, the FSM defects were exposed by test sequencing and interaction, the PT defects by test variation, the CFT defect by a complex path, and the UBST defects by workload and usage, which again maps each technique to a distinct trigger.

| ODC defect type | FSM | PT | CFT | UBST | Walkthrough | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Checking | 6 | 2 | | | | 8 |
| Function | 1 | | | 2 | | 3 |
| Algorithm | | 2 | | | | 2 |
| Assignment | 1 | | | | 1 | 2 |
| Interface | | | 1 | | | 1 |
| Total | 8 | 4 | 1 | 2 | 1 | 16 |

Table 7. Defects by ODC defect type and technique.

By severity, three defects were high (D09, D13, D15), eight medium and five low. The high-severity defects share a pattern: each produced a plausible but wrong result for the user (an unaffordable budget, a fake booking, a broken feature on sample data) rather than an obvious crash, which helps explain why the baseline, written to confirm intended behavior, never noticed them.

### 9.4 Quality and reliability trend

Quality improved measurably across the rounds. In round 1, 24 of the 174 unit and route cases and one browser case failed; after the fixes all pass, the course suites have grown to 200 cases with regression tests for the later defects, and none of the 499 baseline tests regressed. To confirm that the tests detect real problems rather than being written to pass, we re-ran them on the original commit, where they fail 24 times, and the D16 regression tests fail four of five times on the code before that fix.

### 9.5 Threats to validity

Several limitations qualify these results. The unit and route tests used an in-memory database fake that reproduces the one rule that matters for booking but no other database behavior, and the browser runs used fixture data, so the reliability figures hold for that configuration. The operational profile is projected, so reliability is conditional on it, as the sensitivity analysis quantifies. Some expected results reflect design decisions made while fixing defects, such as annualizing hourly pay at 2,080 hours. Finally, because one of us wrote the application, some test ideas may share the developer's blind spots; building models from the specification rather than the code was our main safeguard.

## 10. Lessons Learned

The first lesson is that building a model is itself a defect-finding activity: the missing cancel transition (D07) was found simply by drawing every transition the contract requires, and computing PT's expected values by hand forced a close reading of the specification. Second, every implementation of a rule must be tested against the model. Half of the FSM defects were in the fixture path, which looked like a demo convenience but is the app's default configuration; testing only the live path, as originally planned, would have missed them.

Third, white-box and usage-based testing reach failures that black-box tests cannot: CFT found a fake booking success whose screen was identical to a real one, and UBST found a feature that failed only in the configuration users actually run, after FSM and PT had passed the same route with mocked credentials. Fourth, triage is a real cost of browser-level testing; two of our UBST failures were defects in our own driver, and documenting them rather than silently retrying kept the figures honest. Finally, coverage maps where tests have been but not whether they asked the right questions: the suite with the largest coverage gains found the fewest defects.

## 11. Follow-Up Actions

The most important follow-up is to run the pilot with 10 to 15 student volunteers using the opt-in logger, replace the projected profile with measured transition probabilities, and repeat the usage-based rounds and sensitivity analysis. Second, the usage-based rounds should be re-run against the deployed app with the live database, which the executor already supports through its base URL. Third, the specification should state whether onboarding progress must survive a reload; OB-T14 shows it does not, which we logged as an observation because the specification is silent. Fourth, data flow testing would suit the finance pipeline from offer letter to take-home pay to budget, where D09 and D10 occurred. Finally, completing the effort log would allow a quantitative cost comparison in defects found per hour.

## 12. Summary

We applied four formal testing techniques to Perch, each matched to one class of risk: FSM testing to booking and onboarding, partition testing to the finance and verdict rules, control flow testing to expiry, transitions and the data fallback, and Markov-chain usage-based testing to the whole app. Against an existing suite of 499 tests that found nothing, we found 16 defects, 15 of them through the four techniques and three of high severity, with no overlap between techniques. All 16 were fixed and retested. Branch coverage of the targeted code rose from 77.3% to 82.8%, and usage-based reliability under the projected profile rose from 0.83 to 1.00, with a reliability growth model predicting almost no remaining failures. The main conclusion is that the techniques are complementary: each reached defects the others could not, so a test strategy that combines them, chosen by the type of risk, is far more effective than adding more tests of one kind.

<!-- pagebreak -->

## References

[1] J. Tian, *Software Quality Engineering: Testing, Quality Assurance, and Quantifiable Improvement*. Hoboken, NJ: Wiley-IEEE Computer Society Press, 2005.

[2] A. L. Goel and K. Okumoto, "Time-dependent error-detection rate model for software reliability and other performance measures," *IEEE Transactions on Reliability*, vol. R-28, no. 3, pp. 206-211, 1979.

[3] R. Chillarege et al., "Orthogonal defect classification: A concept for in-process measurements," *IEEE Transactions on Software Engineering*, vol. 18, no. 11, pp. 943-956, 1992.

[4] J. D. Musa, "Operational profiles in software-reliability engineering," *IEEE Software*, vol. 10, no. 2, pp. 14-32, 1993.

[5] E. B. Wilson, "Probable inference, the law of succession, and statistical inference," *Journal of the American Statistical Association*, vol. 22, no. 158, pp. 209-212, 1927.

<!-- pagebreak -->

## Appendix (supporting material, not counted toward the page limit)

### Appendix A. Defect log

| Id | Defect | Technique (detected by) | Severity | ODC type | ODC trigger |
| --- | --- | --- | --- | --- | --- |
| D01 | Taken listing can be relisted while its booking is booked | FSM (I13, live) | Medium | Checking | Test sequencing |
| D02 | Loser of a simultaneous booking race gets 500 instead of 409 | FSM (C01, live) | Low | Checking | Test interaction |
| D03 | Fixture approve/decline ignore current status | FSM (I04, I05, I07, fixture) | Medium | Checking | Test sequencing |
| D04 | Fixture request ignores listing status and the one-live-hold rule | FSM (I09, I11, I12, fixture) | Medium | Checking | Test interaction |
| D05 | Fixture relist of a taken listing makes it available again | FSM (I13, fixture) | Low | Checking | Test sequencing |
| D06 | Fixture relist uses a 14-day window instead of 7 days | FSM (T12, fixture) | Low | Assignment | Test coverage |
| D07 | Booker cancel transition has no API route or fixture method | FSM (model construction) | Medium | Function | Test coverage |
| D08 | Onboarding accepts an end date before the start date | FSM (OB-T12, browser) | Medium | Checking | Test variation |
| D09 | Hourly, weekly or monthly pay read as annual salary | PT (PF-23 to PF-26) | High | Algorithm | Test variation |
| D10 | Negotiate route discards the stated budget when a salary is parsed | PT (PN-01) | Medium | Algorithm | Test interaction |
| D11 | Negotiate route accepts malformed and inverted stay dates | PT (PN-03, PN-04) | Medium | Checking | Test variation |
| D12 | Lease scout reports "Gap of NaN days" and covers inverted stays | PT (PL-13 to PL-15) | Low | Checking | Test variation |
| D13 | Live 4xx refusals fall back to a fabricated fixture success | CFT (CF-35 to CF-38) | High | Interface | Complex path |
| D14 | Negotiate screen sends hard-coded stay dates | Code walkthrough | Medium | Assignment | Design conformance |
| D15 | Negotiate scouts fail with 401 when the app runs without keys | UBST (round 1) | High | Function | Workload/usage |
| D16 | Deck offers "Request to book" on listings another intern holds | UBST (round 2) | Low | Function | Workload/usage |

Table A1. All 16 defects. Every defect was fixed and passed retest.

### Appendix B. Booking FSM test cases and round 1 results

| Cases | From state | Event | Expected | Live path | Fixture path |
| --- | --- | --- | --- | --- | --- |
| T01-T05, T09 | S0-S2, S4 | request, approve, decline, confirm | to-state per Figure 1 | pass | pass |
| T06-T08 | S1, S2, S3 | cancel (booker) | S5 | library only, no route (D07) | no method (D07) |
| T10, T11, T13 | S5, S0 | request, expire, relist | S1, S6, S0 | pass | not applicable |
| T12 | S6 | relist | S0 with 7-day window | pass | fail: 14-day window (D06) |
| I01, I14-I16 | various | wrong actor | 403, no change | pass | not applicable |
| I02, I03, I06, I08, I17, I18 | various | wrong state | 409, no change | pass | pass |
| I04, I05, I07 | S3, S3, S4 | approve, decline, approve | no change | pass | fail (D03) |
| I09-I11 | S1, S2, S3 | second request | 409 | pass | fail I09, I11 (D04) |
| I12 | S6 | request | 409 | pass | fail (D04) |
| I13 | S3 | relist | 409 | fail (D01) | fail (D05) |
| P01-P05 | S0 | multi-event paths | end state, one live hold | pass | pass where applicable |
| C01 | S0 | two requests at once | 201 and 409 | fail: 201 and 500 (D02) | not applicable |
| C02 | S1 | double approve at once | 200 and 409 | pass | not applicable |

Table B1. Booking FSM test design and round 1 results. All cases pass from round 2 onward.

### Appendix C. Onboarding FSM

The onboarding model has states O1 (upload offer), O2 (review parsed fields), O3 (account), O4 (Spotify), O5 (Maps Takeout), O6 (photo), O7 (find your flock) and O8 (done). The O2 to O3 transition is guarded: required fields present, every flagged field reviewed, and end date not before start date.

| Id | Covers | Round 1 | Round 2+ |
| --- | --- | --- | --- |
| OB-T01 | O1 to O2 (use sample offer) | pass | pass |
| OB-T02 | O2 guard false while flags are outstanding | pass | pass |
| OB-T03 | O2 guard true after reviewing flags | pass | pass |
| OB-T04 | O2 to O3 with a visible fallback (no silent identity swap) | pass | pass |
| OB-T05-T09 | skip path O3 to O8 | pass | pass |
| OB-T10 | continue path, add a friend in O7, reach O8 | pass | pass |
| OB-T11 | guard: empty employer disables Continue | pass | pass |
| OB-T12 | guard: end date before start date | fail (D08) | pass |
| OB-T13 | O2 self-loop: editing salary recomputes take-home | pass | pass |
| OB-T14 | reload in O5 | observation: returns to O1 | same |

Table C1. Onboarding FSM test cases, executed in Chromium.

### Appendix D. Remaining partition tables

| Dimension | Classes and boundary cases | Cases | Round 1 |
| --- | --- | --- | --- |
| Salary to take-home | negative, zero (invalid); below deduction; at 14,600 and 14,601; 12% band; 24% band; above Social Security wage base | PF-01 to PF-08 | pass |
| Cost-of-living index | 80, 100, 133, 152 (capped); zero, negative, NaN (invalid, national default) | PF-09 to PF-15 | pass |
| Other finance inputs | zero take-home, upfront cash, negative stipend or bonus | PF-16 to PF-19 | pass |
| Salary feeding budget | absent, zero, negative; ceiling above and below stated budget | PB-08 to PB-12, PN-01, PN-02 | PN-01 fail (D10) |
| Lease vs. stay | full cover; late start 1-7 and 8+ days; early end 7 and 8 days; both ends total 7 and 8; disjoint; missing; malformed; inverted | PL-01 to PL-15 | PL-13 to PL-15 fail (D12) |
| Negotiate route inputs | malformed stay, inverted stay, zero budget, one-day stay | PN-03 to PN-06 | PN-03, PN-04 fail (D11) |
| Walking minutes | 0, 10, 11, 20, 21, 60; no anchors; no coordinates | PR-01 to PR-08 | pass |
| Safety flags and roll-up | clean, note, scam, scam and note, null, partial; fail over flag over pass | PS-01 to PS-06, PA-01 to PA-04 | pass |

Table D1. Partition tables not shown in Section 6 (78 PT cases in total).

### Appendix E. Coverage per module

| Module | Baseline branch % | Baseline + course suites |
| --- | --- | --- |
| Expiry cron route | 0.0 | 87.5 |
| Negotiate route | 72.2 | 75.0 |
| Booking transitions (lib/bookings.ts) | 75.4 | 85.6 |
| Data source and fallback | 68.6 | 74.3 |
| Finance model | 83.9 | 87.9 |
| Budget scout | 100.0 | 100.0 |
| Lease scout | 81.3 | 100.0 |
| Routine scout | 84.6 | 92.9 |
| Safety scout | 62.5 | 88.9 |
| Scout roll-up | 83.3 | 83.3 |
| Offer-letter parser | 86.1 | 88.3 |
| Freshness pass | 90.9 | 94.7 |
| All 12 measured target modules | 77.3 | 82.8 |

Table E1. Branch coverage measured in the same run on the final code (round 4). The book and confirm API routes were also targeted but are not in the coverage output.

### Appendix F. Usage-based testing details

| Round | Raw failed sessions | Raw reliability | Excluded (driver) | Adjusted reliability |
| --- | --- | --- | --- | --- |
| 1 | 11 of 60 | 0.817 | UB-015: the driver reopened a listing it had already requested | 0.833 |
| 2 | 2 of 60 | 0.967 | UB-032: the driver looked for a tab bar on the negotiate page | 0.983 |
| 3 | 0 of 60 | 1.000 | none | 1.000 |
| 4 | 0 of 60 | 1.000 | none | 1.000 |

Table F1. Raw and adjusted reliability per round.

| Profile variant (round 1 failure data) | Predicted reliability |
| --- | --- |
| Projected profile | 0.890 |
| Booking probability x0.5 / x1.5 | 0.886 / 0.894 |
| Onboarding abandonment x0.5 / x1.5 | 0.885 / 0.896 |
| Negotiate probability x0.5 / x1.5 | 0.941 / 0.845 |

Table F2. Sensitivity of predicted reliability to the usage profile.

### Appendix G. Project artifacts

All models, test code and raw data are in the project repository. The models are in docs/testing/fsm, docs/testing/pt, docs/testing/cft and docs/testing/markov; the test code is in tests/course (unit and route suites) and tests/e2e (browser suites); raw results for every round are in docs/testing/results and docs/testing/ubst; and the defect log is docs/testing/defect-log.csv. Running npm run demo:summary prints every result in this report from the saved data, and docs/testing/demo/dashboard.html presents all models and test cases in one offline page.
