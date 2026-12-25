<p align="center"><img src="images/01-cover.webp" alt="Everpaid: every invoice, followed until the money is in the bank" width="100%"></p>

# Everpaid: bank payments matched to invoices, and polite reminders for the rest

Everpaid reads your invoices from **QuickBooks Online** or **Xero** and your payments from **Stripe** and your **bank statement**, finds which payment belongs to which invoice, and asks you one clear question when something does not add up. Invoices that stay unpaid get polite reminders, which you approve.

[How it works](#how-it-works) · [Advantages](#what-you-gain) · [What is proved](#what-is-proved-and-what-is-not) · [Have it set up](#have-it-set-up-for-your-company) · [En français](#en-français)

> This repository shows the product in pictures. The source code is not published. The screens are real; the companies in them are made up.

## The same Monday, without the sorting

<img src="images/02-before-after.webp" alt="The same work by hand and with Everpaid" width="100%">

## How it works

<img src="images/03-how-it-works.webp" alt="Collect, match, ask, remind, report" width="100%">

1. **Collect.** n8n reads new invoices and payments on a schedule, and counts them on both sides so a missing record is noticed.
2. **Match.** Written rules pair the money with the invoices. No AI decides an amount.
3. **Ask.** What is certain goes through. What is doubtful waits for your click, with the reason in plain words.
4. **Remind.** Reminders are drafted at the right time and the invoice is checked again just before sending.
5. **Report.** A weekly summary: received, late, disputed. And an alert if a part of the system stops.

## The payments that waste your time

<img src="images/04-hard-cases.webp" alt="One transfer for two invoices, a bank fee, a mistyped number, a double payment" width="100%">

## Screens

| | |
|---|---|
| <img src="images/05-decide.webp" alt="Decisions waiting, with the reason"><br><sub>**Decide in one click.** The reason is written above the button.</sub> | <img src="images/06-story.webp" alt="One thread per invoice"><br><sub>**The story of every invoice**, from the day it is sent.</sub> |
| <img src="images/07-unpaid.webp" alt="Who owes you, how much and since when"><br><sub>**Unpaid invoices**, by how late they are.</sub> | <img src="images/08-reminders.webp" alt="A reminder waiting for approval"><br><sub>**Reminders** stop at a dispute, a promise or a possible payment.</sub> |
| <img src="images/09-journal.webp" alt="Journal of every decision"><br><sub>**Journal.** Which rule, who approved, at what time.</sub> | <img src="images/10-report.webp" alt="Weekly report"><br><sub>**Report.** Where the money found its invoice.</sub> |
| <img src="images/11-watch.webp" alt="Watching of every part"><br><sub>**Watching**, outside n8n, so it can tell you when n8n stops.</sub> | <img src="images/12-phone.webp" alt="Everpaid on a phone"><br><sub>**On a phone**, in English or French.</sub> |

## What you gain

- The bank statement no longer has to be sorted line by line.
- A customer who has paid is not chased: the check is made again right before sending.
- You know who owes you, how much and since when, without opening a spreadsheet.
- Your accounting books are never modified: the connection is read only.
- Every decision can be explained later.
- No monthly fee to me. It runs on your own server.

## What is proved, and what is not

<img src="images/13-proof.webp" alt="33,407 simulated payments, 19,543 approved alone, 0 wrong match approved alone" width="100%">

- **Proved on test data:** 33,407 simulated payments from 1,500 made-up companies, 19,543 approved without anyone, none of them wrong. 423 automated tests.
- **Read on the real QuickBooks Online:** on 25 December 2026, on the sandbox company that Intuit gives to developers. 31 invoices announced, 31 received, each one compared with the QuickBooks screen: no difference.
- **Still simulated:** Xero, Stripe and the bank in the demonstration are simulators that follow the providers' public documentation.
- **Not yet done:** no real company uses it yet, and it does not write matches back into QuickBooks or Xero.

## Have it set up for your company

<img src="images/14-offer.webp" alt="What the 500 dollar set-up includes" width="100%">

Contact me on [LinkedIn](https://www.linkedin.com/in/ismaelladjohounlou) or [Upwork](https://www.upwork.com/freelancers/~01498331f7c7800fc0).

**Built with:** Node.js, TypeScript, Next.js, PostgreSQL, n8n.

## En français

Everpaid lit vos factures (QuickBooks Online ou Xero) et vos paiements (Stripe et relevé bancaire), retrouve quel paiement règle quelle facture, et vous pose une question claire quand quelque chose ne colle pas. Les factures impayées reçoivent des relances polies, que vous approuvez.

- Les montants sont décidés par des règles écrites, jamais devinés par une IA.
- Un client qui a payé n'est pas relancé : la facture est revérifiée juste avant l'envoi.
- Votre comptabilité n'est jamais modifiée.
- Installation pour une entreprise : 500 $, une seule fois, sans abonnement chez moi.

Les écrans sont réels et les entreprises montrées sont inventées. Le 25 décembre 2026, Everpaid a lu le vrai QuickBooks Online, sur l'entreprise d'essai qu'Intuit donne aux développeurs : 31 factures annoncées, 31 reçues. Aucune entreprise réelle ne l'utilise encore. Le code n'est pas publié.

---

QuickBooks, Xero, Stripe and n8n are trademarks of their owners. Everpaid is an independent project, not affiliated with them.
