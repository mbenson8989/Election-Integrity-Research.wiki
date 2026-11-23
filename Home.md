# Election Integrity Research

> **\*2026 election figures are unofficial** unless a cited official source says they have been certified. These pages assemble a paper trail. The word *hypothesis* is used for exactly three unproven claims: USB batch-acceptance overrides, ghost voters fed with real voter data, and cloud-layer number swaps. Everything else is stated as documented fact only as far as its linked source supports it. No page claims intent, fraud, or cause unless a linked source itself states it.

Method and framing are from Morissa Benson, drawn from her public Substack and from the county-records work behind the Nebraska CVR requests. Every factual claim carries a direct link to a primary or authoritative source. Where a claim could not be sourced, it is marked **[SOURCE NEEDED]**. Where a source disagrees with an outline figure or date, the source is quoted and the difference is flagged. Links marked *(automated check blocked; verify by manual click)* refused an automated link check (paywall or bot protection); they were not found dead.

## The whole system in one paragraph (hypothesis chain)

**Who controls each layer (documented):** ES&S builds the certified tabulators many counties use; the BPro / KNOWiNK TotalVote line runs voter registration and absentee processing, with South Dakota's system hosted in Microsoft Azure; Pro V&V in Huntsville is one of two EAC-accredited test labs, accredited in 2015 on Commissioner Masterson's motion after the EAC ended its review of Ciber's interim accreditation in 2007; and Smartmatic, Sequoia, Dominion, and Liberty Vote share a lineage of acquisitions and asset sales. **The USB path:** ES&S firmware and election files reach tabulators on USB flash drives (documented), and a Texas examiner found ES&S's hash-verification script reported a match even when the reference file was missing (documented) — so **the hypothesis** is that a non-certified USB update could make a tabulator accept batches it should reject. **The Microsoft layer:** county election-management systems run on Windows Server and SQL Server, and an unpatched Microsoft Exchange server has already exposed an election body's voter registers in the UK (documented) — so **the hypothesis** is that a patch or misconfiguration could expose voter data, including Nebraska's driver's-license numbers, to someone feeding ghost ballots that trip no flags. **The cloud layer:** county results and registration data move through state and vendor cloud systems, while the clerk keeps a local canvass printout (documented) — so **the hypothesis** is that totals could be altered in aggregation and return matching the local printout, leaving a mismatch only between local and statewide totals. The full chain, with every claim linked to its evidence, is on [Hypothesis](Hypothesis).

## Pages

1. [Hypothesis](Hypothesis) — the connected story in order: who controls each layer → USB path → Microsoft layer → cloud layer, each split into documented fact and the unproven part, with evidence for and against and what would falsify it
2. [The Network](The-Network) — documented *shared lineage*: BPro → TotalVote → KNOWiNK; Smartmatic → Sequoia → Dominion assets → Liberty Vote USA; Pro V&V's Huntsville lab continuity; Konnech PollChief. No ownership-coordination or conspiracy claim
3. [Microsoft Stack and USB Updates](Microsoft-Stack-and-USB-Updates) — EMS on Windows Server / SQL Server; tabulators and the USB seam; how ES&S firmware and election files reach the tabulator; the 2020 hash-verification findings; why an air gap does not block media insertion; tape-to-screen reconciliation
4. [Europe Parallel](Europe-Parallel) — the UK Electoral Commission breach (unpatched Exchange / ProxyShell), stated as verified fact with primary sources; the November 2026 Patch Tuesday, Microsoft outage, and FAA ground stop
5. [CVR Method](CVR-Method) — Nebraska public-records and canvass statutes (§§ 84-712, 84-712.01, 32-1031, 32-1032), Attorney General disposition letters, the ES&S CVR archive option, test-deck and manifest-to-CVR checks
6. [EO 14399](EO-14399) — the March 31, 2026 executive order section by section, the June 8 DHS memo, the Federal Ballot Mail Portal timeline, the Talwani injunctions, and the public statements that followed
7. [Resources](Resources) — shareable graphics of Democratic vote change from 2022 to 2026, statewide and for the top ten counties in Texas, Iowa, and Nebraska

## Nebraska companion

Start with the county that opened this work: [Cedar Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki). 2026 figures there are also marked unofficial.

## Substack source essays

These pages summarize and source the research. They do not replace the original essays:

- [The Back Room](https://moebenson.substack.com/p/the-back-room) (Nov 13, 2026)
- [The Front Office](https://moebenson.substack.com/p/the-front-office) (Nov 14, 2026)
- [The Patch That Grounded America](https://moebenson.substack.com/p/the-patch-that-grounded-america) (Nov 14, 2026)
- [EO 14399: They Built It Anyway](https://moebenson.substack.com/p/eo-14399-they-built-it-anyway) (Nov 15, 2026)
- [Who Holds The Keys](https://moebenson.substack.com/p/who-holds-the-keys) (Nov 19, 2026)
- Related: [We're Told Our Elections Are the Most Secure in History](https://moebenson.substack.com/p/were-told-our-elections-are-the-most); [Federal Voting System Certification Process](https://moebenson.substack.com/p/federal-voting-system-certification) (Nov 9, 2026); [How the Election Evidence Gets Released](https://moebenson.substack.com/p/how-the-election-evidence-gets-released)

## How to read this

Documented facts (a statute, a contract, a court filing, a vendor procedure manual, an examiner's report, an official reprimand) are linked. Inferences from those facts are labeled as hypothesis or as Benson's read of the record. A complete paper trail is not the same thing as proof that any vote was changed.

---
**Related pages:** [Home](Home) · [Resources](Resources) · [Hypothesis](Hypothesis) · [The Network](The-Network) · [Microsoft Stack and USB Updates](Microsoft-Stack-and-USB-Updates) · [Europe Parallel](Europe-Parallel) · [CVR Method](CVR-Method) · [EO 14399](EO-14399) · [Cedar Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
