# CLAUDE.md

Project: a sidur (prayer book) for Lucy's bat mitzvah, March 20, 2027 at 390 Social, Park Slope. Service leader: Student Rabbi Miranda DiPaolo (second year at Hebrew Union College); her interview is in `notes.md` section 3a and feeds the "About Miranda" page, the last page of the book (she/her, assumed until confirmed).

## Key files

- `sidur-draft.md` is the working outline of the book. Lucy's pages hold first person bullets of her key points, in her own words, until the family dictates final text.
- The shareable "Lucy's Sidur" Google Doc (https://docs.google.com/document/d/12L6MUXqn5XktArxDdQy0sIg6nbrPo-NRxE2cUihWfLw/edit) is where the book is now edited. It mirrors `sidur-draft.md` with About, Hebrew, transliteration, and English added, one prayer per page (page break before each section heading). Type: English in Lora (body 13 pt, headings 22/18/16 pt, bold labels, transliteration in bold so it stands apart from the regular weight translation, as in Natalie's sidur), Hebrew in Frank Ruhl Libre 18 pt, right to left. Setting a font through the Docs API with weight 400 clears bold, so bold text needs weight 700. Keep both in sync when either changes. Others edit the doc too (a note was added at Aleinu during the 2026-12-14 Miranda meeting), so read it fresh before every change and keep their notes. The earlier Claude Doc version is no longer updated.
- `liturgy.md` holds the Hebrew, transliteration, and English set in the Google Doc, with the source and wording choices behind them.
- `archive/` holds superseded drafts; do not edit.
- `notes.md` is the canonical record. Each section lists what Natalie's sidur had and what Lucy dictated.
- Lucy reads her Torah portion from transliteration on her own sheet (IMG_0507); the sidur's aliyot pages stay Hebrew and English.
- `Sidur/*.heic` are photos of Natalie's sidur and of Lucy's Torah and Haftarah sheets (IMG_0507 to IMG_0512); reference only, do not edit.
- Stage directions in the doc (who leads or sings a prayer) go in an italic line under the heading, such as "Sung by Miranda".
- Miranda's service suggestions and recorded conversations with Lucy go in `notes.md` under a dated "Meeting with Miranda" section; Lucy's answers there are raw material like any interview. Her 2026-12-14 changes are in place: Mi Chamocha after V'ahavta, sung by Miranda; the Amidah ends Kedushah (with Miranda's sung response), Silent Prayer, V'shamru; Mi Shebeirach before Returning the Torah; Hagbah and G'lilah after the maftir; Oseh Shalom after the Mourner's Kaddish.
- Lucy's D'var Torah is her own writing, done with Miranda in a separate doc; the sidur gives it a page with a bracketed placeholder, followed by Parents' Remarks (same page) and Birkat Kohanim (own page). Notes on it go in `notes.md` section 29.
- Modern songs Miranda may sing (such as Debbie Friedman's Mi Shebeirach) are not typed in from memory; the doc prints the traditional prayer text, and song words come from Miranda or the family.
- `sources/` holds Lucy's own writing. It is in her voice, so it can be quoted and used to calibrate tone.

## Rules

- Process: interview per section, raw answers go in `notes.md`, key points go as bullets in `sidur-draft.md`. Do not write prose in Lucy's voice; the family writes it. When they dictate a page, enter it word for word, fixing only obvious transcription errors.
- Record Lucy's words as she says them. Light cleanup only (filler words, false starts); do not rewrite her voice or add ideas she did not say.
- Prayer wording follows Natalie's sidur (Reform wording, God's name as יְיָ) unless a section says otherwise. Hebrew is checked against Sefaria before it goes in the doc; see `liturgy.md`.
- Prayer pages have no "About:" or "The prayer:" labels: the explanation comes first, then Hebrew, bold transliteration, and plain English. Lucy's text in the doc sits under a bold "From Lucy:" label. Use "From Lucy (draft):" until Lucy has reviewed that section.
- Never use em dashes, en dashes, or clause joining hyphens in any text.
- Update README.md and this file after every change.
