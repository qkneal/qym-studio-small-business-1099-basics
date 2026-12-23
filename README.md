# Small Business 1099 Basics — a free QYM Studio skill

A free, plain-English skill for AI assistants that helps U.S. small business
owners handle W-9, 1099-NEC, and 1099-K paperwork without drowning in IRS jargon.

The skill gives an assistant a safe, step-by-step way to ask the right questions,
explain the 2026 thresholds and deadlines, and flag the mistakes that cause the
most trouble.

> **General information, not tax advice.** This skill explains IRS rules in
> plain language. It is not a substitute for a licensed tax professional.

## What's in this repo

```
.
├── README.md
├── .claude-plugin/
│   └── plugin.json
└── small-business-1099-basics/
    ├── SKILL.md
    └── references.md
```

- **`small-business-1099-basics/SKILL.md`** — the skill itself: when to use it,
  step-by-step guidance, a 2026 quick-reference table, a year-end checklist,
  common pitfalls, a reply template, and limits.
- **`small-business-1099-basics/references.md`** — the IRS sources behind every
  claim, with URLs and page dates.
- **`.claude-plugin/plugin.json`** — a minimal Claude Code plugin manifest for
  loading this repo as a plugin.

## What the skill covers

- **W-9** — who signs it, what goes on it, where it goes (not the IRS), and
  when to ask for a new one.
- **1099-NEC** — who must file, the $2,000 threshold for tax year 2026, common
  exceptions, the January 31 deadline, and what to do if a TIN is missing.
- **1099-K** — who sends it, the payment-card and payment-app thresholds, and
  how to reconcile one with your records.
- **2026 quick reference** — thresholds, deadlines, backup withholding, e-filing.
- **Year-end checklist and 14 common pitfalls** — including the weekend rule
  that moves the 2026 deadline to February 1, 2027.

## Install and use

### Claude Code — personal skill

1. Clone this repo (or download the `small-business-1099-basics` folder).
2. Copy the skill folder into your personal skills directory:

   ```bash
   mkdir -p ~/.claude/skills
   cp -R small-business-1099-basics ~/.claude/skills/
   ```

3. Start Claude Code and type `/small-business-1099-basics`, or just ask in
   plain language:

   > Use the small-business-1099-basics skill. I paid a designer $3,500 in 2026.
   > Do I need a W-9? A 1099?

For a project-only install, copy the same folder to `.claude/skills/` inside
your project instead.

### Claude Code — as a plugin

The repo root includes `.claude-plugin/plugin.json`. To try it for one session:

```bash
claude --plugin-dir .
```

Then use `/qym-small-business-1099-basics:small-business-1099-basics`, or ask
in plain language.

### Claude Code — from the plugin marketplace

In a Claude Code session, run:

```
/plugin marketplace add qkneal/qym-studio-small-business-1099-basics
/plugin install qym-small-business-1099-basics@qym-studio-skills
```

The repo is both a plugin and a marketplace (`.claude-plugin/marketplace.json`).

### Other Agent Skills-compatible assistants

Copy the `small-business-1099-basics/` folder into your assistant's skills
directory. The skill is plain Markdown with YAML frontmatter and has no
dependencies.

## Example questions to try

- "I paid a designer $3,500 in 2026. Do I need to collect a W-9? Do I need to
  send a 1099?"
- "My payment processor sent me a 1099-K for $22,000. Is that the tax I owe?"
- "What is the 1099-NEC deadline for tax year 2026?"
- "My contractor will not give me a TIN. Now what?"
- "Do I have to send a 1099 to an LLC?"

## Important limits

- **General information, not tax advice.** The skill does not tell anyone what
  they owe, whether a specific payment is taxable, or what to deduct.
- Covers U.S. federal rules for **tax year 2026**, checked on **2026-12-23**.
  It does not cover state or local tax, payroll, or non-U.S. rules.
- It will tell you when to take a question to a CPA, enrolled agent, or tax
  attorney.
- No tax-saving promise is made, and no particular outcome is promised.

## Optional: the QYM Studio spreadsheet toolkit

If you would also like help organizing the numbers behind the paperwork,
QYM Studio publishes a separate paid product: the **US Small Business
Spreadsheet Toolkit** (US$24). It includes three Excel templates — an IFTA
quarterly worksheet, a contractor quote & cost estimator, and an ecommerce
bookkeeping workbook — plus a short guide. It is optional and is not needed to
use this free skill.

[View the US Small Business Spreadsheet Toolkit on Gumroad →](https://qymstudio.gumroad.com/l/us-small-business-spreadsheet-toolkit?utm_source=github&utm_medium=readme&utm_campaign=small-business-1099-basics&utm_content=readme)

Or browse the QYM Studio store: [qymstudio.gumroad.com](https://qymstudio.gumroad.com/?utm_source=github&utm_medium=readme&utm_campaign=small-business-1099-basics&utm_content=store)

QYM Studio publishes this free skill and sells the toolkit.

## Sources and maintenance

Facts in the skill are checked against IRS pages, with URLs and page dates, in
[`small-business-1099-basics/references.md`](small-business-1099-basics/references.md).
Tax rules change; the current-year IRS instructions control. If you spot an
error, please open an issue with the IRS link and page date.

Last fact check: **2026-12-23**.

## Disclaimer

**General information, not tax advice.** This repository and its contents are
provided for general information only and do not constitute tax, legal, or
accounting advice. QYM Studio is not your tax adviser, and using this material
does not create a professional relationship. Tax rules depend on your specific
facts and can change. For your situation, consult a licensed tax professional
(a CPA, enrolled agent, or tax attorney). The skill is provided as is, without
warranty, and no tax saving or other outcome is promised.
