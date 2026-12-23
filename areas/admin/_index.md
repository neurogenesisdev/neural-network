---
type: index
status: active
created: 2026-09-29
updated: 2026-09-30
tags: [index, admin]
---

# admin — index

> [!NOTE] Summary
> Bureaucracy and legal: every Vorgang with a counterparty, plus all incoming
> official correspondence. Money view of the same items lives in
> [[../finance/debts|finance/debts]]. Static tables — keep them current by hand.

## Cases

| Case | Counterparty | Direction | Amount (status) | Status | Next action | Deadline |
|------|-------------|-----------|-----------------|--------|-------------|----------|
| [[cases/fm-safe-protect-insolvenz\|FM Safe & Protect Insolvenz]] | Insolvenzverwalter / Agentur für Arbeit | claim | ~1,800–2,300 net (statements) | open | coworker messaged 09-30; look up Insolvenzverwalter; Insolvenzgeld application | ASAP — Nachfrist argument weakens |
| [[cases/abschleppung-hd-oo-661\|Abschleppung HD-OO-661]] | Stadt Frankfurt | owe | unknown | waiting | wait for reply; ask Amt 21 re Pfändung 761.83; confirm Abmeldung | chase 2026-10-20 |
| [[cases/vermieterin-rueckforderung\|Reifegerste Rückforderung]] | Lilja Reifegerste | claim | 8,900–9,790 + items (statements) | open | **delete Dauerauftrag if still active**; find Mietvertrag end date; Beratungshilfe | — |
| [[cases/jobcenter-rueckforderung\|Jobcenter]] | Jobcenter / Inkasso-Service BA | owe | several k; ≤ ~2.8k overlap Aug–Dec 25 (assumed) | open | letter backlog intake | — |
| [[cases/beratungshilfe\|Beratungshilfe + Schuldnerberatung]] | AG Frankfurt; Schuldnerberatung | none | — | open | gather documents; apply | — |
| [[cases/aok-kontopfaendung\|AOK Kontopfändung]] | AOK Baden-Württemberg | owe | ~1,100 blocked (luis, approx.); 2,510.76 in 03/2025 (letter) | open | call AOK: has the Drittschuldnererklärung arrived? agree down payment + rate; pay nothing before a written agreement | 2026-12-28 |
| [[cases/sparkasse-p-konto\|Sparkasse P-Konto]] | Sparkasse Heidelberg | none | ~1,100 blocked by the AOK Pfändung (luis, approx.) | converted | after the AOK agreement: have the down payment transferred from the blocked amount; ask about the PayPal rejections | — |
| [[cases/finanzamt-steuerliche-erfassung\|Finanzamt steuerliche Erfassung]] | Finanzamt Frankfurt am Main | none | — | waiting | file the ELSTER Übertragungsprotokoll; wait for the Steuernummer | — |

## Other files

| File | Purpose |
|------|---------|
| [[accounts]] | Which email address holds which service; consolidation plan |
| [[contacts]] | Behörden, Sachbearbeiter, phone numbers, hours |
| `correspondence/` | One note per letter/email, any topic; see [[correspondence/_index]] |

## Intake

Paper → photo → `_inbox/letters/` → correspondence note from `tpl-correspondence` → linked case → row here.
Email → n8n class `amt-finanzen` → same note format (automation: see [[../../resources/automation/finance-triage]] once built).

## Open questions

| Question | Where |
|----------|-------|
| Who is the Insolvenzverwalter for 810 IN 249/26 F? | [[cases/fm-safe-protect-insolvenz]] |
| Is the 890 € Dauerauftrag to Reifegerste still active? | [[cases/vermieterin-rueckforderung]] |
| Were damages ever itemized in writing by the landlady? | [[cases/vermieterin-rueckforderung]] |
| What did Amt 21 Pfändung AZ FFM.2026.033673.9 (761.83, May 26) enforce? | [[cases/abschleppung-hd-oo-661]] |
| Is HD-OO-661 abgemeldet (Kfz-Steuer)? | [[cases/abschleppung-hd-oo-661]] |
| Which unknown creditors are in the unread letter pile? Bounced debits give the shortlist: [[../finance/debts]] | letter backlog intake |
| What is EUROBILL TECH / centrohelp.com (14.99/mo)? | [[../finance/recurring]] |
