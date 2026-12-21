# Specification: AI onboarding strategy pack

Status: approved by Fred on 21 December 2026.

## 1. What this is

A worked consulting example. It shows how I would advise a UK retail bank on where AI should change customer onboarding and identity checks (KYC), and where it should not.

The client, "Northgate Bank", is fictional. Nobody commissioned or paid for this work. The market facts are real and sourced.

**Main reader:** someone deciding whether to hire or work with Fred, with about ten minutes to spare.
**Second reader:** a bank or consulting specialist who will check the detail.

**In scope:** personal current accounts for UK adults, opened in an app, from first screen to an open account.
**Out of scope:** business accounts, lending decisions, ongoing transaction monitoring, vendor selection, legal advice, and any code or prototype.

## 2. Real and invented

| Type | Rule | How it is marked |
|---|---|---|
| Market fact | Must be in `research/sources.md` first | Source number, such as [S7] |
| Northgate fact or figure | Must be in section 3 of this file, or be calculated from it | "(invented)" beside the figure, plus a notice at the top of each file |
| My judgement | Allowed, but must read as judgement | "I think", "my view", or a score with its reasoning |

- Every table that holds Northgate figures says "invented" in its heading. Every slide that mentions Northgate says so in its footer.
- If a useful fact cannot be sourced, it is left out.
- If sources disagree, the text says so.

## 3. Northgate Bank: the invented facts

These are fixed here so that every file uses the same numbers. All are invented.

| Item | Invented figure |
|---|---|
| Personal current account customers | 2.1 million |
| Branches | 140 |
| Current account applications a year | 240,000 |
| Approved automatically | 144,000 (60%) |
| Sent to manual review | 67,200 (28%) |
| Abandoned before any decision | 28,800 (12%) |
| Manual reviews: later approved | 53,760 (80% of reviews) |
| Manual reviews: declined | 5,376 (8% of reviews) |
| Manual reviews: customer gives up waiting | 8,064 (12% of reviews) |
| Accounts opened a year | 197,760 (82.4% of applications) |
| Median wait for a manual review | 3 working days |
| Average handling time for each review | 40 minutes |
| Review workload | 44,800 hours a year |
| Productive hours for each reviewer | 1,400 a year |
| Review team | 38 people: 32 reviewers, 6 leads and quality checkers |
| Full cost of a reviewer hour | £28, or about £1.25 million a year in total |

**Northgate's situation (invented):** the app replaced a branch-led process four years ago. Identity checks come from one outside supplier. Rules for sending cases to review have been added over time and rarely removed. The board wants faster onboarding without a rise in fraud or a regulatory finding.

## 4. Research method

1. Search the web, then open each page and read it. A search result snippet is not a source.
2. Record it in `sources.md` before using it anywhere else.
3. Prefer sources in this order: regulators, law and government; company annual reports and official product or help pages; industry bodies; reputable press only where nothing better exists, marked as such.
4. Record the publication date as well as the access date. Flag anything older than two years.
5. A bank's claim about itself is reported as its claim: "Bank X says", not as proven fact.

**Entry format:** number, title, publisher, URL, publication date, date accessed, exact claim (a short quote where possible), where it is used, and confidence (high, medium or low, with a reason).

**Topics to source:** money laundering rules and customer due diligence; FCA expectations on AI, consumer outcomes and vulnerable customers; ICO guidance on biometric data and automated decisions, including any recent change in the law; digital identity policy; fraud and account misuse figures; account switching figures; what banks say publicly about onboarding and AI.

**Apps to compare:** Monzo, Starling, Chase UK, Barclays and NatWest. This mixes newer app-based banks with long-established ones. If public information on one is too thin, I will swap in Revolut or Lloyds and say so.

## 5. Working position for the point of view

This is the argument I will test against the evidence. If the evidence points elsewhere, I will change it and tell you.

> Banks should use AI to help honest customers get through the checks and to help staff decide faster. They should not use it to refuse people. Fast approval for simple cases is becoming ordinary, so the real difference between banks will be how well they treat the customers who fail the first automatic check.

**Where I expect to say AI should not be used:** making the final decision to refuse a customer; clearing or confirming a possible sanctions match alone; deciding whether to report suspicious activity; serving as the only route for people who cannot or will not use face checks; and replacing a fixed rule that already gives the right answer.

## 6. Deliverables

Built in this order. "Done when" is the test each must pass.

| # | File | Contents | Done when |
|---|---|---|---|
| 1 | `research/sources.md` | Numbered source list in the format above | Every URL has been opened and every claim matched to its page |
| 2 | `research/onboarding-comparison.md` | One table across five apps: eligibility, documents, face check, stated time to open, what happens if checks fail, non-app routes. Short notes on each app and what differs | Every cell has a source or says "not found in public sources". "Fred's own walkthrough notes" is present and empty, with two blank templates |
| 3 | `pov/point-of-view.md` | The argument in section 5, about 2,000 words | 1,800 to 2,200 words, a clear position, the strongest counter-argument answered, sources cited by number |
| 4 | `strategy/opportunity-map.md` | Ten opportunities, scored and ranked | Each score has a written reason, and at least two show plain rules beating AI |
| 5 | `strategy/target-operating-model.md` | Owners, decisions kept with people, controls, 12-month roadmap | Each decision and control has one named role; each phase has an exit test |
| 6 | `deck/` | 12 slides as `.pptx` and PDF | Every title is a full sentence, both files match, and every slide has been checked by eye |
| 7 | `rfp/northgate-rfp.md` and `rfp/response.md` | Mock RFP and Fred's response | The RFP fits two A4 pages; the response covers approach, team, timeline, assumptions and risks |
| 8 | `workshop/half-day-plan.md` | Half-day design thinking workshop | Timings add up to four hours including breaks; every exercise has an output and an owner |
| 9 | `README.md` | What this is, what is real, what is invented, ten-minute reading route | A new reader can follow it without other context |

### Opportunity scoring

Value, feasibility and risk are each scored from 1 to 5. A high risk score is bad.

**Priority = value + feasibility + (6 - risk)**, giving a total out of 15. Anything with a risk score of 5 is ruled out whatever its total.

| # | Candidate | Expected answer |
|---|---|---|
| 1 | Live help with taking a usable ID photo | AI |
| 2 | Reading ID documents and spotting forgeries | AI, with human review of doubtful cases |
| 3 | Matching a face to an ID and checking the person is present | AI, with another route available |
| 4 | Drafting case summaries for reviewers | AI, with the reviewer deciding |
| 5 | Sorting likely false alerts in name screening | AI may sort, a person clears |
| 6 | Spotting likely fraud or money mule applications | AI may flag, a person decides |
| 7 | Answering customer questions during the application | AI, within narrow limits |
| 8 | Checking samples of completed reviews for errors | AI may pick cases, a person judges |
| 9 | Basic eligibility: age, residency, existing customer | **Plain rules** |
| 10 | Deciding which cases must have extra checks | **Plain rules** |

### Draft deck titles

1. Northgate should use AI to help customers through checks, not to refuse them.
2. Four in ten Northgate applicants do not get an automatic approval.
3. The delay sits in manual review, not in the app.
4. UK banking apps now ask new customers for broadly similar things.
5. The rules allow AI in onboarding but leave the bank accountable.
6. Ten opportunities were scored, and only some deserve money now.
7. Three uses of AI should come first.
8. In two places, plain rules beat AI.
9. Some decisions must stay with a person.
10. Each control needs one named owner.
11. The work fits into 12 months, with a stop or go decision at each phase.
12. The board needs to make three decisions now.

Titles 4, 5, 6 and 7 may change once the research and scoring are finished.

### Roadmap outline

- **Months 1 to 3:** measure the current process, remove outdated review rules, agree owners and controls.
- **Months 4 to 6:** test the first uses on a small scale, with people checking every result.
- **Months 7 to 9:** extend what passed and stop what failed.
- **Months 10 to 12:** move into normal operation, with an independent review.

### RFP response limits

- The only named person is Fred. Other roles are described as roles, with a note on who would need to fill them.
- No past clients, projects, results or testimonials.
- No fee, because the brief does not ask for one. The response says this was left out on purpose.

## 7. Writing rules

- British English, short sentences, plain words. Technical terms are explained on first use.
- No em dashes. No buzzwords, such as "leverage", "seamless", "transformative", "unlock", "cutting-edge" or "game-changer".
- First person singular where Fred is giving a view.
- Nothing suggests that this was a paid engagement.

## 8. Final checks

- Every source number used in any file exists in `sources.md`, and every source listed is used.
- Every statement about a real bank has a source number.
- Every Northgate figure matches section 3 and is labelled invented.
- Searches for em dashes, buzzwords and American spellings come back clean.
- Links work, word counts are met, and all 12 slides are checked by eye in both formats.
- No private details, such as personal email addresses, appear in the files or the commit history.

At the end, Fred gets a list of every claim I was unsure of, with the source, the reason for doubt and what to check. It is given to him directly and is not added to the repo.
