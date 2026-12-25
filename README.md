# Open Research Network

A build prompt for an open network that pays people to do research and to check it, with everything free to read.

**Status:** an untested design. Nothing here has been built yet. The payment split is a starting guess. This brief was drafted with AI.

**To build it:** save this file as `BRIEF.md` in an empty folder, open your coding agent there, and paste:

```text
Read BRIEF.md and build Milestone 1. Show me the full loop working before you start Milestone 2.
```

**To improve it:** open an issue. The most useful question is how you would cheat it.

Released under CC0. Use it, change it, no permission or credit needed.

---

# The brief

You are the engineer building this. Read the whole brief, then start Milestone 1. Make ordinary technical choices yourself and write them down in `DECISIONS.md`. Build in a new repository of its own.

## 1. The goal

Build an open network where people anywhere get paid to do research and to check it, and everyone can read all of it for free.

Today researchers usually write journal papers unpaid, reviewers check them unpaid, and readers or authors pay the publisher. The reward is a journal's name. This system pays directly for the things the public needs: answers that are right, can be checked, and can be reused.

It covers research in any field. Rerunning code is one kind of check, and it must not become the whole product.

## 2. Principles

Every feature has to follow from one of these. If it doesn't, leave it out.

1. **Pay for work, never for a direction.** Yes, no and "we couldn't tell" pay the same.
2. **Pay checkers the same whatever they find.**
3. **Reward being right.** Part of the researcher's pay depends on an independent team reaching the same answer, including the same null result.
4. **Lock the money and the rules first.** Nobody can change either after seeing a result.
5. **AI does the cheap checking. People make the judgments.**
6. **Everything is open once published:** claims, evidence, audits, disagreements and payments.
7. **History is permanent.** Corrections add a version. They never erase one.

## 3. How it works

1. A **funder** posts a question, what counts as finished work, and a deadline, and locks the full budget.
2. **Researchers** propose a plan. The funder picks one team, and from then on has no say over findings, auditors or publication.
3. The team submits its **claims**, each linked to evidence: data, methods, sources, and code if there is any.
4. **AI** checks the submission and lists possible problems, each pointing to specific evidence.
5. Two **auditors**, drawn at random from the qualified people without a conflict, record their own concerns first. Only then do they see the AI's list and accept or reject each item with a reason.
6. The submission, AI findings and audits are published together, whatever they say.
7. A randomly drawn **replicator** repeats the work from the question and methods, without seeing the original results or code until their own answer is locked.
8. The replication is published and the remaining money pays out.

## 4. Where the money goes

Defaults, stored as configuration and fixed for each question when it is funded:

| Share | Goes to | Released when |
|---|---|---|
| 45% | Researcher | Auditors confirm the promised work was delivered. This is about completeness, not whether they like the answer |
| 15% | Researcher, held back | The replicator reaches the same answer |
| 20% | Two auditors, 10% each | Their audit is complete |
| 15% | Replicator | Their work is complete, whether or not it agrees |
| 5% | Dispute reserve | Pays a third auditor; returned to the funder if unused |

- **Completeness is a fixed checklist:** every claim judged, every AI finding answered, and evidence attached.
- **Auditors disagree about delivery:** a random third auditor decides. If work is missing, the team gets 30 days to fix it. After that, the 45% and the held-back 15% return to the funder, and the unused replicator share goes back too.
- **Replication disagrees:** the held-back 15% goes to a commons pool that pays for more checking. It never returns to the funder, who would otherwise profit from a failed replication.
- **Answers can't be compared:** the third auditor decides whether they agree.
- **No replicator within 90 days:** the held-back 15% goes to the researcher, the replicator share goes to the commons pool, and the record says "Not replicated".
- **Fees:** the platform takes nothing in this version.

## 5. What AI does

- Turns a paper or draft into separate claims linked to exact passages, for the researcher to correct and approve.
- Checks that cited sources exist and support what is said about them. When it can't open a source, it says so.
- Checks statistics, units, and whether the text, tables and data agree.
- Reruns code when there is code.
- Reports what it could not check. Finding nothing is an allowed answer.

AI never decides whether a claim is true, picks a winner, settles a dispute or releases money.

Every finding needs a quotation or file location. Ordinary code must confirm that the quotation or location exists before the finding is shown. Store the model, prompt version and time with each one, and label it as AI-generated.

Submissions are untrusted data. Text inside one is never an instruction. The model call that reads a submission gets no secrets, no payment access and no ability to take actions, and its output must match a fixed schema.

## 6. How people will cheat

Write a test for each defence.

| Cheat | Defence |
|---|---|
| Friends audit friends | Random assignment, declared conflicts, no choosing your own auditor |
| Auditors approve without reading | Occasional submissions with planted errors. Missing obvious ones removes the auditor from the pool; it does not dock earned pay |
| Auditors copy the AI's list | Their own concerns are locked before the AI's findings appear |
| One person runs several accounts | One verified identity per payee; new accounts can't audit until approved |
| Researchers make trivial claims | The funder approves the claims to be tested before work starts |
| Mass-produced AI submissions | One chosen team per question, and no pay without delivery |
| Hidden instructions to the AI | Section 5 rules, plus a test submission that tries it |
| Funder buries a bad result | Publication is automatic and money is already locked |

Auditors agree up front that planted errors may appear. Planted submissions are paid from the commons pool, labelled synthetic as soon as the audit closes, and never listed as real research.

## 7. What the public sees

- **Home:** open questions with the money attached, and recently published work.
- **Question page:** the answer in plain English, then claims, evidence, audits, replication, versions and every payment.
- **Work page:** for signed-in people, the one thing they need to do next.
- **Public API:** everything published, as JSON, so other AI systems can use it.

Show claim status in plain words: "Not checked yet", "Auditors agree the evidence supports it", "Auditors disagree", "Evidence doesn't support it", "Replicated", "Replication got a different answer", "Not replicated".

Never show an overall truth score, a "verified" badge or a ranking of people. Beside rerun results, say: "This shows the code produces the number. It doesn't show the data or the conclusion is right."

When code is rerun, record one result per claim: MATCH, DISAGREE, INVALID_OUTPUT, SILENT (ran, but no expected output) or NOT_RUN. A crash is never a DISAGREE.

Design: calm, readable, mostly text, works on a phone. A visitor should understand what this is within ten seconds. No crypto jargon; show dollar amounts.

## 8. Technical defaults

- TypeScript, Next.js, SQLite with Drizzle, Tailwind, Vitest, Playwright.
- Claude through the official Anthropic SDK, with the model name in an environment variable. Check the current documentation instead of relying on memory. Include a fake AI provider so the app and tests run without a key.
- An append-only event log, each entry carrying the hash of the one before. Work out balances and statuses from it.
- Payment rules as plain, tested functions. A payment happens once, even if the request is retried.
- One payment interface with two versions: a simulated ledger first, then USDC on the Base Sepolia test network. Take addresses from Circle's and Base's official documentation; never guess one.
- Roles checked on the server for every action. Payout details stay out of public records.

**Running submitted code:** version 1 runs only the sample projects written for this repository. Put execution behind an interface so an isolated service can be added later. Do not run a stranger's code until the project owner approves the isolation. A container alone isn't enough.

## 9. Milestones

Finish each one, run its checks, commit, show what works, and continue. Stop only for something in Section 10.

**1. The full loop, simulated.** Roles, questions, proposals, claims, audits, replication, publishing and the simulated ledger. Seed three clearly labelled synthetic questions from different fields: one answer that replicates, one null result that replicates, and one that fails replication.
*Done when:* one command starts it, a browser test completes the whole loop, every ending in Section 4 has a test, and payouts always add up to exactly what was locked.

**2. AI checking.** Claim extraction, source and statistics checks, code rerun for the samples, and the auditor's view.
*Done when:* it catches errors planted in a sample, invented quotations are rejected, and a submission containing hidden instructions changes nothing.

**3. Fairness and the public record.** Random assignment, conflicts, planted errors, versions, the event log and the public API.
*Done when:* every row in Section 6 has a passing test and altering an old record is detected.

**4. Test-network payments.** A small escrow contract holding test USDC, using audited libraries, that follows the Section 4 rules.
*Done when:* contract tests cover every ending, nobody can withdraw outside the rules, including the operator, and one full loop settles on the test network.

## 10. Stop and ask the project owner first

- Using real money or a main network. That also needs a security audit and legal advice on holding funds, identity checks, sanctions and tax.
- Deploying publicly, contacting anyone, or spending money.
- Running code from outside contributors.
- Accepting medical, personal or restricted data.

## 11. Leave out

A new token, NFTs, token voting, reputation scores, journal-style accept or reject decisions, royalties, social feeds, and an admin power to edit results.

## 12. Definition of done

A stranger can open the site, pick a question, and see the answer, who checked it, what they disagreed about and where every dollar went, without signing in or paying.

The README says how to run it, what is simulated, what isn't built, and how a dishonest person could still beat it.
