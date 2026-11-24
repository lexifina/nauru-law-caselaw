# Nauru law: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Nauru's case law, which global-law reads at `nauru/national/caselaw/`.

Decisions of the Supreme Court of Nauru, the District Court, the Nauru Court of Appeal and the High Court of Australia on appeals from Nauru (until 2018), as published by the Government of Nauru on RONLAW (ronlaw.gov.nr, Department of Justice and Border Control). One file and one commit per decision, in decision-date order, dated the day of the decision. Layout: `<court>/<year>/<citation-or-date>-<parties>.md`, each with YAML front matter (court, date, number, url, source, title).

Currently: 556 decisions from 1977-03-03 to 2026-11-24 (54.89% of 1,013: for each court and year the highest neutral-citation number RONLAW shows, 964 in all, plus 49 decisions RONLAW publishes without a citation). 380 more decisions on RONLAW are not published here: 169 asylum, 160 sexual offence, 24 family, 19 minor, 4 scanned PDF with no text layer (needs OCR), 3 health, 1 OCR date 1962-02-09 does not fit RONLAW's year 2024 (OCR misread).

Protected matters (asylum and refugee appeals, family, minors, sexual offences, health) are left out. 24 decisions RONLAW publishes only as scans with no text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (an English vocabulary test, a date that fits RONLAW's year) and goes through the same protection; scans not yet read are held.
