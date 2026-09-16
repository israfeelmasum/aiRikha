# AI Rickshaw (aiRikha)

**A Secure-by-Design, App-Summoned Driverless Electric Rickshaw for Bangladesh — reference design, cyber-security and safety architecture, and the coming displacement of the country's lowest-paid transport workers.**

**Author:** Md Israfeel — Founder, Fellow Technology LLC | ICT Bangladesh; University of Central Florida
**Contact:** israfeel.us@gmail.com · [israfeelmasum.com](https://israfeelmasum.com) · +880 1753-060119
**Version:** 1.0 (15-16 September 2026) · **Licence:** CC BY-NC-SA 4.0 · **Preprint:** the 20-page research article is on ResearchGate (DOI [10.13140/RG.2.2.35450.45767](https://doi.org/10.13140/RG.2.2.35450.45767)), submitted to arXiv (cs.CR; cross-listed cs.AI, cs.LG, cs.SE; identifier added on announcement) and to Preprints.org (ID 233681, in screening)

## What this is

**Two documents.** `AI_Rickshaw_Research_Article_v1.0.pdf` is the 20-page research article (eleven figures, fourteen tables, 45 references): the manuscript for arXiv and journal submission, built around four contributions — a Bangladesh-specific architecture; software-enforced traffic compliance that makes regulation executable; an integrated cyber-physical security architecture; and the demonstration that embodied AI can threaten even the lowest-income manual occupations, with a just-transition framework. `AI_Rickshaw_Paper_v1.0.pdf` is the 119-page Technical Report v1.0, the supplementary reference design behind it. The paragraphs below describe the report; the article condenses it.

Bangladesh moves on rickshaws: about a quarter of Dhaka's trips, and one to two million battery-run three-wheelers in the capital alone, each supporting a driver from one of the country's lowest-income informal transport workforces. This paper presents **AIR-1**, a complete, build-ready reference design for a driverless rickshaw (a proposed Level-4-style low-speed system inside a narrow operational design domain), and uses it to make an uncomfortable argument: every component needed to remove the driver exists today at commodity prices, and the economics will pull the vehicle onto the road whether or not the country prepares. **Safe, integrated, driverless operation in Dhaka has not yet been demonstrated by anyone, this paper included**; the paper is the specification of how that demonstration would be attempted.

A driverless vehicle summoned by a phone is also a networked computer that carries people, so the design is **secure by design**. A threat analysis and risk assessment in the structure of ISO/SAE 21434 and UN R155 identifies eleven threat classes (credential theft, Bluetooth relay on the unlock, fake vehicles, cloud compromise, tampered updates, cellular interception and denial of service, GNSS spoofing and LiDAR/camera adversarial inputs, prompt injection through the voice assistant, CAN injection, theft, data exfiltration) and answers them with a five-zone defence in depth: passkey identity with one-time, proximity-bound unlock tokens; a zero-trust, self-hosted fleet cloud with HSM-held keys and four separated identities; mutually authenticated connectivity that fails safe; secure-boot compute with signed roll-back-capable updates, sensor-integrity monitors and a deterministic LLM intent gateway; and a vehicle gateway on which torque, steering and brake frames are accepted only from the hard-wired safety microcontroller, the sole validated actuator gateway, which forwards, limits, rejects or overrides the autonomy computer's motion requests, so that compromise of the back end does not directly confer actuator authority. Every control is mapped to ISO/SAE 21434 work products and UN R155 threat categories and tied to a penetration-test gate.

The paper also specifies the vehicle (chromoly fork and roll cage sized by fatigue and rollover analysis, dual-circuit brake-by-wire with a 30 ms pressure-loss failsafe, a wading probe for floodwater, air-curtain optics, a three-tier thermal governor, a swappable 4.1 kWh LiFePO4 pack), the software stack (ROS 2, open-weight models, on-device Bangla voice), a Dhaka driving policy with a crowd-creeping mode, a safety and privacy architecture (hard-wired e-stops, panic buttons and Bangla distress keywords that open an alert chain to an operator safety desk and, where an approved interface exists, the 999 service, four-identity privacy under the Personal Data Protection Act 2026), seven Dhaka scenarios, an evidence-gated validation programme, and a socioeconomic transition architecture (garage franchise, microfinance co-ownership, a BDT 60 per vehicle-day Just Transition Fund, draft statutory schedules).

The paper is deliberately **two-sided**. Section 1.6 sets what the lowest-income workers of a lower-middle-income country stand to lose (income before jobs, debt secured on a devalued vehicle, a skills gap, no safety net) against what passengers, pedestrians and co-owning drivers stand to gain (road safety, women's and children's security, cyber-secured money and data, protected assets, clean air, access for all), and names the mechanism in the design that connects each line: the BDT 60 per vehicle-day levy, the garage franchise, microfinance co-ownership, the first offer of the new jobs, the pause trigger and fare parity. The same release presents the project as a complete intelligent-mobility platform against a thirty-item reference checklist (Appendix I): a readiness classification of every subsystem into mature, needs-engineering, experimental and to-be-validated classes (4.4); a multi-source energy and harvesting evaluation under conservation of energy, in which only the grid, the solar roof and regenerative braking are credited and regenerative suspension, thermoelectric, tyre-vibration and acoustic harvesting are classed experimental (5.13); a Bangladeshi perception taxonomy, connectivity-failure and operating-mode specifications (6.8-6.10); incident detection and digital emergency response, theft and tamper protection, passenger-security scenarios, a cyber-physical command boundary, a service-chain threat model that includes charging and battery-swap stations, a structured hazard analysis and a redundancy inventory (8.9-8.12); the payment ecosystem (9.6); a training programme with data governance and the research-prototype restrictions with a ten-phase roadmap (11.6-11.7); and an extended scenario library (Appendix E). The vehicle keeps the three-wheel rickshaw architecture (one steered front wheel, two driven rear wheels), its painted body and its open cabin throughout.

**No AIR-1 vehicle-performance value in either document is a measured prototype result.** Every quantitative value carries an evidence label: vendor specification, literature, model output, proposed requirement or analytical estimate (E1 to E5); the "measured" category (E6) is explicitly empty until AIR-1 is built and tested. A second, deliberately blunt review reduced the paper's weaknesses to fifteen points; all fifteen are accepted and answered point by point in Section 14.3 (Table 34) of the paper, with the commitment for version 2.0. **The platform is under continuous development**: interim results, code and data will be posted here between numbered versions, and version 2.0 will report the first measured values (fork fatigue rig, tilt table, hardware-in-the-loop brake and fault suite, thermal chamber, co-simulation benchmark, closed-course kilometres).

## Contents of this repository

| Path | What it is |
|---|---|
| `AI_Rickshaw_Research_Article_v1.0.pdf` / `.docx` | The research article (20 pages, 11 figures, 14 tables, 45 references): the arXiv and journal manuscript, with the sensor and equipment specification table, the security model, the economics and displacement charts, the validation metrics and the training programme |
| `AI_Rickshaw_Paper_v1.0.pdf` / `.docx` | Technical Report v1.0, the supplementary reference design (119 pages, 45 figures, 62 tables, 200 references) |
| `AI_Rickshaw_Gap_Analysis_and_Enhancement_Matrix_v1.0.pdf` / `.docx` | The 16 design pillars against the earlier draft, review corrections, the security re-framing, the response to the second review, the platform extensions and the publication plan |
| `arxiv/` | The arXiv submission kit: metadata fields (title, author, abstract, comments, categories, licence) ready to paste |
| `PUBLISH.md` | Step-by-step instructions for the GitHub release and the arXiv submission |
| `video/AI_Rickshaw_concept_video.mp4` | The 31-second concept video (1080p); `video/full/` holds the frames used for Figure 3 |
| `figs/png/` | All 45 figures at print resolution (including the author's three concept sheets), plus the author photo |
| `figs/src/` | Python sources: SVG diagrams (`svgkit.py`, `diagrams_a-e.py`, `journal_figs.py`, `journal_coverage.py`, `drawing.py`, `routes.py`, `storyboard.py`), charts (`charts.py`, `energy_eval.py`), the reduced-order models (`pillars.py`: fork fatigue, brake failsafe, rollover, thermal governor, hump detection, social-force crowd simulation) and the banners (`banners.py`) |
| `figs/html/`, `figs/render.py` | Intermediate HTML for the SVG diagrams and the headless-Chromium renderer |
| `figs/results.json`, `figs/results_pillars.json` | Every computed number used in the text |
| `paper/` | docx-js build (`build.js`), report content (`content1-4.js`), article content (`journal_content.js`, `build_article.sh`), companion content (`gap_content.js`, `build_gap.sh`), references (`refs.js`), post-processing (`postfix.py`) |
| `banners/` | Presentation banners: the concept infographic (`AI_Rickshaw_concept_infographic.png`) and the two 3840×2160 banners (Dhaka's 100 real-world problems; the RMG campus deployment) |
| `CITATION.cff`, `LICENSE.md` | Citation metadata and the licence |

## Reproducing the figures and the manuscript

```bash
pip install matplotlib numpy pillow playwright && playwright install chromium   # plus the Noto Sans Bengali system font
cd figs/src && python3 pillars.py && python3 charts.py && python3 drawing.py && python3 storyboard.py \
  && python3 diagrams_a.py && python3 diagrams_b.py && python3 diagrams_c.py && python3 diagrams_d.py && python3 diagrams_e.py && python3 energy_eval.py && python3 routes.py && python3 journal_figs.py && python3 journal_coverage.py
cd .. && python3 render.py            # renders figs/html/*.html to figs/png/ with headless Chromium
cd ../paper && npm install docx && node build.js && python3 postfix.py AI_Rickshaw_Paper_v1.0.docx && ./build_article.sh && ./build_gap.sh
```

`pillars.py` re-runs the crowd simulation (a few minutes); set `FAST=1` to reuse the cached results in `figs/results_pillars.json`. `build.js` reads the figures from `../figs/png`; a PDF is produced from the .docx with LibreOffice (`soffice --headless --convert-to pdf`).

## How to cite

Research article:

> M. Israfeel, "AI Rickshaw: A secure, geofenced, solar-assisted autonomous electric rickshaw for Bangladesh and the displacement risk to the lowest-income transport workers," research article, version 1.0, Fellow Technology LLC / ICT Bangladesh, Dhaka, Bangladesh, 16 Sep. 2026. doi: 10.13140/RG.2.2.35450.45767 (ResearchGate preprint); arXiv (cs.CR; cross-listed cs.AI, cs.LG, cs.SE), identifier to follow. https://github.com/israfeelmasum/aiRikha

Technical report (supplementary reference design):

> M. Israfeel, "AI Rickshaw: A secure-by-design, app-summoned driverless electric rickshaw for Bangladesh — reference design, cyber-security and safety architecture, and the coming displacement of the country's lowest-paid transport workers," Technical Report v1.0, Fellow Technology LLC / ICT Bangladesh, Dhaka, Bangladesh, 15 Sep. 2026. https://github.com/israfeelmasum/aiRikha

## Licence and attribution

Copyright © 2026 Md Israfeel. Published under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Non-commercial reuse, adaptation and redistribution are permitted with attribution and share-alike; commercial use, including the manufacture, sale or operation of vehicles based on the design, requires a written licence from the author. Anyone who builds on the design is asked to cite the paper, to follow its safety methodology (a stated operational design domain, an independent hard-wired emergency-stop path, a defined minimal-risk condition for every state, evidence-gated validation with published metrics) and its privacy and security design, or to document every deviation. See Section 16 of the paper for the intellectual-property position and the prior-art declaration.
