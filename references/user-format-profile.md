# Configurable Chinese Bid Document Format

This is a configurable fallback format for Chinese bid/response documents. Apply the current user's supplied format when available. Procurement-mandated forms, order, wording, and submission rules take precedence. These settings are house-format options, not a national standard or a claim that every buyer accepts them.

## Page and cover

- Paper: A4, 210 x 297 mm.
- Page setup: portrait orientation, normal multi-page layout, gutter position left with gutter width 0; margins top 2.54 cm, bottom 2.54 cm, left 1.91 cm, and right 1.91 cm. Apply to the intended section(s) and verify section-level settings rather than assuming one change updates the whole document.
- First inspect user-provided reference/response files for an appendix or embedded company cover template and extract its layout and fields. Prefer the procurement's own cover when supplied. If no usable cover/template exists, apply this fallback profile; ask only when a missing detail affects compliance or cannot be determined from supplied materials. Never invent a logo, company identity, confidentiality level, bid number, signature, or seal.
- Bid title: centered, bold 22 pt 黑体; leave one blank line after it; single line spacing.
- Bid number: centered, 16 pt 仿宋_GB2312; leave two blank lines after it; 1.5 line spacing.
- `投标文件`: centered, 26 pt 宋体; leave three blank lines after it; 1.5 line spacing.
- Supplier name and legal representative/person in charge/authorized agent: vertically centered in the cover information area, 16 pt 宋体. Keep fill-in rules aligned and preserve the original form's underline lengths and positions.
- Date: centered, 16 pt 仿宋_GB2312, with one blank line before the footer.
- Keep related cover fields together on one page where practical. Remove unnecessary blank paragraphs or line breaks in small increments to improve fit, while retaining legibility, balanced whitespace, the cover's hierarchy, and every required field. Do not use cramped spacing or unreadably small type to force a one-page cover. A procurement-mandated cover takes precedence; report a genuine fit conflict instead of silently omitting required content.

If the procurement's own cover form uses different labels, sequence, blank lines, or underlines, preserve that form and do not force this cover profile onto it.

## Page-level functional units

- Treat the cover, contents, bid index (when used), each independent procurement form/declaration, each appendix item, and each major response unit as a distinct functional unit.
- Put the cover by itself. Begin contents on a new page; contents pages contain contents only. If the contents do not fit, continue them on the next page without placing another function on those pages.
- Start each independent form, declaration, or appendix item on a new page when consistent with the procurement's form order. Do not place the next unit after a short final paragraph or signature block on the same page; let the current unit own its last page.
- A single unit may continue across multiple pages. Keep its title with the first content, keep table headings with the rows they introduce, repeat table headers on continuation pages, and avoid splitting a requirement from its response or a signature block from its declaration where practical.
- When a unit spans pages, continuation pages remain part of that unit only; begin the next independent unit on a fresh page. Do not force an overlong table or response into unreadably small text merely to fit one page.
- For forms with a short body and a signature/date block, keep the signature block together and visually balanced within the same unit. Vertical placement may vary by unit; do not vertically center an entire long narrative or multi-page table.

## Contents

- Build the contents yourself for every multi-section response, even when the user supplies no contents page or supporting materials. Derive it from the procurement requirements and planned response structure; include required evidence categories and distinct required attachment units, and leave unsupported evidence fields/slots blank or marked for completion. Do not invent supplier facts or add generic sections without a requirement or an approved reason.
- Start on a new page. Center `目 录` (two full-width spaces between characters) in 16 pt 黑体, followed by one blank line at 1.5 line spacing.
- Show no more than three heading levels, with page numbers and continuous dot leaders. Contents entries use single line spacing and vertical centering where applicable.
- Level 1: `一、`, 12 pt 黑体, flush left.
- Level 2: `（一）`, 12 pt 宋体, indent one character.
- Level 3: `1.`, 12 pt 宋体, indent one additional character relative to level 2; include only when the response needs this depth.
- Use the same numbering sequence and labels in body headings and contents: Level 1 `一、`, Level 2 `（一）`, with consistent nesting and wording. Do not list a level in the contents if it is absent from the body, or vice versa.
- Number every authored major response section and its subordinate headings using the hierarchy below, and use the same title and numbering in the contents. A required appendix that functions as a distinct response unit may be a numbered Level 1 section with its required forms/material under it; ordinary reference appendices should not be promoted to standalone response sections without a procurement-based reason.
- For the single final contents and page-number check, follow the `Contents structure and page accuracy` section in `SKILL.md`.

## Bid index and body

- Bid index title: centered, 12 pt 黑体. Table text: centered, 10.5 pt 宋体. Use only when useful or required; do not add an index table that conflicts with the buyer's forms.
- Start the body on a new page.
- Center and bold the main opening title for each response section/form (where the controlling form permits). Keep subordinate headings in their defined hierarchy and alignment; do not center every paragraph or alter a buyer-supplied form's own heading layout.
- Level 1 heading: `一、`, 15 pt bold 黑体, centered on its own line, without trailing punctuation.
- Level 2 heading: `（一）`, 12 pt bold 宋体, on its own line, without trailing punctuation. Body text is 12 pt 宋体, not bold.
- Level 3 heading: `1.`, 12 pt bold 宋体. Body text is 12 pt 宋体, not bold, with a two-character first-line indent.
- Level 4 heading: `(1)`, 12 pt bold 宋体. Body text is 12 pt 宋体, not bold, with a two-character first-line indent.
- Level 5 heading: `①`, 12 pt bold 宋体. Body text is 12 pt 宋体, not bold; if it continues on a separate paragraph, indent the first line by two characters.
- Level 6 heading: `㈠`, 12 pt bold 宋体. Body text is 12 pt 宋体, not bold; if it continues on a separate paragraph, indent the first line by two characters.
- Level 7 heading: `(a)`, 12 pt 宋体, not bold. Body text is 12 pt 宋体, not bold; if it continues on a separate paragraph, indent the first line by two characters.
- Use 1.5 line spacing in body text. Leave one blank line after the text belonging to each completed level, except where this would split a fixed form, table, caption, or procurement-prescribed block.

## Images and tables

- Center images vertically in their paragraph while preserving aspect ratio. Place a centered 10.5 pt 宋体 caption directly below the image, followed by one blank line.
- Table header text: centered, 12 pt 黑体. Table cell content: centered, 12 pt 宋体, with vertical centering.
- Use the page margins in the Page and cover section above. The procurement's mandatory layout takes precedence.
- Vertically center cell contents by default. For a short standalone table, vertical centering of the table on the page may be used when it improves the form; keep long or continuous tables in normal top-down page flow.
- Table notes: left-aligned, 10.5 pt 宋体, single line spacing.
- Keep all fixed procurement table fields and source underlines. Do not replace a blank line or underscore with a new placeholder style where it changes the buyer's original form; if clarity is needed, add a separate companion checklist entry.
- When filling a source blank, place the value immediately above and aligned to the original underline so the underline remains visible directly beneath the value, as in the controlling form or approved reference. Preserve the source line's length and position; do not put text below/on top of the rule, append detached underscores, or shift the field to a new line. If the value is unknown, leave the original blank intact and track it in the companion checklist.

## Procurement-supplied forms

- Read the procurement file and its appendices for required response forms, declarations, tables, and schedules. Preserve their original wording, layout, fonts, alignment, spacing, field labels, underlines, borders, and numbering.
- Where a form is supplied, copy or reuse that form directly and fill only fields supported by verified user-provided material or explicit user instruction. Do not redesign it to match this house profile if that would change the original form.
- A standalone top-of-page label such as `附件1` may be removed only when it is clearly a redundant appendix marker, not part of the form title, required numbering, cross-reference, evidence identity, or prescribed sequence. Preserve all substantive official text and fields. Retain and flag any label whose function is uncertain.
- For uncertain fields, low-confidence text, or content the user explicitly says not to change, retain the original unchanged and record the question/open item in the companion checklist. Do not normalize, correct, paraphrase, or silently omit it.
- If a required form cannot be confidently extracted or its formatting may be damaged by conversion, preserve the source file and ask the user how to proceed; do not reconstruct uncertain wording from memory.

## Point-by-point response tables

- Preserve the procurement's supplied point-by-point table columns and order. For a commercial or technical clause table, when the supplier has confirmed acceptance and the selected response format calls for it, copy each procurement clause verbatim into the `投标应答`/response column, enter `无偏离` in `偏离说明`, and leave `备注` empty. Keep one row per requirement so the mapping remains auditable.
- Confirm the clauses one by one before using `无偏离`; otherwise leave the deviation field open for confirmation. When a clause asks for an actual number, product/model, delivery date, method, or other concrete detail, supply that verified detail rather than relying on a copied clause or a generic `满足` response.
- Do not add, remove, or rename columns in an official table. If the supplied form has no deviation or notes column, do not invent one; follow its existing response fields and explain unresolved deviations in the companion checklist.

## Header and footer

- Header: follow the procurement's supplied form or the user's approved response sample. Where the sample uses a thin horizontal rule, reproduce its placement, width, and spacing on newly authored pages; keep any supplied logo, centered company name, and confidentiality label only when provided and confirmed. Do not add a new rule or header treatment when the controlling procurement format conflicts or the sample does not contain it.
- Footer: center the page label in the format `第{PAGE}页` (for example, `第1页`) and use a live PAGE field when supported. Count the response cover as page 1 unless the procurement prescribes another sequence. Continue numbering across sections; do not restart at section breaks unless the official form requires it. Update fields and verify the displayed sequence after final pagination.
- Apply different first-page or section behavior only when needed to preserve the required cover and buyer form.

## Learning from supplied examples

User-supplied bid files are examples for studying layout and document architecture, not sources of facts for a new supplier or project. Distill reusable structure only: a simple inquiry response may center on quotation, authorization, qualification, declarations, point-by-point response, and evidence; goods/equipment bids may add bid and itemized price schedules, product descriptions, deviation tables, implementation, training, after-sales service, and supporting certificates. A complete contents page and numbered response headings should be drafted from the current procurement even when the user supplies no contents or supplier materials. Include a section only when the current procurement requires it or it is useful and supported. Do not copy sample project names, buyer/supplier details, contacts, dates, prices, signatures, licenses, experience, promises, or obsolete legal/qualification claims into a template or public Skill.

The numbering sequence above is a configurable house hierarchy. Do not describe it as legally mandatory or universal unless an applicable authoritative rule is supplied for the particular procurement.
