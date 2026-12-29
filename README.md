# Hi, I'm Angela 👋
 
I work in BSA/AML and financial crimes compliance, and I build small tools that take the busywork out of it.
 
I've spent 15+ years in this field across Chase, PayPal, MUFG Union Bank, Northern Trust, and most recently Bitcoin Depot, a crypto money services business operating in the US, Canada, and Australia. I started there as a senior analyst on a two-person team and grew into EDD Team Lead (Manager-level), leading a 6–8 person EDD team. Along the way I owned the EDD and sanctions programs, designed a customer risk scoring model for EDD customers, and served as Interim ERM Manager for just over a year, running the enterprise risk assessment.
 
## What I build
 
Most of my technical work starts with one question: *why are we still doing this by hand?*
 
- **Case deduplication at scale:** I built a Google Apps Script tool that flagged duplicate cases and combined related ones by customer attributes. We QA'd a 10% sample of its output before relying on it, and the backlog was cleared. *(Public rebuild: [aml-case-dedup](https://github.com/angelalara1219/aml-case-dedup).)*
- **CTR and GTO monitoring:** Built a daily CTR tracker that flagged single cash transactions over $10K, same-day aggregated transactions, and anything in FinCEN's GTO ZIP codes. I also tracked each GTO reissue and updated the ZIP list as coverage changed. *(Public rebuild: [ctr-gto-monitor](https://github.com/angelalara1219/ctr-gto-monitor).)*
- **Alert threshold analysis:** Used SQL and Power BI to test where an alert rule should sit, comparing dollar thresholds and look-back windows against confirmed cases. *(Public rebuild: [alert-threshold-tuning](https://github.com/angelalara1219/alert-threshold-tuning).)*
- **Customer risk scoring:** Designed a risk scoring model for EDD customers across three countries. *(Public rebuild: [edd-customer-risk-scoring](https://github.com/angelalara1219/edd-customer-risk-scoring).)*
- **Screening and onboarding setup:** Configured identity verification in Acuant and Onfido, tuned sanctions screening per jurisdiction in GBG, and helped launch Plaid for EDD.
- **Everyday tooling:** Case triage tools, a multi-country SAR/STR/SMR filing tracker with automated date-stamping *([public rebuild](https://github.com/angelalara1219/sar-str-smr-deadline-tracker))*, Google Sheets dashboards for scam refunds, and monitoring of our Travel Rule automation for accuracy. *(Public rebuild: [travel-rule-checker](https://github.com/angelalara1219/travel-rule-checker).)*
- **Regulatory change tracking:** Trackers that log new FinCEN alerts and advisories with their SAR key terms, state money transmitter licensing changes from NMLS and CSBS, and sanctions list changes across the US, UK, Australia, and the UN, so staying current doesn't depend on someone remembering to check. *([fincen-advisory-guidance-tracker](https://github.com/angelalara1219/fincen-advisory-guidance-tracker) · [state-mt-licensing-tracker](https://github.com/angelalara1219/state-mt-licensing-tracker) · [sanctions-list-tracker](https://github.com/angelalara1219/sanctions-list-tracker))*

My rule for automation in compliance: let it clear the noise, check its work, and keep people on the judgment calls.
 
## Projects
 
**Customer risk and reporting**

- **[edd-customer-risk-scoring](https://github.com/angelalara1219/edd-customer-risk-scoring):** an explainable risk scoring model for EDD customers in the US, Canada, and Australia. Every point comes with a plain-English reason, hard triggers like an unresolved sanctions match set a minimum tier, and overrides need a reason, an approver, and a date. A back-test checks that the customers who were later reported were already rated High.
- **[sar-str-smr-deadline-tracker](https://github.com/angelalara1219/sar-str-smr-deadline-tracker):** filing deadlines for FinCEN, FINTRAC, and AUSTRAC reports, from 30-day SARs to 24-hour terrorism-financing SMRs. It counts business days around each country's public holidays, flags what's overdue or due soon, and tracks on-time filing by regulator.
- **[sar-quality-control](https://github.com/angelalara1219/sar-quality-control):** a second-line review of filed SARs. It runs automated checks on every SAR, including the FinCEN key terms from my tracker, picks a sample for a reviewer to read, and separates material findings from non-material ones. When most of the team makes the same mistake, it calls it a process gap instead of a coaching issue.

**Monitoring and investigations**

- **[ctr-gto-monitor](https://github.com/angelalara1219/ctr-gto-monitor):** a daily CTR check for a cash-based MSB. It flags single and aggregated cash over $10K, transactions in FinCEN's Southwest Border GTO ZIP codes, and possible structuring under either threshold. A weekly watcher checks the Federal Register for new or reissued GTOs and opens a review ticket instead of changing the ZIP list on its own.
- **[kiosk-mule-consolidation](https://github.com/angelalara1219/kiosk-mule-consolidation):** finds mule rings that use crypto kiosks by connecting the kiosk side to the blockchain side: accounts feeding the same wallets, wallets swept together, consolidation, and cash-out. Every network gets a fund-flow diagram, a hop log with the reason each hop was followed, and a red-flag score.
- **[usdt-token-group-g-trace](https://github.com/angelalara1219/usdt-token-group-g-trace):** a hands-on trace of one of the seven Ethereum addresses in DOJ's $225.3M crypto confidence scam forfeiture, using only public court records and Etherscan data. The on-chain balance matches the complaint to the decimal, and the write-up covers how the money came in and went out, the red flags, and what I'd escalate.
- **[alert-threshold-tuning](https://github.com/angelalara1219/alert-threshold-tuning):** a SQL method for deciding where an alert rule should sit. It tests 115 combinations of dollar threshold and look-back window against confirmed cases, recommends the rule with the fewest alerts that still meets the recall target, checks recall by typology, and runs above- and below-the-line testing before sign-off.
- **[aml-case-dedup](https://github.com/angelalara1219/aml-case-dedup):** a Python rebuild of my case deduplication logic. It normalizes customer data, links customers who share a phone, email, wallet, or name and date of birth, and flags repeat alerts for analyst review.
- **[travel-rule-checker](https://github.com/angelalara1219/travel-rule-checker):** checks crypto transfers against the US Travel Rule and builds an exceptions report a compliance team can work and hand to an examiner. It flags missing originator or beneficiary information, messages that never went out, counterparty VASPs without completed due diligence, and transfers clustered just under the $3,000 threshold.

**Regulatory change tracking**

- **[fincen-advisory-guidance-tracker](https://github.com/angelalara1219/fincen-advisory-guidance-tracker):** a weekly log of FinCEN alerts, advisories, and notices, with the SAR key term for each one pulled into one table, so no one has to dig through page 9 of a PDF.
- **[state-mt-licensing-tracker](https://github.com/angelalara1219/state-mt-licensing-tracker):** a weekly log of state money transmitter licensing changes from NMLS and CSBS, plus a 50-state view of Money Transmission Modernization Act adoption.
- **[sanctions-list-tracker](https://github.com/angelalara1219/sanctions-list-tracker):** a weekday log of additions, removals, and amendments across the US (OFAC), UK (FCDO), Australian (DFAT), and UN Security Council sanctions lists, with safety checks so a bad download never shows up as a mass delisting.

**Third-party risk and ethics**

- **[third-party-due-diligence](https://github.com/angelalara1219/third-party-due-diligence):** risk-based due diligence on resellers, agencies, and vendors. It screens each third party and its owners against the sanctions lists from my tracker, scores anti-bribery red flags like government ties, high commissions, and offshore payments, assigns a tier, and records every reviewer decision, including documented false-positive clearances. Re-screens every weekday.
- **[gifts-coi-register](https://github.com/angelalara1219/gifts-coi-register):** a gifts, hospitality, and conflicts of interest register in Google Sheets and Apps Script. It applies approval thresholds, stricter rules for government officials, 12-month pattern checks, and a gifts-vs-conflicts cross-check. It also tracks annual attestations and logs every decision.

**Fraud monitoring**

- **[travel-scam-advisory-tracker](https://github.com/angelalara1219/travel-scam-advisory-tracker):** a weekday log of travel scam warnings from the FBI's IC3 and Australia's Scamwatch, tagged by scam type: airline impersonation, fake customer support numbers, refund and rebooking scams, loyalty point theft, and fake rentals. Travel fraud spikes with disruptions and holidays, so it keeps the full archive back to 2008.
- **[airline-disruption-fraud-monitor](https://github.com/angelalara1219/airline-disruption-fraud-monitor):** how a fraud operations team can detect, triage, and staff for a spike during a flight disruption without burying analysts in good customers. It scores loyalty program activity against explainable rules for account takeover, fake support scams, and refund abuse, and compares standard rules to a "disruption mode" that cuts false positives on stranded travelers.

The monitoring and SAR quality control tools run on **synthetic data**, and the trackers use only public FinCEN, CSBS, NMLS, government sanctions list, and government scam advisory sources. The USDT trace uses public court records and public blockchain data. The due diligence and ethics tools use synthetic third parties, employees, and decisions. Nothing comes from a former employer, and no real customer data is ever used.
 
## Tools
 
**Data & automation:** SQL · Python · Google Apps Script · Power BI · Excel / Power Query · Google Sheets · Gemini AI

**Compliance platforms:** Actimize · ComplyAdvantage · Elliptic · GBG · LexisNexis · Acuant · Onfido · Persona · Plaid · FinCEN BSA E-Filing · NMLS

**Workflow:** Jira · Confluence
 
## Credentials
 
- Certified Anti-Money Laundering Specialist (CAMS)
- Elliptic Certified Specialist Investigator
- Member, ACAMS Phoenix Chapter

## Let's connect
 
[LinkedIn](https://www.linkedin.com/in/angela-lara-cams-197b6251/) · angelalara88@gmail.com
 
