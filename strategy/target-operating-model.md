# Target operating model for Northgate Bank

> **Northgate Bank is fictional. Its figures, job titles and dates are invented.** Market facts are real and carry a source number from [sources.md](../research/sources.md). Thresholds are my starting proposals, for the bank to challenge.

## Four principles

1. AI may help, sort and summarise. It does not refuse a customer.
2. Every decision and every control has one named owner.
3. There is always another way in for someone who cannot use the app or the face check.
4. Anything that cannot be switched off within a day does not go live.

## Who owns what

| Role (invented) | Owns |
|---|---|
| Chief Operating Officer | The whole programme, the budget and the stop or go decisions. Accountable senior manager |
| Head of Onboarding | The customer journey, eligibility rules, app wording and the other routes in |
| Money Laundering Reporting Officer (MLRO) | Review rules, extra checks, sanctions policy and decisions on suspicious activity reports |
| Head of Financial Crime Operations | The 38-person review team (invented), training and daily performance |
| Data Protection Officer | Advice on impact assessments, use of face data and people's rights over automated decisions |
| Head of Model Risk | Testing before launch, the list of AI tools in use, and monthly results |
| Head of Customer Support | Help for stuck applicants and for people in vulnerable circumstances |
| Chief Technology Officer | Systems, records, access and the off switch |
| Head of Supplier Management | Contracts, supplier tests and exit plans |
| Head of Internal Audit | Independent review, reporting to the board |

Good practice noted by the FCA includes making the senior manager for the business area accountable, with a separate owner for the technical side [S2]. This follows that pattern. Buying a tool does not pass on the responsibility: the FCA says firms are responsible for the AI they procure as well as the AI they build [S2].

## Which decisions stay with a person

| Decision | What AI may do | Who decides |
|---|---|---|
| Refuse an application, other than on a plain eligibility rule | Gather facts | Trained reviewer |
| Approve a case sent to review | Summarise the evidence | Trained reviewer |
| Approve a simple case that passes every rule | Read the document, match the face | Rules, with a person on request |
| Close a possible sanctions match | Set the order of alerts, later on | Sanctions analyst |
| Report suspicious activity | Nothing | MLRO |
| Accept a politically exposed person | Nothing | Senior manager named by the MLRO |
| Accept non-standard ID | Suggest which documents might count | Trained reviewer |
| Change a review rule | Show results of past cases | MLRO |
| Switch an AI tool on | Nothing | Chief Operating Officer |
| Switch an AI tool off | Raise an alarm | Head of Model Risk, at once and without asking |

An applicant who fails a plain eligibility rule, for example by being under age, is told why straight away and can ask for a person to look. That is an automated outcome, so it needs the safeguards in law where the effect is significant [S8, S10].

### Making human review real

A person who always agrees with the screen is not much of a safeguard. The ICO says involvement is unlikely to be meaningful where people routinely accept the output, and that they need time to use judgement [S9]. So:

- In one case in ten, the reviewer decides before seeing the AI summary. The FCA describes a firm using a similar method [S2].
- Reviewers record their reason in their own words.
- No reviewer has a target for agreeing with the system.
- Time saved goes first to harder cases. Any cut in the size of the team is a separate decision for the board, no earlier than month 12.

## Controls

| # | Control | Owner | Proposed trigger for action |
|---|---|---|---|
| 1 | Legal view on which steps count as automated decisions, and which safeguards apply | Data Protection Officer | No launch without it |
| 2 | Data protection impact assessment for each AI use | Data Protection Officer | No launch without it |
| 3 | Results split by age, disability, ethnicity where lawfully held, and type of ID | Head of Model Risk | Any group's failure rate is more than 1.25 times the average |
| 4 | Reviewer and AI disagreement rate | Head of Model Risk | Falls below 2% or rises above 15% |
| 5 | Daily count of alerts and referrals, with an alarm for unusual silence | Chief Technology Officer | No sanctions alerts for 24 hours, or half the usual level of referrals |
| 6 | Planted test cases, including listed names and fake documents | Head of Financial Crime Operations | Any planted case is missed |
| 7 | Weekly check of finished cases, at least half chosen at random | Head of Financial Crime Operations | Error rate above 3% |
| 8 | Use of the other routes in, and how long they take | Head of Customer Support | Wait is more than twice that of the app |
| 9 | Supplier results, tested by the bank on its own cases | Head of Supplier Management | Results differ from the supplier's claims by more than 5 percentage points |
| 10 | Record of what each tool said, which version, and what the person did | Chief Technology Officer | Any case that cannot be rebuilt |

Control 5 exists because of a real case. A set-up fault meant Starling's screening produced no sanctions alerts for individual customers for seven months [S16]. Silence looked like good news.

Control 3 will have gaps. The bank may not hold ethnicity data for applicants, and collecting it raises questions of its own. The Data Protection Officer should agree a lawful way to test, such as a volunteer panel.

## Twelve-month roadmap

All dates count from programme start. Baselines are invented. Targets are proposals.

### Phase 1, months 1 to 3: measure and tidy

- Record where the 28,800 early leavers (invented) stop, screen by screen.
- Test every review rule against its results. Rewrite or remove the weak ones.
- Rewrite error messages with customers who have struggled, including disabled customers.
- Settle control 1. Agree owners. Plant the first test cases.
- Set up a route for people without standard ID.

**Exit test:** the bank can say how many applicants it loses, where and why. Referrals to manual review have fallen from 28% to 25% (28% invented) through rule changes alone, with no rise in planted cases missed.
**Decision owner:** Chief Operating Officer.

### Phase 2, months 4 to 6: test small

- Live photo help for one in ten applicants, compared with the rewritten wording alone.
- Case summaries for eight reviewers. Every result is checked.
- AI-chosen quality checks alongside the random sample.
- Fair test of the current ID supplier on Northgate's own cases.

**Exit test:** photo help cuts failed captures by a further 20% over better wording alone, with no group left behind under control 3. Summaries save at least 5 minutes a case, with no serious omission in 500 checked cases.
**Decision owner:** Chief Operating Officer, with a written view from the MLRO and the Head of Model Risk.

### Phase 3, months 7 to 9: extend or stop

- Offer photo help to everyone, if it passed.
- Give summaries to all 32 reviewers (invented), if they passed.
- Start a narrow question assistant, using approved answers only.
- Run the fraud flag in the background. Nobody acts on it yet.

**Exit test:** median wait for a manual review is down from 3 working days to 2 (3 invented). Abandonment before a decision is down from 12% to 10% (12% invented). All ten controls are running.
**Decision owner:** Chief Operating Officer.

### Phase 4, months 10 to 12: settle and check

- Move daily running from the programme to the teams that own it.
- Internal Audit reviews the controls and reports to the board.
- Practise switching each tool off and working without it.
- Decide whether the fraud flag and alert sorting deserve funding in year two.

**Exit test:** Internal Audit finds no serious gap. The off-switch drill works within one day. The board has seen one full quarter of results.
**Decision owner:** the board, on advice from the Chief Operating Officer.

## What the targets would mean

If abandonment before a decision falls from 12% to 10%, about 4,800 more people a year reach a decision (worked out from invented figures). I have not turned that into revenue, because I would need Northgate's own numbers on what an account is worth.

## What would make me stop

- A planted sanctions case is missed and nobody notices within a day.
- One group of customers does clearly worse and the cause cannot be found.
- Reviewers agree with the AI almost every time.
- The bank cannot explain to a customer why their case was handled as it was.
