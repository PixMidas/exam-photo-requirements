# Exam and public-service photo and file requirements (mostly Brazil)

A small, sourced dataset of the file rules that applicant portals enforce on uploads: accepted formats, size limits and, where published, dimensions. Each row points to the official edital PDF or service page it was read from, with the clause number when the source has one. No blogs, no forum answers.

Each row carries its own `last_verified` date. Editais can be rectified and portals change; check the source before relying on a row.

Not an official source. Each row shows the date it was checked. Rules change; always confirm with the issuing body. Provided as is under CC BY 4.0, without warranty.

> **Disclaimer:** Informational only, not an official source, and provided with no warranty. Rules, laws and file sizes change, and this dataset may not reflect the latest change. Always confirm in the official edital or service page before you apply. You are responsible for how you use it.

**Cite this dataset:** PixMidas. Exam and public-service photo and file requirements (mostly Brazil), version 1.0. Zenodo. https://doi.org/10.5281/zenodo.24185961

Also available on Hugging Face: https://huggingface.co/datasets/PixMidas/exam-photo-requirements

## What the data shows

- There is no single "FGV rule" or "Cebraspe rule". Each edital sets its own limit. Among the FGV photo rows, five cap the photo at 1 MB and one (DPGE-RJ XXIX) allows 5 MB and also accepts PDF. The OAB rule has not moved: the 45º, 47º and 48º Exames de Ordem all state the same item 2.4.6, foto 3x4 in JPEG or JPG up to 1 MB.
- Accepted formats differ between institutions. FGV photo rows accept JPEG/JPG only. The Cebraspe PC-PE 1/2023 edital states no photo format or size (items 6.4.4 and 6.4.4.1) and defers to the inscription system. A file that passes one upload can be refused by another.
- Detran-SP's recurso de multa (JARI) flow does not list JPG or PNG among accepted formats. A photo has to be turned into a PDF first.
- Detran-SP vehicle services limit each attachment to 1.2 MB and all attachments together to 15 MB.
- ENEM 2026 takes no candidate photo at registration, but the supporting documents for atendimento especializado must be PDF, PNG or JPG, up to 2 MB (item 4.6 of Edital INEP nº 64/2026).
- Outside Brazil, for comparison: the US visa photo must be JPEG, square, 600 to 1200 px, at most 240 kB. The UK passport photo page gives a file size of 50 KB to 10 MB and at least 600 x 750 px.

## Files

- `requirements.csv` and `requirements.json`: the same data in two formats.

Fields: `id`, `process`, `organization`, `issuer`, `country`, `document_type`, `section` (clause in the source), `accepted_formats`, `max_size_mb`, `max_files`, `max_total_mb`, `dimensions`, `other_rules`, `source_url`, `last_verified`. Empty means the source does not state it.

## Method

Primary sources only: the published edital PDF or the official service page, read for the upload rule. The clause number lets you check a row in under a minute. Rows are written by hand, not scraped.

## Not included, on purpose

- gov.br account verification: it uses live camera capture, not a file upload.
- Cebraspe's public upload page publishes no numeric limit, and the PC-PE 1/2023 edital states none for the photo either; both defer to the inscription system.
- ENEM 2026 has no candidate photo upload at registration; only the atendimento especializado documents are listed.
- Rules that sit only behind a login are not published here unless an official document states them.

## License

CC BY 4.0, see `LICENSE`. Use it freely, including commercially. Please credit "PixMidas" and link to https://www.pixmidas.com.

## Corrections

Found a rule that changed? Open an issue with the source link and clause number.

Maintained by [PixMidas](https://www.pixmidas.com), free browser tools that process files on your own device.
