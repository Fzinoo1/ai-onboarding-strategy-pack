# Opportunity map for Northgate Bank

> **Northgate Bank is fictional and every Northgate figure is invented.** They come from section 3 of [SPEC.md](../SPEC.md), or are worked out from it. Market facts are real and carry a source number from [sources.md](../research/sources.md). Scores are my judgement.

## The short answer

- **Do first, without AI:** clean up the eligibility rules and the rules that send people for extra checks.
- **Then fund three AI uses:** live help with ID photos, case summaries for reviewers, and choosing which finished cases to double-check.
- **Leave out:** any AI that refuses a customer, clears a sanctions alert, or decides who needs extra checks.

## Where Northgate loses people

| Each year (all figures invented) | Number |
|---|---|
| Applications | 240,000 |
| Give up before any decision | 28,800 |
| Give up while waiting for manual review | 8,064 |
| **Lost to friction in total** | **36,864 (15.4% of applications)** |
| Declined after review | 5,376 |
| Sent to review and later approved | 53,760 |

Northgate loses almost seven times as many applicants to friction as it declines (invented). Some of those who leave will have been fraudsters who thought better of it, so the full 36,864 is not recoverable. The bank does not yet know the split, and finding out is the first job in the roadmap.

The other figure to notice is that 80% of manual reviews (invented) end in approval. More than 53,000 people a year wait a median of 3 working days (invented) to be told yes.

## How I scored

Each option gets 1 to 5 on three questions.

| Score | Value | Feasibility | Risk |
|---|---|---|---|
| 1 | Little effect on customers or cost | Needs data or skills Northgate lacks | Mistakes are minor and easily fixed |
| 3 | Clear gain for one group or team | Possible within a year with effort | Mistakes hurt some people but are caught |
| 5 | Large gain for customers and cost | Could start within weeks | Mistakes could break the law or shut people out unseen |

**Priority = value + feasibility + (6 - risk)**, out of 15. A risk score of 5 rules an option out, whatever its total.

Value and risk matter most to the customer. Feasibility is the softest of the three, because I have assumed what a mid-sized bank's systems look like.

## The scores

| # | Opportunity | Value | Feasibility | Risk | Priority | Decision |
|---|---|---|---|---|---|---|
| 1 | Live help with ID photos and video | 5 | 4 | 2 | **13** | Fund first |
| 9 | Basic eligibility, using plain rules | 3 | 5 | 1 | **13** | Do now, no AI |
| 10 | Who must have extra checks, using plain rules | 4 | 5 | 2 | **13** | Do now, no AI |
| 4 | Case summaries for reviewers | 4 | 4 | 2 | **12** | Fund first |
| 8 | Choosing finished cases to double-check | 3 | 4 | 2 | **11** | Fund first |
| 2 | Reading ID documents and spotting forgeries | 4 | 4 | 3 | **11** | Second wave |
| 3 | Matching a face to an ID | 4 | 4 | 4 | **10** | Keep, add another route |
| 7 | Answering questions during the application | 3 | 4 | 3 | **10** | Second wave, narrow |
| 6 | Flagging likely fraud and money mules | 4 | 3 | 4 | **9** | Test quietly first |
| 5 | Sorting name-screening alerts | 3 | 3 | 4 | **8** | Later |

Options 2 and 8 tie on 11. I put option 8 first because it provides the check that option 4 depends on. Option 2 has to wait for a fair test of the current supplier.

## The reasoning

### 1. Live help with ID photos and video: 13

The app spots glare, blur or a cropped corner while the customer is still holding the phone, says what to change, and offers another route after repeated failures.

- **Value 5.** It works on the largest group lost: 28,800 people who give up before a decision (invented). Monzo reports that clearer feedback on its identity video cut errors by 73% [S27], and does not say AI was used. Northgate should therefore rewrite its messages first and test AI against the better wording.
- **Feasibility 4.** Image quality checks are a well-understood problem. It loses a point because the current supplier controls part of the screen.
- **Risk 2.** It advises and never decides. The main danger is that it works less well for some phones, skin tones or disabilities, so results must be split by group.

### 2. Reading ID documents and spotting forgeries: 11

- **Value 4.** Cifas reports growing concern about invented identities and altered documents [S21]. NatWest Group says it uses AI to look for altered documents in its business ID service [S45].
- **Feasibility 4.** Northgate already buys ID checks. The work is testing and possibly switching on more, or changing supplier.
- **Risk 3.** A false alarm sends an honest person to manual review. A miss lets a criminal in. Doubtful cases go to a person, and no document result alone leads to refusal.

### 3. Matching a face to an ID: 10

- **Value 4.** It proves that the person holding the phone owns the document. Four of the five apps I compared describe a selfie or video check [S24, S29, S32, S39].
- **Feasibility 4.** Northgate has this today through its supplier.
- **Risk 4.** Some error is unavoidable, and the ICO notes that some biometric systems have shown bias by race, gender and age [S12]. A bank relying on consent has to offer another route [S11]. The spending here should go on that other route.

### 4. Case summaries for reviewers: 12

AI gathers the facts of a case onto one page: what was checked, what failed, what is missing. The reviewer reads it, looks at the evidence and decides.

- **Value 4.** Suppose it cuts handling time from 40 minutes to 30 (both invented). Across 67,200 reviews that frees 11,200 hours, worth £313,600 at £28 an hour (all invented). I would spend a good part of that time on harder cases.
- **Feasibility 4.** Summarising text is something current AI does well. The effort is in connecting the systems that hold the evidence.
- **Risk 2.** The danger is a summary that leaves something out, or a reviewer who stops looking. The FCA has seen reviewers accept AI recommendations with too little scrutiny [S2]. So the summary gives facts with links to the evidence and makes no recommendation.

### 5. Sorting name-screening alerts: 8

- **Value 3.** Many alerts are only shared names. Putting likely true matches at the top would help the team.
- **Feasibility 3.** It needs a good record of past alerts and outcomes. I do not know if Northgate has one.
- **Risk 4.** A matching name is not proof of a matching person [S19], and missing a real one is serious. Starling's screening compared customers with 39 of 3,088 listed people for more than five years because of a set-up fault [S16]. Northgate should prove that its basic screening works before adding anything on top. AI may set the order. A person closes every alert.

### 6. Flagging likely fraud and money mules: 9

- **Value 4.** Money mule cases reported to Cifas rose 70% in the first half of 2026 [S21].
- **Feasibility 3.** Few confirmed cases are visible at the point of application, which makes a model hard to train and hard to judge.
- **Risk 4.** Cifas says 57% of mule cases involved people under 30 [S21]. A careless model would learn to suspect the young. Run it in the background for three months, compare it with what reviewers found, and check it by age before anyone acts on it.

### 7. Answering questions during the application: 10

- **Value 3.** It helps people who stall on questions such as which documents count as proof of address.
- **Feasibility 4.** The content is small and stable.
- **Risk 3.** A wrong answer can cost someone an account. The FCA describes good practice as limiting assistants to approved material with a route to a person, and says some automated interfaces made support harder to reach [S2]. It must never discuss why someone is under review.

### 8. Choosing finished cases to double-check: 11

Quality checkers look at a sample of completed reviews. AI can point them to the ones most likely to hold a mistake, alongside a random sample.

- **Value 3.** Better checking, and early warning if summaries or reviewers start to drift.
- **Feasibility 4.** It uses data the bank already holds.
- **Risk 2.** A checker makes the judgement. Keep at least half the sample random, or the bank only finds the mistakes it expected. This check does not turn automated decisions into human ones, as the ICO makes clear [S9].

### 9. Basic eligibility: plain rules win, 13 against 7

Is the applicant old enough? Do they live in the UK? Do they already bank here?

| Approach | Value | Feasibility | Risk | Priority |
|---|---|---|---|---|
| Plain rules | 3 | 5 | 1 | **13** |
| AI model | 2 | 3 | 4 | **7** |

These questions have right answers that can be looked up. A rule gives the same answer every time, can be explained in one sentence, and can be tested completely. A model adds cost and a chance of error, and gains nothing.

### 10. Who must have extra checks: plain rules win, 13 against ruled out

| Approach | Value | Feasibility | Risk | Priority |
|---|---|---|---|---|
| Plain rules | 4 | 5 | 2 | **13** |
| AI model | 3 | 2 | 5 | **Ruled out** |

The law names cases that must have enhanced checks, such as politically exposed persons and customers established in certain listed countries [S6]. A bank has to show that these were always caught. A model that usually catches them is not good enough. The law also covers other high-risk cases that call for judgement [S6], and those should go to a trained person.

There is a quick gain here too. Northgate has added review rules for years and rarely removed any (invented). Each rule should be tested against its results, and any that nearly always ends in approval should be rewritten or dropped, with the money laundering reporting officer's agreement.

## A point about plain rules

Rules are simpler than AI, but they are still automation. The ICO says that people having written the rules does not mean a person was involved in each decision, that bank account access may be a significant matter, and that a decision can be significant even when it favours the customer [S9]. Northgate's 144,000 automatic approvals a year (invented) may therefore fall under the same safeguards as an AI decision [S8]. The bank's lawyers should settle this in month one.
