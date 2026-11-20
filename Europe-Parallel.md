# Europe Parallel


> This page is a source list first and a narrative second. Readers asked for clickable links on the UK voter-data leak and on the November 2026 Microsoft patch / outage week. Where two reputable sources disagree on a count or a date, both are given. This page does **not** claim that a European breach changed a U.S. vote, or that the FAA ground stop and county election servers were the same event. 2026 figures are unofficial unless a cited official source says otherwise.

The primary essays are [The Front Office](https://moebenson.substack.com/p/the-front-office) (Nov 14, 2026) and [The Patch That Grounded America](https://moebenson.substack.com/p/the-patch-that-grounded-america) (Nov 14, 2026).

## 1. The UK Electoral Commission breach (verified)

**Status: documented fact.** It comes from the Electoral Commission's own announcement, the ICO's investigation, and the UK government and NCSC attribution. It is not part of the hypothesis. The hypothesis label on this wiki covers only the U.S.-side claims: ghost voters, cloud number swaps, and USB overrides (see [Hypothesis](Hypothesis)).

### What happened

- **Entry point.** On **24 August 2021**, an attacker got into the Electoral Commission's **on-premise Microsoft Exchange Server 2016** through the **ProxyShell** vulnerability chain: **CVE-2021-34473, CVE-2021-34523 and CVE-2021-31207**. The attacker impersonated a user account and planted web shells. One web shell stayed on the server and was used again on 16 September 2021 and 13 June 2022. ([ICO reprimand, §§ 1.2, 2.1–2.2](https://ico.org.uk/media2/migrated/4030454/the-electoral-commission-reprimand.pdf))
- **Patch available but not applied.** In the ICO's words, "the patches for these vulnerabilities were released in April and May 2021." The Commission's server was still exposed in August 2021. The same review found **eight further vulnerabilities** on the servers. ([ICO reprimand, §§ 6.1–6.2](https://ico.org.uk/media2/migrated/4030454/the-electoral-commission-reprimand.pdf))
- **Detection and disclosure.** The Commission says suspicious activity was spotted in **October 2022**, and that "hostile actors had first accessed the systems in August 2021." It announced the attack publicly on **8 August 2023**. ([Electoral Commission announcement](https://www.electoralcommission.org.uk/media-centre/electoral-commission-subject-cyber-attack))
- **Data exposed.** The attackers could reach the Commission's reference copies of the electoral registers. Those copies held "the name and address of anyone in Great Britain who was registered to vote between 2014 and 2022," the names of overseas voters, and Northern Ireland's 2018 register. The Commission's email system was also accessible. The ICO puts the register at "approximately 40,000,000 data subjects." ([Electoral Commission announcement](https://www.electoralcommission.org.uk/media-centre/electoral-commission-subject-cyber-attack); [ICO reprimand, § 1.3](https://ico.org.uk/media2/migrated/4030454/the-electoral-commission-reprimand.pdf))
- **Exfiltration.** In 2023 the Commission said it could not tell which files had been taken. In March 2024 the NCSC assessed that it is "highly likely the threat actors accessed and exfiltrated email data, and data from the Electoral Register." ([NCSC, 25 March 2024](https://www.ncsc.gov.uk/news/china-state-affiliated-actors-target-uk-democratic-institutions-parliamentarians))
- **Attribution.** The UK government says the NCSC "assesses that the UK Electoral Commission systems were highly likely compromised by a Chinese state-affiliated entity between 2021 and 2022." In the same statement, it names **APT31** as "almost certain[ly]" behind a **separate 2021 campaign** of reconnaissance against UK parliamentarians. ([GOV.UK, 25 March 2024](https://www.gov.uk/government/news/uk-holds-china-state-affiliated-organisations-and-individuals-responsible-for-malicious-cyber-activity); [NCSC](https://www.ncsc.gov.uk/news/china-state-affiliated-actors-target-uk-democratic-institutions-parliamentarians)) *Wording note:* the official statements tie the Commission breach to "a Chinese state-affiliated entity." They name APT31 only for the parliamentarian campaign. This page follows that wording.
- **Official finding.** The ICO reprimanded the **Commission**, not Microsoft. Its finding was that failures in basic patching and password management (default passwords were among the problems) left the server exposed. ([ICO news release, July 2024](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/07/ico-reprimands-the-electoral-commission-after-cyber-attack-compromises-servers/))

### Why it belongs on this wiki

The attack came through an **unpatched, self-hosted Microsoft Exchange server**, the same kind of Microsoft infrastructure exposure described for county election offices on [Microsoft Stack and USB Updates](Microsoft-Stack-and-USB-Updates). The UK case shows the exposure is real and that it has been exploited against an election body. It is not evidence about any U.S. county tabulator or result.

### Sources

Primary and official:
- [Electoral Commission: "Electoral Commission subject to cyber-attack" (8 Aug 2023)](https://www.electoralcommission.org.uk/media-centre/electoral-commission-subject-cyber-attack)
- [NCSC: "UK calls out China state-affiliated actors for malicious cyber targeting of UK democratic institutions and parliamentarians" (25 Mar 2024)](https://www.ncsc.gov.uk/news/china-state-affiliated-actors-target-uk-democratic-institutions-parliamentarians)
- [GOV.UK: "UK holds China state-affiliated organisations and individuals responsible for malicious cyber activity" (25 Mar 2024)](https://www.gov.uk/government/news/uk-holds-china-state-affiliated-organisations-and-individuals-responsible-for-malicious-cyber-activity)
- [ICO news release (July 2024)](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/07/ico-reprimands-the-electoral-commission-after-cyber-attack-compromises-servers/)
- [ICO reprimand PDF](https://ico.org.uk/media2/migrated/4030454/the-electoral-commission-reprimand.pdf)

Major news coverage:
- [Reuters: "UK Electoral Commission hacked by 'hostile actors'" (8 Aug 2023)](https://www.reuters.com/world/uk/uk-electoral-commission-says-it-was-targeted-by-hostile-actors-cyberattack-2023-08-08/)
- [BBC: "Cyber-attack on UK's electoral registers revealed" (8 Aug 2023)](https://www.bbc.com/news/uk-politics-66441010)
- [The Guardian: "Electoral Commission apologises for security breach involving UK voters' data" (8 Aug 2023)](https://www.theguardian.com/technology/2023/aug/08/uk-electoral-commission-registers-targeted-by-hostile-hackers)
- [BBC (ICO reprimand coverage)](https://www.bbc.co.uk/news/articles/c80gl8yvj9go)
- [TechCrunch, Aug 2, 2024](https://techcrunch.com/2024/08/02/how-the-theft-of-40-million-uk-voter-register-records-was-entirely-preventable/)
- [The Record](https://therecord.media/elections-agency-flaws-ico-hackers)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/uk-govt-links-2021-electoral-commission-breach-to-exchange-server/)
- [Computer Weekly](https://www.computerweekly.com/news/366599512/Basic-failures-led-to-hack-of-Electoral-Commission-data-on-40-million-people)
- [The Register, July 31, 2024](https://www.theregister.com/2024/07/31/uk_electoral_commission_ico/)

### Related U.S. documents she lists (not the UK case)

For the separate claim that large U.S. voter datasets have also appeared in foreign holdings, Benson points to a July 2026 White House document release titled "China's Acquisition and Exploitation of American Voter Data," and to secondary analyses of a captured inventory that includes a row of unspecified U.S. voter data. Those are not the UK breach:

- [GlobalSecurity analysis of the released documents](https://globalsecurity.org/intell/library/reports/2026/0717/2-prc-voter-data/analysis.html)
- [Rational Ground breakdown of the 204-million-row figure](https://www.rationalground.com/p/204-million-voter-records-what-the)
- White House release page: search [whitehouse.gov](https://www.whitehouse.gov/) for the document title. Prefer the official landing page once confirmed; do not guess a filename.

*The Washington Post* observation she repeats is that the United States has no official nationwide voter database, so a very large "U.S. voter" row in a foreign inventory may have come from commercial or political-party pipelines rather than a hacked state election system. That is a source-path caution, not a clearance.

Reporting on Microsoft's "digital escorts" program and later Defense Department audit orders is also a separate thread (ProPublica, July 2025, and subsequent DoD statements). It does not prove an elections-system intrusion.

## 2. The Patch That Grounded America (November 2026)

Benson's second essay places a Microsoft Patch Tuesday, a Microsoft 365 outage, and an FAA nationwide ground stop in the same week, then asks what that dependency means for county offices that are told to apply Microsoft patches. She is explicit that officials said the FAA event was not a cyberattack and was not caused by the Microsoft outage, and that she is writing about a shared *dependency* and an undisclosed FAA software stack, not a demonstrated common exploit.

### Patch Tuesday, November 10, 2026 — the count depends on who is counting

| Source | What it says about the Nov 10, 2026 Microsoft release |
| --- | --- |
| Benson, [The Patch That Grounded America](https://moebenson.substack.com/p/the-patch-that-grounded-america) | "roughly 1,100 security fixes" |
| [SecurityWeek, Nov 10, 2026](https://www.securityweek.com/exploited-outlook-zero-day-among-1094-flaws-patched-by-microsoft/) | Headline and body: **1,094** flaws patched; an exploited Outlook zero-day among them |
| [CrowdStrike Patch Tuesday analysis, Nov 10, 2026](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-november-2026/) | Benson cites CrowdStrike as counting **1,252** vulnerabilities in that release, **68** rated critical |

Those numbers are not the same. This page does not pick a winner. "Roughly 1,100" is a fair informal rounding of SecurityWeek's 1,094; it is not a rounding of CrowdStrike's 1,252. If this wiki quotes a single figure, it should say whose count it is.

### The Outlook zero-day, CVE-2026-124194

Benson identifies an Outlook flaw tracked as **CVE-2026-124194**, already exploited as a zero-day, that "tricks the mail client into connecting to an attacker's server without warning and hands over the user's login hash." She writes that CISA added it to the Known Exploited Vulnerabilities catalog the same day it shipped, with a federal patch deadline of November 24, 2026 (14 days).

Sources she gives:

- [CrowdStrike, Nov 10, 2026](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-november-2026/)
- [SecurityWeek, Nov 10, 2026](https://www.securityweek.com/exploited-outlook-zero-day-among-1094-flaws-patched-by-microsoft/)
- [ImmunitySec write-up of CVE-2026-124194](https://www.immunitysec.com/intel/32_cve-2026-124194-outlook-zero-day-november-patch-tuesday/)

Readers should also open the official CVE / Microsoft Security Response Center entry and the CISA KEV catalog entry for this CVE, once those pages are confirmed, rather than relying only on a secondary blog. If the official identifier, date, or deadline differs from the outline, the official catalog controls.

### Microsoft 365 outage, November 12, 2026

- [Reuters, Nov 12, 2026](https://www.reuters.com/technology/microsoft-365-outlook-down-thousands-us-users-downdetector-shows-2026-11-12/) *(automated check blocked; verify by manual click)*
- [SecurityWeek, Nov 12, 2026](https://www.securityweek.com/microsoft-365-outage-disrupts-outlook-exchange-online-and-teams/)

Benson describes an outage affecting Outlook, Teams, and Copilot in 74 countries, with Microsoft pointing to a network-capacity upgrade and settings pushed after a recent change. Confirm the "74 countries," product list, and Microsoft's official wording in those stories or in Microsoft's own service-status post.

### FAA nationwide ground stop, November 13, 2026

Officials, as reported, attributed a nationwide FAA ground stop to problems on a long-standing telecommunications network, said there was no cyberattack, and declined to blame the Microsoft outage:

- [CBS News, Nov 13](https://www.cbsnews.com/news/faa-issues-nationwide-ground-stop/)
- [The Verge, Nov 13](https://www.theverge.com/news/1033489/faa-ground-stop)
- [WIRED, Nov 13](https://www.wired.com/story/the-faa-nationwide-ground-stop-is-over/)
- [Reuters, Nov 13](https://www.reuters.com/world/us/faa-issues-national-ground-stop-due-extraordinary-circumstance-reasons-safety-2026-11-13/) *(automated check blocked; verify by manual click)*
- [Reuters, Nov 14](https://www.reuters.com/business/aerospace-defense/us-flight-shutdown-exposes-deepening-air-traffic-network-crisis-2026-11-14/) *(automated check blocked; verify by manual click)*
- [GeekWire, Nov 13, on DHS comments about no Microsoft link](https://www.geekwire.com/2026/dhs-chief-sees-no-microsoft-link-to-faa-ground-stop-says-possible-ai-role-being-investigated/)
- FAA later Q&A: [Nationwide Ground Stop: Questions and Answers](https://www.faa.gov/newsroom/nationwide-ground-stop-questions-and-answers) (Nov 15, 2026)

Benson's "10,000 flights" and "2 million people stranded" figures should be checked against those contemporaneous reports and the FAA Q&A; if a source says "about" or gives a different cancellation count, quote that source's wording. L3Harris's role as the FAA Telecommunications Infrastructure contractor is described by the company and in reporting:

- [L3Harris FTI capability page](https://www.l3harris.com/all-capabilities/faa-telecommunications-infrastructure-fti)
- [Unleashed.news, Nov 13, on a reported L3Harris network update](https://www.unleashed.news/news/2026/11/sources-say-an-l3harris-network-update-crashed-the-system/)
- [Nacionale, Nov 13](https://www.nacionale.com/en/articles/what-is-l3harris-faa-ground-stop-telecommunications-network-outage) *(automated check blocked; verify by manual click)*
- [SAM.gov VSCS notice (Nov 8, 2026)](https://sam.gov/opp/cee488809b6348148515b37b5609d860/view)

Benson states, correctly as a public-record point, that she has **not** seen an official FAA disclosure of the operating system under that network, and she is not asserting that it is Microsoft. An FOIA for the software stack, not a leap from contractor affiliation, is the test she proposes.

Legacy FAA technology coverage from the same month (floppy disks in air-traffic systems, a planned phase-out) is a separate equipment story:

- [Reuters, Nov 5, 2026](https://www.reuters.com/world/us/us-faa-says-it-will-phase-out-floppy-disks-air-traffic-control-by-2028-2026-11-05/) *(automated check blocked; verify by manual click)*
- [Ars Technica, Nov 6, 2026](https://arstechnica.com/tech-policy/2026/11/faa-to-finally-ditch-floppy-disks-in-what-it-calls-historic-tech-upgrade/)
- [Air Data News, Nov 9, 2026](https://www.airdatanews.com/us-air-traffic-controllers-still-rely-on-floppy-disks-and-will-until-2028/)

### Why this sits next to county election offices

CISA and vendors tell clerks to apply Microsoft patches on EMS and office systems. ES&S and Dominion EMS products run on Windows, as documented on [Microsoft Stack and USB Updates](Microsoft-Stack-and-USB-Updates). A mandatory federal KEV deadline on an Outlook zero-day would, if the CISA listing is confirmed, put federal agencies and many state and local offices on a short patch clock in the same week as the outage and the FAA stop. That is a scheduling and dependency fact. It is not evidence that any county applied a bad election-system patch.

## 3. "European election-infrastructure failures from similar updates"

The outline for this wiki asked for a section on European election-infrastructure failures caused by similar updates. In [The Patch That Grounded America](https://moebenson.substack.com/p/the-patch-that-grounded-america), Benson writes that a patch rolled out to election infrastructure in several European countries, that systems then threw errors and delayed votes, and that she "covered that in my last post."

The immediately previous post, [The Front Office](https://moebenson.substack.com/p/the-front-office), is about the **2021 UK Electoral Commission data breach** (unpatched Exchange / ProxyShell), not a multi-country 2026 election-*tabulator* or EMS update failure. This wiki did not find, in that essay or in a primary source collected for this wiki, a documented set of European *election-system* outages in 2026 caused by a vendor or Microsoft update comparable to the FAA story.

**[SOURCE NEEDED]** for each named country, date, system, and official incident report. Until those exist, this page does not invent a European "update wave." The documented European case on this page is the UK Electoral Commission breach above.

*Source check, Nov 20, 2026:* All 18 source links listed at the end of [The Patch That Grounded America](https://moebenson.substack.com/p/the-patch-that-grounded-america) are already cited on this page. They cover the FAA ground stop, the L3Harris network, November Patch Tuesday and the Outlook zero-day, the Nov 12 Microsoft outage, and FAA legacy technology. None of them is about a European election system. The European paragraph in that essay has no source link of its own and points back to [The Front Office](https://moebenson.substack.com/p/the-front-office). That post's sources (ICO, BBC, BleepingComputer, The Register, TechCrunch, Computer Weekly, The Record, GlobalSecurity, Rational Ground) cover the 2021 UK Electoral Commission breach and the 2026 PRC voter-data documents, not a 2026 multi-country update failure.

### Candidate sources reviewed (adjacent or related, not the claimed event)

These six items were found while searching for the essay's claim that a 2026 patch caused election-system failures in several European countries. **None of them documents that event.** They are listed so readers can see what was checked and what the nearest real cases look like.

1. **Related (Microsoft outage, EU institutions).** POLITICO Europe, Nov 13, 2026, [EU institutions survive Microsoft outage unscathed](https://www.politico.eu/article/eu-institutions-survive-microsoft-outage-unscathed/). It reports very limited impact on EU institutions, with only minor SharePoint slowness. It is not about election systems, and it cuts against a picture of widespread European failure that week.
2. **Related (Microsoft outage, European dependency).** POLITICO Europe, Nov 13, 2026, [Microsoft outage renews European calls to detox from US tech](https://www.politico.eu/article/microsoft-outage-renews-european-calls-to-detox-from-us-tech/). It covers the 74-country outage and Europe's reliance on non-European infrastructure. It describes no election-system failure.
3. **Adjacent (election system incident, single country, not a patch).** swissinfo.ch (French), Mar 10, 2026, [Cette panne fait reculer le vote électronique de plusieurs années](https://www.swissinfo.ch/fre/politique-suisse/cette-panne-fait-reculer-le-vote-%c3%a9lectronique-de-plusieurs-ann%c3%a9es/91074229). It reports that a Basel e-voting glitch involving a USB key left about 2,000 votes uncounted, that a criminal investigation into suspected manipulation was opened, and that the pilot was suspended through Dec 31, 2026. This is one canton, and the story does not involve a software update rolled out across countries.
4. **Adjacent (election errors, 2024, single country).** The Brussels Times, Jun 27, 2024, [Not ruled out that errors in electronic voting impacted Belgian election results](https://www.brusselstimes.com/1112521/not-ruled-out-that-errors-in-electronic-voting-impacted-belgian-election-results). It reports that 2,171 voters were given the wrong ballot documents. It is from 2024 and is not tied to a patch.
5. **Adjacent (election IT delayed, not failed).** Czech Ministry of the Interior, [Ministerstvo vnitra navrhuje posun spuštění vybraných informačních systémů veřejné správy](https://mv.gov.cz/clanek/ministerstvo-vnitra-navrhuje-posun-spusteni-vybranych-informacnich-systemu-verejne-spravy-prioritou-je-bezpecnost-a-stabilita.aspx). It proposes delaying the launch of the election information system (ISSV) from 2026 until after Jan 1, 2028, citing security and stability. This is a postponement, not a failure after an update.
6. **Related (software flaw, European government sites, not elections).** Reuters, via CTV News, Oct 21, 2026, [European government websites go dark as software flaw sparks security scramble](https://www.ctvnews.ca/sci-tech/article/european-government-websites-go-dark-as-software-flaw-sparks-security-scramble/). It reports that government websites were taken offline as a precaution after a PHP vulnerability. It does not report votes delayed or election systems failing.

As of Nov 20, 2026, no primary source has been located for the specific claim that a 2026 patch caused election-system failures across several European countries. **[SOURCE NEEDED]** stays on that claim.

## What would tighten this page

- Direct quotations from the ICO reprimand and the NCSC attribution notice.
- The official CVE / MSRC and CISA KEV entries for CVE-2026-124194.
- Microsoft's official incident wording for the Nov 12 outage (country count included).
- FAA official cancellation and passenger figures, if published.
- Any official European election-board notices about 2026 software-update failures, if they exist.

## Sources

All in-line links above, plus:

- Morissa Benson, [The Front Office](https://moebenson.substack.com/p/the-front-office); [The Patch That Grounded America](https://moebenson.substack.com/p/the-patch-that-grounded-america)
- [ICO reprimand PDF](https://ico.org.uk/media2/migrated/4030454/the-electoral-commission-reprimand.pdf) and [ICO news release](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/07/ico-reprimands-the-electoral-commission-after-cyber-attack-compromises-servers/)
- News and vendor analyses listed in each section

---
**Related pages:** [Home](Home) · [Hypothesis](Hypothesis) · [The Network](The-Network) · [Microsoft Stack and USB Updates](Microsoft-Stack-and-USB-Updates) · [Europe Parallel](Europe-Parallel) · [CVR Method](CVR-Method) · [EO 14399](EO-14399) · [Cedar Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
