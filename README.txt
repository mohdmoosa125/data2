Laws of India from India Code (indiacode.gov.in), cleaned for ingestion.

Central/ : central acts, the Constitution of India, central rules, regulations, ordinances,
           orders, statutes, notifications, circulars and the other India Code collections.
<State>/ : the same for each of the 36 states and union territories.

Only documents with a real text layer whose English text passed the quality checks are included:
80%+ of words are legal-English vocabulary, and (page-by-page) nearly every page is readable text.
Scanned PDFs, broken OCR and legacy Hindi-font text were removed. Repealed laws are included and
marked "repealed": true in the manifest.

text/<Central|State>/<Kind>/<Law name>.txt  English text (as extracted by India Code)
manifest.jsonl  one JSON line per law: title, state, kind, year, act_number, department,
                long_title, repealed, pdf, text (paths inside this zip), source_url, quality,
                pdf_text_layer (false = the PDF is a scan; use the .txt, India Code's OCR of it)

Not chunked.

PDFs
----
The official PDFs are too large for the repository (about 42 GB). They are attached to the
release "v1-pdfs" as 48 zip files under 2 GB each, one or more per Central/state:
  https://github.com/mohdmoosa125/data2/releases/tag/v1-pdfs
Inside each zip the paths match the manifest's "pdf" field (pdf/<Central|State>/<Kind>/<Law name>.pdf).
pdf_parts.json lists the parts and which part holds each PDF ("pdf_to_part").
