# Comparing Black-Box, White-Box, and Usage-Based Testing Techniques on Perch, a Full-Stack Housing and Social Platform for Interns: Final Report

Jayden Manyrath and Koen Gennis | CS 5314, Fall 2026 | Prof. Jeff Tian | Final Project Report | December 8, 2026

## Abstract

We tested Perch, a web app that helps interns find sublets, friends and events in a new city, using four techniques from the course: finite state machine testing (FSM) for booking and onboarding, partition testing (PT) for the budget and housing rules, control flow testing (CFT) for the expiry and fallback code, and usage-based statistical testing (UBST) with a Markov chain usage model. The app's existing 499-test suite was our baseline. Over four test-fix-retest rounds we found 16 defects that the baseline missed, three of them high severity, and no defect was found by more than one technique. All 16 were fixed and retested, branch coverage of the targeted code rose from 77.3% to 82.8%, and usage-based reliability rose from 0.83 to 1.00.

## 1. Introduction and Background

Perch is a Next.js and Supabase web app for students relocating for a summer internship. A user onboards by uploading an offer letter, from which the app reads their pay and dates and estimates a rent budget. They then browse local events, swipe through a deck of sublets, request to book one, check whether it fits their budget, lease dates and commute on a "negotiate" screen, and message other interns. One of us developed Perch before the course; the other joined as an independent tester.

Three parts of Perch carry most of the risk. Booking is state-dependent: a listing moves through requested, approved and booked, and the specification says a taken listing must never reappear and only one live booking may exist per listing. The housing rules are calculations over numbers and dates with many thresholds. Finally, every data call falls back to built-in sample ("fixture") data when the live server fails or no keys are set, which creates branches that normal use rarely reaches. Perch already had 499 automated tests, but they were written alongside features rather than from models, and nobody knew what kinds of defects they could catch. Our goal was to find defects in these risky areas and to compare which technique works best for which kind of feature. This report continues our progress report of October 29, which covered the FSM, PT and CFT work; Section 3 summarizes what changed since then.

## 2. Strategy and Baseline

We used four techniques from the course: FSM testing, partition testing with boundary testing, control flow testing, and Markov chain usage-based testing. We matched each technique to the risk it suits best: FSM to booking and onboarding (sequences of states), PT to the budget and housing rules (numeric and date inputs), CFT to the expiry job and the fallback code (rarely taken branches), and UBST to the whole app (what users do most). Each technique followed the same cycle: build the model from the specification rather than the code, derive test cases, run round 1 on the original code, log and fix each defect, and retest. We ran four rounds in total.

Unit and route tests ran in Vitest against an in-memory copy of the database, and browser tests ran in Chromium with Playwright against the app in its default sample-data mode. During an initial code walkthrough we noticed that sample-data mode is actually a second implementation of the booking rules, and it is what the app uses whenever no keys are configured, so we tested booking against both the live code path and the sample-data path.

Before writing any tests we measured the existing suite. It has 499 tests (492 pass, 7 skipped because they need live credentials) and reached 77.3% branch coverage on the modules we targeted, but it never ran the listing-expiry job and barely touched the fallback code. It passed completely on the original code, so it found none of the defects described below.

## 3. Changes Since the Progress Report

At the time of the progress report, the FSM, PT and CFT suites had been built and run, 14 defects had been logged and 12 of them fixed, and the Markov usage model had been built but not yet used for testing. Since then we ran four rounds of usage-based testing, which found two more defects (D15 and D16), and we fixed the two defects that were still open: the missing cancel route (D07) and the hard-coded stay dates on the negotiate screen (D14). Adding the cancel route also added five sample-data tests, so the FSM suite grew from 69 to 74 cases. All of our suites now run automatically on every push through GitHub Actions.

Three parts of the plan changed. The volunteer pilot did not take place, so the usage model still uses our estimated probabilities rather than measured ones. The usage-based sessions ran against the app in its default sample-data mode instead of the live environment. And the effort log was not completed, so we compare cost by how long the tests take to run rather than by hours spent. Finally, the progress report gave branch coverage as 76.7% before and 83.3% after, from separate runs; in this report both figures were re-measured on the final code in the same run, giving 77.3% and 82.8%.

## 4. Finite State Machine Testing: Booking and Onboarding

### 4.1 Model

We built the booking model from the project specification rather than from the code, so that the model could disagree with the implementation. The specification gave us three rules: a booking moves from requested to approved to booked, a taken or stale listing must never be offered again, and only one live booking may exist per listing. A state is the pair (latest booking status, listing status), which gives seven states: listed (S0), requested (S1), approved (S2), booked with the listing taken (S3), declined (S4), cancelled (S5) and stale (S6). Thirteen valid transitions connect them, shown in Figure 1. We also built an eight-state model of the onboarding screens, from uploading the offer letter (O1) and reviewing the fields the app read from it (O2) through account creation, connecting music and map history, adding a photo and finding friends, to done (O8). Its key rule is a guard on leaving the review screen: Continue may only be enabled once the required fields are filled in, every field the app was unsure about has been checked by the user, and the end date is not before the start date.

![Figure 1. Booking state machine. Each arrow is one valid transition (T01-T13).](report-figures/fig1-booking-fsm.png){w=4.8}

### 4.2 Test cases and results

From the model we derived tests for every valid transition (T01-T13), 18 invalid "sneak path" transitions that must be refused and leave the state unchanged (I01-I18, such as approving a booking twice or booking a listing someone else holds), five longer paths, and two cases where two users act at the same moment. We ran these against both the live path and the sample-data path, and ran ten onboarding tests in a real browser. Table 1 summarizes the results.

| Suite | Cases | Failed in round 1 | Defects found |
| --- | --- | --- | --- |
| Booking, live path | 40 | 2 | D01, D02 |
| Booking, sample-data path | 24 | 8 | D03-D06 |
| Onboarding (browser) | 10 | 1 | D08 |
| Building the model | - | - | D07 |

Table 1. FSM test suites and round 1 results.

On the live path, a subletter could relist a listing that was already booked (D01), and when two interns requested the same listing at the same instant the loser got a server error instead of an "already taken" message (D02). The sample-data path was much weaker: it let finished bookings be approved again (D03), ignored the one-booking-per-listing rule (D04), relisted taken listings (D05) and used a 14-day expiry window instead of 7 (D06). In the browser, onboarding accepted an end date before the start date (D08). D07 was found before any test ran: while drawing the model we saw that the specification allows a booker to cancel, but the app had no way to do it. After the fixes, all 74 FSM tests pass.

Table 2 shows a few of the individual test cases that found defects, to illustrate how each case comes directly from the model. Each case starts from a known state, applies one event (or, for C01, two events at once), and checks both the response and the resulting state.

| Test | Start state | Event | Expected result | Round 1 result |
| --- | --- | --- | --- | --- |
| I13 | S3 (booked) | subletter relists the listing | refused, listing stays taken | accepted on both paths (D01, D05) |
| C01 | S0 (listed) | two interns request at the same instant | one request succeeds, the other is told the listing is taken | second intern got a server error (D02) |
| I04 | S3 (booked) | owner approves again | refused, no change | sample-data path changed the booking (D03) |
| T12 | S6 (stale) | owner relists | listed again with a 7-day expiry | sample-data path used 14 days (D06) |
| OB-T12 | O2 (review) | enter an end date before the start date | Continue stays disabled | Continue was enabled (D08) |

Table 2. Selected FSM test cases that found defects in round 1.

Two observations stand out from these results. Half of the FSM defects (D03 to D06) were on the sample-data path, which is the configuration the app runs in by default; if we had only tested the live path, as we originally planned, we would have missed them. And every FSM defect depends on the order of events or on two users acting at once, which a technique that looks at one input at a time could not express.

## 5. Partition Testing: Budget and Housing Rules

### 5.1 Model

For the budget and housing rules we used partition testing with boundary testing. We split each input into valid and invalid equivalence classes and tested both sides of every boundary. The inputs were rent against the budget, salary and tax brackets, the cost-of-living index, the pay period written in the offer letter, the lease dates against the intern's stay, walking time and safety flags. We computed all expected values by hand from the specification and the published 2025 tax tables, not from the code's output, so a test could disagree with the code. For example, the budget rule passes rent up to the budget, flags rent up to 10% over, and fails anything beyond, so the boundary cases are $2,000, $2,001, $2,200 and $2,201 against a $2,000 budget. In total the model produced 78 test cases across the seven inputs. Table 3 shows part of the model.

| Input | Class | Example input | Expected | Test | Round 1 |
| --- | --- | --- | --- | --- | --- |
| Rent vs. $2,000 budget | under budget | $2,000 | pass | PB-02 | pass |
| | up to 10% over | $2,001, $2,200 | flag | PB-03, PB-04 | pass |
| | more than 10% over | $2,201 | fail | PB-05 | pass |
| Pay period in offer | annual | "$145,000" | 145,000 | PF-20 | pass |
| | hourly | "$45.00 per hour" | 93,600 | PF-23 | fail (D09) |
| | monthly | "$8,000 per month" | 96,000 | PF-25 | fail (D09) |

Table 3. Part of the partition model, with boundary cases and round 1 results.

### 5.2 Test cases and results

The 78 PT tests found four defects. All ordinary calculations were correct; every defect was in an unusual or invalid class. The most serious was D09: an offer letter saying "$45.00 per hour" was read as a yearly salary of $45, so the app computed zero take-home pay and every listing failed the budget check. Weekly and monthly pay had the same problem, and since internship offers are often hourly we rated this high severity. The other three defects were in the negotiate feature: it ignored a budget the intern typed in when a salary was also present (D10), accepted malformed and backwards dates (D11), and then reported "Gap of NaN days" (D12). All four were fixed and all 78 tests pass. These results show why invalid classes need their own test cases: no number of tests with ordinary values would have found any of the four defects.

## 6. Control Flow Testing: Expiry and Fallback Code

### 6.1 Model

We drew six control flow graphs from the source code: the listing freshness planner, the freshness pass, the expiry job's route, the booking transition function, the server-side booking update, and the client's choice between live data and the sample-data fallback for booking actions. Our criterion was branch coverage, and each of the 37 test cases forces one specific branch, such as a database write failing or the server returning an error. Table 4 lists the graphs.

| Graph | Code under test | Example decisions | Cases | Failed in round 1 |
| --- | --- | --- | --- | --- |
| CFG-1 | Freshness planner | listing expires exactly now; owner vs. auto-sourced listing | 8 | 0 |
| CFG-2 | Freshness pass | database read or write fails | 4 | 0 |
| CFG-3 | Expiry job route | rate limited; not authorized | 4 | 0 |
| CFG-4 | Booking transition function | wrong user; wrong status | 4 | 0 |
| CFG-5 | Server-side booking update | booking not found; write fails | 7 | 0 |
| CFG-6 | Live vs. sample-data fallback | no keys; network error; server error; server refusal | 10 | 4 (D13) |

Table 4. Control flow graphs and their test results.

### 6.2 Test cases and results

The expiry and transition code had no defects, but the CFT tests reached code the baseline never ran: the expiry job's route went from 0% to 87.5% branch coverage and the booking module from 75.4% to 85.6%. Figure 2 shows branch coverage per module for the original tests alone and with our tests added. Overall, branch coverage of the targeted modules rose from 77.3% to 82.8%. The largest gains were in the modules the original tests had skipped (the expiry route and the safety check), while modules that were already well covered, such as the freshness pass, changed little.

![Figure 2. Branch coverage per module: the original tests alone versus the original tests plus ours.](report-figures/fig2-coverage.png){w=5.2}

The fallback graph found one high-severity defect, D13. The client treated every error from the server like a network outage and fell back to sample data. That is right for an outage, but when the server deliberately refused a booking (for example "listing already held"), the client created the booking in sample data and showed the user a successful request that did not exist. No black-box test could see this, because the screen looks the same either way; only a test written from the control flow could separate the two branches. The fix shows the server's refusal to the user while still falling back on real outages.

## 7. Usage-Based Statistical Testing

### 7.1 Model

For usage-based testing we followed the Markov chain approach to usage-based statistical testing in [1, Sec. 10.4-10.5]: each state is a screen, each transition carries the probability that a user takes it, and test cases are end-to-end sessions formed by following the transitions. Where [1] selects sessions by probability thresholds, we drew sessions at random according to the transition probabilities, so that frequently used paths appear in the tests as often as we expect them in real use. The model covers nine screens plus a start and an exit state. Perch has no real users yet, so the probabilities are our own estimates based on the designed user journey (Table 3). Each row gives the chance of going from one screen to each next screen, and every row adds up to 1. From the model we computed the expected number of visits to each screen per session: about 5.3 screens in total, with the event feed (1.5 visits) and the sublet deck (1.2) used most and booking (0.18) used least. This means most of the generated sessions exercise the feed and the deck, so problems there matter most for reliability.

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

Table 5. Usage model: the probability of moving from each screen (row) to the next (column).

### 7.2 Test cases and results

Each round generated 60 random sessions from the model and replayed each one in a real browser. A session failed if a screen did not load, the page crashed, the server returned an error, or a feature showed an error message. A typical session looks like Start, Feed, Sublet deck, Listing, Book, Exit, and the test script performs the matching click for each step and checks that the right screen appears. Reliability for a round is the fraction of sessions that passed, estimated with Nelson's input domain reliability model [1, Sec. 22.3]: R = 1 - f/n, where f of the n sessions failed. Two failures turned out to be bugs in our own test script rather than the app, so we excluded them. Table 6 shows the results.

| Round | Code tested | Failed sessions | Reliability | Defect found |
| --- | --- | --- | --- | --- |
| 1 | original | 10 of 60 | 0.83 | D15 |
| 2 | D15 fixed | 1 of 60 | 0.98 | D16 |
| 3 | same as round 2 | 0 of 60 | 1.00 | none |
| 4 | D16 fixed | 0 of 60 | 1.00 | none |

Table 6. Usage-based test rounds.

Round 1 found D15: the negotiate feature always required a logged-in user, so it failed whenever the app ran on sample data, which is its default mode. The FSM and PT tests had tested the same feature with a login mocked in, so only realistic usage exposed it. Round 2 found D16: the deck offered "Request to book" on a listing another intern already held, and the app then refused the request. After both fixes, rounds 3 and 4 ran 120 sessions without a failure.

## 8. Analysis of Results

Table 7 and Figure 3 compare the techniques. We found 16 defects in total: 15 through the four techniques and one, D14 (the negotiate screen used hard-coded dates instead of the intern's own), through our code walkthrough. The baseline found none.

| Technique | Test cases | Defects | High severity | Kind of defect found |
| --- | --- | --- | --- | --- |
| Baseline (existing suite) | 499 | 0 | 0 | none |
| FSM | 74 | 8 | 0 | wrong order of events, two users at once |
| PT | 78 | 4 | 1 | unusual and invalid inputs |
| CFT | 37 | 1 | 1 | a hidden fallback branch |
| UBST | 240 sessions | 2 | 1 | failures on common user paths |
| Code walkthrough | - | 1 | 0 | hard-coded dates |

Table 7. Results by technique.

![Figure 3. Defects found by each technique. The original test suite found none.](report-figures/fig3-defects.png){w=4.6}

The main result is that no defect was found by two techniques. Each technique found the kind of defect its model is built for: FSM found problems with the order of actions, PT found problems at unusual inputs, CFT found a branch with no visible effect on screen, and UBST found problems that only appear in realistic use. FSM found the most defects, but PT, CFT and UBST each found one of the three high-severity defects. Running the tests was cheap (each unit suite runs in about a second and a 60-session usage round in about four minutes); most of the effort went into building the models and investigating failures.

Coverage and defects did not line up. CFT added the most coverage but found only one defect, while PT found four defects in code the original tests already covered well. Coverage tells us which code was run, not whether the tests checked the right things.

Classifying the defects by the Orthogonal Defect Classification (ODC) defect types described in [1, Sec. 20.2], half of the 16 defects were Checking defects, meaning missing checks: rules in the specification that were not enforced everywhere, such as the one-booking-per-listing rule on the sample-data path. Three were rated high severity (D09, D13 and D15), eight medium and five low. Quality improved across the rounds: 25 tests failed in round 1 and none fail now, none of the 499 original tests broke, and usage-based reliability rose from 0.83 to 1.00. The full defect list is in Appendix A. Finally, to make sure our tests catch real problems rather than being written to pass, we re-ran them on the original code: they fail there and pass on the fixed code.

## 9. Lessons Learned

First, building a model finds defects on its own: we found the missing cancel feature (D07) just by drawing the state machine. Second, every version of a rule has to be tested. Half of the FSM defects were in the sample-data path, which we would have skipped if we had tested only the live code. Third, white-box and usage-based testing catch things black-box tests cannot: CFT found a fake success that looked correct on screen, and UBST found a feature that only broke in the app's default mode. Finally, browser tests need their failures checked by hand, since two of our usage failures were mistakes in our own test script.

## 10. Follow-Up Actions

The usage probabilities are estimates, so the next step is to collect real usage data from a small group of volunteers using the opt-in logger we built, update the model, and rerun the usage-based rounds. We would also rerun those rounds against the live database instead of sample data, and ask that the specification state whether onboarding progress should survive a page reload, which our tests showed it currently does not.

## 11. Summary

We tested Perch with four techniques, each matched to one kind of risk. Against an existing suite that found nothing, we found 16 defects, including three of high severity, and each technique found different defects from the others. All 16 were fixed and retested, branch coverage of the targeted code rose from 77.3% to 82.8%, and usage-based reliability rose from 0.83 to 1.00. Our conclusion is that these techniques complement each other, so combining them by type of risk finds far more than adding more tests of one kind.

<!-- pagebreak -->

## Reference

[1] J. Tian, *Software Quality Engineering: Testing, Quality Assurance, and Quantifiable Improvement*. Hoboken, NJ: Wiley-IEEE Computer Society Press, 2005.

<!-- pagebreak -->

## Appendix A. Defect Log

All models, test code and raw results are in the project repository under docs/testing and tests/course.

| Id | Defect | Found by | Severity |
| --- | --- | --- | --- |
| D01 | Taken listing can be relisted while booked | FSM (I13) | Medium |
| D02 | Loser of a simultaneous booking gets a server error | FSM (C01) | Low |
| D03 | Sample data lets finished bookings be approved or declined again | FSM (I04, I05, I07) | Medium |
| D04 | Sample data ignores the one-booking-per-listing rule | FSM (I09, I11, I12) | Medium |
| D05 | Sample data relists taken listings | FSM (I13) | Low |
| D06 | Sample data uses a 14-day expiry window instead of 7 | FSM (T12) | Low |
| D07 | Booker cannot cancel (no route or method) | FSM (building the model) | Medium |
| D08 | Onboarding accepts an end date before the start date | FSM (OB-T12) | Medium |
| D09 | Hourly, weekly or monthly pay read as yearly salary | PT (PF-23 to PF-26) | High |
| D10 | Negotiate ignores the intern's typed budget when a salary exists | PT (PN-01) | Medium |
| D11 | Negotiate accepts malformed and backwards dates | PT (PN-03, PN-04) | Medium |
| D12 | Lease check reports "Gap of NaN days" | PT (PL-13 to PL-15) | Low |
| D13 | Server refusal shown as a successful booking | CFT (CF-35 to CF-38) | High |
| D14 | Negotiate screen uses hard-coded stay dates | Code walkthrough | Medium |
| D15 | Negotiate fails when the app runs on sample data | UBST (round 1) | High |
| D16 | Deck offers listings another intern already holds | UBST (round 2) | Low |

Table A1. All 16 defects. Every defect was fixed and passed retest.

## Appendix B. Booking FSM Test Cases

| Cases | From | Event | Expected | Live path | Sample-data path |
| --- | --- | --- | --- | --- | --- |
| T01-T05, T09 | S0-S2, S4 | request, approve, decline, confirm | next state per Figure 1 | pass | pass |
| T06-T08 | S1-S3 | cancel | S5 | no route (D07) | no method (D07) |
| T12 | S6 | relist | S0, 7-day window | pass | fail (D06) |
| I02, I03, I06, I08, I17, I18 | various | wrong state | refused, no change | pass | pass |
| I04, I05, I07 | S3, S4 | approve or decline again | no change | pass | fail (D03) |
| I09, I11, I12 | S1, S3, S6 | request a held, taken or stale listing | refused | pass | fail (D04) |
| I13 | S3 | relist | refused | fail (D01) | fail (D05) |
| C01 | S0 | two requests at once | one succeeds, one refused | fail (D02) | - |

Table B1. Booking FSM test design with round 1 results. All cases pass after the fixes.
