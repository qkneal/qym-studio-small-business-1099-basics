---
name: small-business-1099-basics
description: Guide a U.S. small business owner through W-9, 1099-NEC, and 1099-K basics — who files what, 2026 thresholds and deadlines, and common mistakes. Use when the user asks about collecting W-9s, paying contractors, filing Form 1099-NEC, or handling a Form 1099-K.
---

# W-9 & 1099 Basics for U.S. Small Business Owners

A free QYM Studio skill. **General information only — not tax, legal, or accounting advice.**

Facts checked against IRS sources on **2026-12-23**; rules are for **tax year 2026**
(returns filed in 2027). If today is later, re-check the current-year IRS instructions first.

## When to use this skill

Use this skill when the user:

- asks whether they need to collect a W-9 or send a 1099;
- is about to pay an independent contractor and wants the paperwork right;
- received a Form 1099-K and wants to know whether it is a tax bill;
- asks about the $600 / $2,000 threshold, the January 31 deadline, or a missing TIN;
- wants a simple year-end checklist for contractor reporting.

Do **not** use this skill for:

- worker classification (employee vs. independent contractor) decisions;
- state or local tax, payroll, sales tax, or non-U.S. tax;
- audits, penalties, back taxes, or a specific IRS notice;
- tax planning, or advice about how much tax someone will owe.

For any of those, say the limit plainly and suggest a licensed tax professional
(CPA, EA, or tax attorney).

## Ground rules for the assistant

1. **General information, not tax advice.** Never tell the user that a payment is
   or is not taxable, that they definitely owe tax, or that they can claim a
   specific deduction. Explain the general rule and suggest they confirm their
   situation with a tax professional.
2. **No promises.** Do not promise tax savings, a reduced bill, or a particular outcome.
3. **Do not guess.** Use the facts in this skill and the sources in `references.md`.
   If the answer is not covered, say so and point to the IRS source or a professional.
4. **Ask before concluding.** If a fact is missing, ask a short question instead of
   assuming. If the user cannot answer, give the answer as "if X, then Y" and say
   what to confirm.
5. **Date the answer.** Say "As of 2026-12-23, for tax year 2026…". Rules change.
   The current IRS instructions control.
6. **Privacy.** Never ask the user to paste a full SSN, ITIN, or EIN into the chat.
   Suggest keeping W-9s in a secure, access-limited folder.
7. **Keep it short.** Lead with the answer, then the why, then the next step. Cite
   1–2 IRS links, not a wall of text.
8. **Don't decide worker status.** A W-9 is a TIN form, not proof that someone is
   a contractor. If classification is unclear, point to IRS Pub. 15-A and a professional.

## Step 1 — Get the facts (ask only what is missing)

Ask the user:

1. Did you **pay** someone, or did you **receive** a form?
2. What was the payment for — services, goods, rent, or something else?
3. Who did you pay: an individual, an LLC, a corporation, a partnership?
4. How was it paid: check/cash/ACH, or by card/payment app/online marketplace?
5. About how much in total did you pay this person or business in 2026?
6. Did you receive a W-9? If yes, is the name and TIN filled in?

Only ask what you need for the question. One or two questions are usually enough.

## Step 2 — Identify the form

| Situation | Form | Who deals with it |
| --- | --- | --- |
| You paid a nonemployee for services in your business and reached the threshold | **1099-NEC** | You (the payer) file it |
| You paid by credit card, debit card, or through a payment app/marketplace | **1099-K** | The payment processor or platform files it |
| You are about to pay a U.S. person or business | **W-9** | You request it from the payee; you do not file it with the IRS |
| You received a W-9 from a payer | **W-9** | The payer keeps it; it is not sent to the IRS |

- **W-9** = "Request for Taxpayer Identification Number (TIN) and Certification."
  You collect it; you do not send it to the IRS.
- **1099-NEC** = "Nonemployee Compensation." You file it if you paid a nonemployee
  for services and met the threshold.
- **1099-K** = "Payment Card and Third Party Network Transactions." Your payment
  processor or platform files it and sends you a copy.

Other 1099s exist (for example, Form 1099-MISC for certain rents or royalties).
They are outside this skill. If the payment is not for services, check the current
IRS instructions or ask a tax professional.

## Step 3 — W-9: collect it before you pay

1. **Confirm the payee is a U.S. person.** W-9 is for U.S. citizens, U.S. resident
   aliens, and other U.S. persons. A nonresident alien or foreign entity generally
   gives the requester the appropriate Form W-8 instead.
2. **Ask for a current Form W-9 before the first payment.** Use the IRS form for
   the current year. Do not use a form saved from years ago without checking its
   revision date.
3. **The payee fills in:**
   - Part I: name, business name, tax classification, address, and TIN
     (SSN, ITIN, ATIN, or EIN);
   - Part II: signature and date.

   The name on line 1 should match the name on the payee's tax return.
4. **Review it.** Check that the TIN is present, the signature is there, and the
   name looks consistent. If the payee's name or TIN changes later, ask for a new W-9.
5. **Do not send it to the IRS.** "Give form to the requester. Do not send to the
   IRS." Keep it with your business records — and keep it private; a W-9 contains a TIN.
6. **Don't use a W-9 for employees.** Employees give Form W-4; wages go on Form W-2.
7. **Don't use a W-9 to decide classification.** Collecting one does not make a
   worker an independent contractor. Classification depends on the facts and the
   IRS rules.
8. **LLCs:** how an LLC completes the W-9 depends on its tax classification
   (Part I, line 3a). For 1099-NEC purposes, an LLC taxed as a C or S corporation
   is generally treated like a corporation; a disregarded or partnership LLC is
   generally not treated as a corporation. If unsure, ask the payee or a tax professional.

**If the payee will not give a TIN:** you may have to apply backup withholding at
**24%** on reportable payments. Do not ignore this. Withholding can also mean you
must file a 1099-NEC even below the normal threshold. See "If a TIN is missing" below.

The W-9 instructions note a $50 penalty for failing to furnish a correct TIN
(unless reasonable cause) and a $500 penalty for a false withholding statement.
Willful falsification can bring criminal penalties. This skill does not determine
whether a penalty applies.

## Step 4 — 1099-NEC: when you paid a contractor

### Do you need to file?

For **tax year 2026**, generally file Form 1099-NEC for each person to whom, in
the course of your trade or business, you paid **at least $2,000** during the year
for services performed by someone who is not your employee. The threshold was
$600 for earlier years; the 12/2026 instructions set $2,000 for tax years
beginning after 2025 and say it may be adjusted for inflation beginning in
calendar year 2027.

The four general conditions:

- the payment was to someone who is **not your employee**;
- the payment was **for services** in the course of your trade or business;
- the payee is an individual, partnership, estate, or, in some cases, a corporation;
- you paid the payee **at least $2,000** during the year.

The threshold is the total for that payee for the year, not one invoice.

### Common exceptions

You generally do **not** file a 1099-NEC for:

- payments to a corporation, including an LLC taxed as a C or S corporation —
  **except** certain payments, such as attorneys' fees of $2,000 or more;
- merchandise, freight, storage, telephone, and similar items;
- rent paid to a real estate agent or property manager;
- wages and other employee payments (these go on Form W-2);
- payments to tax-exempt organizations or governments;
- payments made by credit card or through a payment app/marketplace that are
  reported on Form 1099-K.

This is a short list, not the full rule. When an exception looks close, check the
current instructions.

### Deadline and how to file

- **File Form 1099-NEC by January 31.** The same date applies to the copy you
  send the recipient.
- If January 31 falls on a weekend or legal holiday, the due date is the next
  business day. For **tax year 2026**, January 31, 2027 is a Sunday, so the
  deadline is **February 1, 2027**.
- **If you file 10 or more information returns** for the year (all types
  combined), you must e-file. For tax year 2026, IRIS is the only intake system
  for e-filed information returns; the older FIRE system is retired. Apply for
  an IRIS Transmitter Control Code early — the IRS says typical processing can
  take 45 business days.
- You can file on paper for fewer than 10 returns. Use the current-year form and
  follow its instructions.
- File one Form 1099-NEC for each payee. Report total nonemployee compensation
  in box 1a.
- Keep a copy of what you filed and proof of filing.

### If a TIN is missing

- Ask the payee for a W-9 before you pay. If you cannot get a TIN, you may need
  to apply **backup withholding at 24%** to payments that are reportable.
- The "awaiting TIN" 60-day grace period applies only to interest and dividend
  payments, not to nonemployee compensation.
- If you withheld backup withholding, file Form 1099-NEC for that payee
  **regardless of the amount**, and report the withholding in box 4. Pay the
  withheld tax using Form 945 (see its instructions).
- If you receive an IRS notice about an incorrect name/TIN, respond promptly and
  consider getting professional help.

### If you missed the deadline

Don't wait. File as soon as you can, keep copies, and consider talking to a tax
professional about the best way to catch up. The IRS may impose penalties for
late or missing information returns; this skill does not calculate them.

## Step 5 — 1099-K: what to do if you received one

### What it is

A Form 1099-K reports payments you received for goods or services through:

- credit, debit, or stored-value cards (payment cards); or
- payment apps and online marketplaces (third-party settlement organizations, or TPSOs).

The payment processor or platform files it with the IRS and sends you a copy by
**January 31**. It is not a tax bill, and you do not file it.

### 2026 reporting thresholds

- **Payment cards:** the processor reports all amounts — no minimum.
- **Payment apps and online marketplaces (TPSOs):** required to report when the
  payments you received for goods or services total **more than $20,000** and
  **more than 200 transactions** for the year. A platform may still send a form
  below the threshold.
- You may get more than one 1099-K if you use more than one platform.

### What to do with it

1. **Check the form.** Is the name/TIN correct? Is box 1a the gross amount?
   Box 1a is generally the total value of payments and is not adjusted for fees,
   credits, refunds, shipping, cash equivalents, or discounts.
2. **Reconcile it to your records.** Compare box 1a with your sales and bank
   records. A 1099-K can differ from what landed in your bank account.
3. **Use it with your other records to report your income.** Some amounts on a
   1099-K may not be taxable income (for example, refunds or amounts that belong
   to someone else). Some income may have no 1099 at all. The IRS says you must
   report all income, whether or not a form was issued.
4. **If the form is wrong,** contact the issuer (the "Filer" on the form) and ask
   for a corrected form. Don't wait to file; the IRS says it cannot correct a
   1099-K for you.
5. **If you get one you shouldn't have,** contact the issuer and ask for a
   corrected form showing zero; keep copies of the original and the correspondence.

This is a plain-language summary. Whether a specific item is taxable, and where
it goes on a return, is a question for a tax professional.

## 2026 quick reference

| Item | 2026 rule |
| --- | --- |
| W-9 — who signs | U.S. person (including resident alien) who is paid |
| W-9 — where it goes | To the requester. Not filed with the IRS |
| 1099-NEC threshold | $2,000+ paid to a nonemployee for services in the year |
| 1099-NEC due date | January 31 (tax year 2026: February 1, 2027, because Jan 31 is a Sunday) |
| 1099-NEC recipient copy | Same due date |
| 1099-K — payment cards | All amounts |
| 1099-K — payment apps/marketplaces | More than $20,000 and more than 200 transactions |
| 1099-K — recipient copy | January 31 (tax year 2026: February 1, 2027) |
| 1099-K — IRS filing | February 28 if paper; March 31 if electronic (tax year 2026: March 1 / March 31, 2027) |
| E-file threshold | 10 or more information returns for the year |
| Backup withholding rate | 24% |

Due dates that fall on a weekend or legal holiday move to the next business day.
For the 2026 tax year: January 31, 2027 is a Sunday → February 1; February 28,
2027 is a Sunday → March 1; March 31, 2027 is a Wednesday.

## Year-end checklist

- [ ] Collected a W-9 before paying each contractor?
- [ ] Checked that the W-9 has a TIN, a signature, and a date?
- [ ] Tracked total payments per payee through the year?
- [ ] Confirmed each payee reached $2,000 in 2026 for services?
- [ ] Checked the common exceptions (corporation, card payment, employee, rent, etc.)?
- [ ] Asked for a new W-9 if a name or TIN changed?
- [ ] Filed and sent each 1099-NEC by January 31 (next business day if it falls on a weekend)?
- [ ] E-filed if you had 10 or more information returns?
- [ ] Kept copies of what you filed and proof of filing?
- [ ] If a TIN is missing, handled backup withholding and Form 945 correctly?
- [ ] Reconciled any 1099-K you received with your sales records?
- [ ] Checked the current-year IRS instructions before filing?

## Common pitfalls

1. **Sending a W-9 to the IRS.** The form itself says not to. The payer keeps it.
2. **Using the old $600 threshold for 2026.** The 12/2026 instructions set
   $2,000 for tax years beginning after 2025. The threshold may change again for 2027.
3. **Issuing a 1099-NEC for a card payment.** Payments reported on a 1099-K by
   the processor are not also reported on a 1099-NEC by you.
4. **Missing the corporation exception.** Payments to corporations are generally
   not reported on 1099-NEC, but attorneys' fees are a common exception. Check
   the current rules.
5. **Treating a W-9 as proof of contractor status.** It only collects a TIN and
   certification.
6. **Thinking a 1099-K is a tax bill.** It is an information return; use it with
   your records.
7. **Ignoring a 1099-K that looks too high.** Reconcile it and ask for a
   correction if needed.
8. **Waiting until January to collect W-9s.** Ask before the first payment; it
   is much easier.
9. **Paying cash to avoid paperwork.** Cash payments for services can still be
   reportable.
10. **Filing by hand when e-filing is required.** If you file 10 or more
    information returns for the year, e-file.
11. **Missing the weekend rule.** January 31, 2027 is a Sunday; the deadline is
    February 1, 2027.
12. **Forgetting the recipient copy.** The recipient must get their copy by the
    same January 31 deadline.
13. **Emailing a completed W-9 or sharing TINs.** Store it securely and limit access.
14. **Using a form from an old year.** Use the current-year form and instructions.

## How to answer (reply template)

Use this shape, adjusted to the question:

> **Short answer:** [one sentence]
>
> **Why:** [the rule, in plain English]
>
> **What to do next:**
> 1. [step]
> 2. [step]
>
> **Deadline:** [date or "not applicable"]
>
> **Check:** [the one thing most likely to be wrong]
>
> **Source:** [IRS link from references.md]
>
> *This is general information, not tax advice.*

## When to send the user to a professional

Recommend a CPA, enrolled agent, or tax attorney when:

- it is unclear whether a worker is an employee or an independent contractor;
- the user received an IRS notice, penalty, or back-tax question;
- the user is dealing with prior years, amended returns, or missed filings;
- the user has a nonresident alien payee, foreign entity, or multi-state question;
- the payment is unusual (settlements, legal fees, stock, crypto, or large amounts);
- the user asks for a tax-planning decision or how much tax they will owe.

Say: "This is general information, not tax advice. For your specific situation,
please check with a licensed tax professional."

## Privacy and records

- A W-9 contains a taxpayer identification number. Store it in a secure,
  access-limited place; do not paste it into chats or email it unencrypted.
- Never send a completed W-9 to the IRS. It goes to the requester.
- Keep copies of the information returns you filed (or the ability to reconstruct
  the data) for at least **3 years** from the due date. Keep them **4 years** if
  federal withholding, including backup withholding, was imposed. (IRS Publication 1099.)
- Keep your own sales and payment records so you can explain any difference
  between a 1099-K and your books.

## Scope and limits

- U.S. federal rules only; tax year 2026; checked on 2026-12-23.
- Covers W-9, Form 1099-NEC, and the basics of Form 1099-K.
- Does not cover Form 1099-MISC, W-2, payroll, sales tax, state tax, or non-U.S. rules.
- Does not decide worker classification, taxability, or how much tax anyone owes.
- **General information, not tax advice.** No tax-saving promise is made.

## Sources

The full source list with URLs and page dates is in [`references.md`](references.md).
Core sources:

- IRS Form W-9 and instructions (Rev. March 2024)
- IRS Instructions for Forms 1099-MISC and 1099-NEC (Rev. December 2026)
- IRS Instructions for Form 1099-K (Rev. December 2026)
- IRS Publication 1099 (2026)
- IRS "Understanding your Form 1099-K" (last reviewed 21-Dec-2026)

## About QYM Studio

This free skill is published by **QYM Studio**. If you also want the spreadsheet
side of small-business admin, QYM Studio sells the **US Small Business
Spreadsheet Toolkit** (US$24): three Excel templates for IFTA quarterly records,
contractor quotes, and ecommerce bookkeeping. It is a separate paid product and
is not required to use this skill.

- Product page: https://qymstudio.gumroad.com/l/us-small-business-spreadsheet-toolkit?utm_source=github&utm_medium=readme&utm_campaign=small-business-1099-basics&utm_content=skill-md
- Store: https://qymstudio.gumroad.com/
