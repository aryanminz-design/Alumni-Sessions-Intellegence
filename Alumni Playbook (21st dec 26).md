# The Alumni Connect Book
 
How the alumni programme at upGrad Study Abroad is measured, why it is measured that way, and how to keep it honest. Written 21 Dec 2026. 

Owner: Aryan Minz.
 
---
 
## Part 1. The case: what problem this solves
 
**The situation.** Learners who speak to an alum before paying convert better. But nobody could answer four plain questions with one number each:
 
1. How many alumni sessions are really happening, and for whom?
2. Which sales did an alumni session actually help?
3. Which sales teams use alumni, and which ignore them?
4. Where do we have no alum to offer, and how many more do we need?
 
**Why it was hard.**
 
- The same session was typed more than once, and no-shows were counted.
- One learner appears under different emails in VC, Zoom and Payment.
- "Sale" meant different things in different places.
- The gap model used conversion rates and fallbacks that few people could explain, so nobody trusted the number.
- The sheet, the dashboard and the mails each calculated things separately and disagreed.
 
**What was built.** One sheet (Alumni Looker Base), one Apps Script project, and three outputs that share the same rules: a dashboard, a weekly mail, and a gap tab. Every rule is written on the Rulebook tab and every change is logged.
 
**What changed as a result.**
 
| Before | After |
|---|---|
| Sessions counted per day, absentees included | One session per learner + alum, repeats within 30 days merged, Absent never counted |
| Alumni sale within 60 days | Within 30 days of the latest meeting |
| Gap of 97 from a model nobody could explain | Gap of 50 from two rules anyone can check, each row with a "why" |
| Two mails with hand-typed numbers | One mail that reads the sheet |
| Three calculations | One function feeding sheet, dashboard and mail |
 
---
 
## Part 2. The map
 
**Alumni Looker Base (the sheet).**
 
| Tab | What it is | Why we use it |
|---|---|---|
| Alumni sessions | One row per meeting from Zoom / the tracker | The only record that a session happened, with status, QA and the alum |
| VC, F2F | Counselling touches with the AC, TL, Manager, SM, AD on each | Gives the sales hierarchy and the learner's journey before the alum |
| Payment | Every payment row with NSP, status, First Tran, Revenue Book, program key | The only proof of a sale |
| Evangelist | The alumni roster | Who can take sessions and for which program |
| BKT Buckets, BKT Program Map, BKT Evangelist Map | Program buckets: one program at one university, with all key variants merged | Lets a payment key and an alum meet on the same program |
| BKT Assumptions | Current quarter label (B5) and start date (B6) | Tells the gap which quarter to count |
| Alumni Gap | Written by the script: every program with sales, alumni, required, more needed, status, why | The gap, visible and checkable in the sheet |
| Rulebook | Five editable settings, all rules, worked examples | One place to read or change a rule |
| Change log | A row whenever a setting changes | The trail of what changed and why |
| Gap Snapshots | One row per segment per day | Shows whether closing the gap lifts sessions and conversion |
 
**The script project ("Alumni Dashboard").**
 
| File | Job |
|---|---|
| Code.gs | Reads and cleans the sheet, links learners, builds sessions |
| GapModel.gs | The one gap rule (`simpleGap_`) |
| AlumniGap.gs | Writes the Alumni Gap, Rulebook, Change log and Gap Snapshots tabs |
| Index.html | The dashboard |
| WeeklyMail.gs | The one weekly mail (four sections) |
| ScrutinyMail.gs | The scrutiny mail (ACs by manager, and alumni) |
| PpkBuckets.gs | Keeps the bucket maps up to date |
 
---
 
## Part 3. The definitions
 
| Term | Rule | Why |
|---|---|---|
| Absent | A row whose learner status says Absent is never counted | A session that did not happen is not a session |
| One learner | Email first, then phone. Emails sharing a phone are one learner (a phone with more than 3 emails is ignored) | People change emails between VC, Zoom and payment |
| Alumni session | One learner + one alum. A repeat within 30 days of the previous meeting is the same session | Stops double typing and follow-up calls from inflating the count |
| Retention session | The learner had already paid before the session | These sessions cannot claim a new sale |
| Conversion session | Every other session | The ones that can lead to a sale |
| Sale (dashboard) | Payment row with NSP of 80K or more, dated on First Tran | A real enrolment, not a token |
| Alumni sale | A sale whose learner met an alum 0 to 30 days before paying; the latest session gets the credit | Close enough in time to say the session mattered |
| Conversion % | Alumni sales divided by conversion sessions | The one efficiency number |
| Overall sale | An alumni sale, or a sale with a VC / F2F in the 60 days before | The wider funnel the alum sits in |
| Journey | VC to Alumni, F2F to Alumni, VC + F2F to Alumni, Direct | Shows what the learner had seen before the alum |
| Credit | A session and its alumni sale go to the owner of the learner's latest VC / F2F before it | The AC who brought the learner to the alum |
 
---
 
## Part 4. The dashboard, tab by tab
 
| Tab | What it shows | Who it is for | The question it answers |
|---|---|---|---|
| Summary | Six small tiles, two monthly charts, one team table (AD to AC) | BU head, AD | Are sessions and alumni sales moving, and whose team is driving them? |
| Hierarchy | Every AC / TL / Manager / SM / AD with VC, F2F, sessions, alumni sales, conversion | SM, Manager | Who uses alumni and who does not? |
| Evangelists | Every alum: last session, sessions, alumni sales, conversion, program | Alumni team | Which alumni are active, idle, effective? |
| Academic gap | Three segment tiles, then programs / universities / countries with required and more needed | Alumni onboarding team | Where must we onboard next? |
| Learner dump | One row per learner with VC, F2F, sessions, sale | Auditor | Can I trace this learner end to end? |
| Sessions | One row per session with type, QA, journey, credited sale | Auditor | Why is this session counted the way it is? |
| Deep dive | Journey split table and every other metric | Analyst | The detail that does not belong on page one |
 
Switches: **Sessions / Learners** (count every session, or each learner once) and **All / Effective only** (QA-effective sessions). Every table has **Maximise** and **Export**; clicking a row opens the audit trail behind it.
 
---
 
## Part 5. The gap logic
 
### The rule
 
1. **Sale** = a Payment row in the current quarter's Revenue Book with status Full Paid, Unpaid or Refund. Course Change is not a sale. Older quarters are never counted.
2. **Segments**: Pathways, Public (packages and Talent Mobility), YLP. Never compared with each other.
3. **Unit**: university (Pathways), country (Public), concentration (YLP).
4. **Volume**: a program needs 1 alum per 5 sales (Pathways) or per 15 (Public, YLP), rounded down, from its own alumni. No cap.
5. **Coverage**: a unit with 3 or more sales and no alum anywhere needs 1, placed on its top seller.
6. Every required alum sits on a program, so programs add up to universities, countries and segments.
 
### Every combination
 
P = program sales this quarter, S = the step (5 or 15), A = alumni on the program, U = unit sales, UA = alumni anywhere in the unit.
 
| # | Program sales | Alumni on program | Unit | Result | Example |
|---|---|---|---|---|---|
| 1 | P ≥ S | A ≥ P÷S | any | Covered | ISM MSc BI & Data Science: 14 sales, need 2, has 4 |
| 2 | P ≥ S | 0 < A < P÷S | any | Add alumni (the shortfall) | PSB MSc Luxury & Fashion: 10 sales, need 2, has 1 |
| 3 | P ≥ S | A = 0 | unit has alumni elsewhere | Onboard here anyway | UAM MSc Computer Science: 16 sales, need 3, although UAM has 2 on its MBA |
| 4 | P ≥ S | A = 0 | unit has none | Onboard (volume already covers the unit) | Schiller BSc Computer Science: 14 sales, need 2 |
| 5 | P < S | A ≥ 1 | any | Has alum, nothing needed | Golden Gate MBA: 4 sales, 2 alumni |
| 6 | P < S | A = 0 | UA ≥ 1 | Covered by the unit | ISM MSc Finance: 3 sales, ISM has 11 alumni |
| 7 | P < S | A = 0 | U ≥ 3, UA = 0, this is the top seller | Onboard 1 for coverage | WHU MSc Entrepreneurship: university has 5 sales, no alum |
| 8 | P < S | A = 0 | U ≥ 3, UA = 0, not the top seller | Covered via the top seller | EDC MSc Hospitality: the alum goes to MSc International Business |
| 9 | any | A = 0 | U < 3 | Low sales, nothing needed | University of Sunderland MBA: 2 sales |
| 10 | P = 0 | A ≥ 1 | any | Has alum, nothing needed (spare capacity) | IU International University MBA: 0 sales, 3 alumni |
 
Live result on 21 Dec 2026: Pathways 58 alumni, 36 required, 27 more; Public 6, 21, 15; YLP 2, 10, 8. Total 50 more.
 
### What Aryan chose, what Claude would have chosen
 
| Decision | Aryan's choice | Claude's leaning | Why they differ |
|---|---|---|---|
| Complexity | Coverage + volume only, no conversion checks | Same | A rule people can check beats a clever one they cannot |
| Sale for the gap | Full Paid, Unpaid and Refund | Leave Refund out | A refund still needed an alum at the time, which supports counting it; but heavy-refund programs then pull alumni toward demand that did not stay |
| Period | Current quarter to date | Rolling 90 days | Quarter matches how the business reviews; rolling avoids the reset to zero each quarter |
| Rounding | Round down (5 sales = 1 alum) | Same | Coverage already guarantees the first alum |
| Cap | None | Soft review above 10 per program | No cap is right in principle; very high asks (Italy package) should be sanity-checked by a person |
| Whose alumni count | Only the program's own | Same, with a manual "can also cover" list later | Spare alumni elsewhere do not help a learner asking about this program |
| Public and YLP step | 15 | 15, reviewed after a quarter | These sell with fewer sessions; the number is a judgement, so it sits on the Rulebook to be tuned |
| Comparing segments | Never | Same | Different products, different buying behaviour |
| Minimum for coverage | 3 sales | Same | One or two sales are noise |
 
### What is exempt
 
- Programs in a unit with fewer than 3 sales this quarter.
- Course Change rows, and sales from older quarters.
- Unmapped keys, online programs, upGrad Services and Articulation buckets.
- Pathway programs marked "12th Pursuing (YLP)": they count under Pathways, not YLP.
- Payment rows with no First Tran date, or with neither email nor phone.
 
### Where the rule can be gamed, or fools itself
 
| Risk | What happens | How to catch it |
|---|---|---|
| An alum mapped to a quiet program does the real work elsewhere | The busy program shows "onboard", the alum's own program shows spare capacity (IU MBA: 3 alumni, 348 sessions, 0 sales) | Sort the Academic gap tab by sessions; remap the alum in BKT Evangelist Map |
| A name on the roster counts as cover | An alum who never takes sessions still removes the need | Check "Last session" beside every Covered row; the scrutiny mail lists idle alumni |
| Quarter reset | In the first weeks of a quarter almost nothing reaches 5 sales, so the gap looks closed | Read Gap Snapshots as a trend, never the first week alone |
| Bucket splitting or merging | Splitting a program into small buckets keeps each under the step; merging raises the need | Any change to BKT Program Map should be noted in the Change log |
| Refund-heavy programs | Refunds count as sales, so churn inflates the need | Compare with Full Paid only before onboarding more than 3 for one program |
| Unmapped keys | New program keys with no bucket are invisible to the gap | Run refreshPpkBuckets; watch bucket B403 |
| Coverage always lands on the top seller | The second program of an uncovered university waits, even with 4 sales | Accepted: one alum per small university is the intent |
 
---
 
## Part 6. The mails
 
**Weekly mail (Monday).** One mail, four sections: AD-wise month to date; AD-wise month on month this quarter; alumni onboarding by segment (read from the block on the Alumni Gap tab, where "Onboarded last week" and "In pipeline this week" are typed); new joiners from the NHIT sheet by joining week for the last 45 days, with their alumni sessions and conversion since joining.
 
**Scrutiny mail.** Block A: ACs, manager by manager: those with no alumni session in 30 days, and those converting under 10% over 60 days. Block B: alumni with no session in 30 days, and alumni converting under 10%. A red dot marks anyone low on both sessions and sales. Only ACs with at least 5 VC / F2F in the period are judged. Recipients are not set yet.
 
---
 
## Part 7. The playbook
 
**Every Monday before 10 am**
1. Open the Alumni Gap tab. Type last week's onboarded count and this week's pipeline per segment in the block.
2. Read the three segment numbers. Note the change from last week in Gap Snapshots.
3. Pick the top five "Onboard alum" rows per segment. That is the onboarding list for the week.
 
**Every month**
1. Scrutiny mail: take the red flags to the managers concerned.
2. Evangelists tab: remap or retire alumni with no session in 60 days.
3. Check bucket B403 (unmapped payments) and B404 (unmapped alumni); both should be near zero.
 
**Every quarter**
1. Update BKT Assumptions B5 and B6.
2. Review the steps (5, 15, 15) against Gap Snapshots: did closing the gap raise sessions and conversion? Change a step only with a reason in the Change log.
 
**When something new happens**
 
| Event | Do this |
|---|---|
| New program key | Add to BKT Program Map (or run refreshPpkBuckets) |
| New alum | Add to Evangelist and BKT Evangelist Map |
| A number looks wrong | Click it on the dashboard: every figure opens the rows behind it. Then check the Why column on the Alumni Gap tab |
| A rule needs changing | Edit the Rulebook value, run refreshAlumniGap, write the reason in the Change log |
| VC / F2F gets a phone column | Nothing to do; the script picks it up by its header |
 
**The questions to ask of any number**
- Which rows is it made of? (Open the drill-down.)
- Which rule put them there? (Rulebook.)
- Would it survive someone trying to make it look better? (Part 5, the risks table.)
 
---
 
## Part 8. Open items
 
- Recipients for the scrutiny mail.
- Whether the daily gap refresh and the Monday mail trigger should be switched on.
- A phone column on the VC and F2F tabs.
- Rewiring the BKT tabs to the PPK Buckets master.
- Text dates typed as DD/MM are read month-first when the day is 12 or less.
- The old course-level gap tab still shows the previous model; retire it once the new tab is trusted.
 
