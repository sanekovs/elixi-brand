---
name: elixi-brand
description: Create or adapt Elixi-branded presentations in Claude Canvas or Miro, websites, documents, PDF guides, photographs, LinkedIn profiles and Instagram posts. Use when someone asks for an Elixi deliverable, brand styling or a review against Elixi guidelines.
---

# Create with Elixi

Infer the audience, intended action, language, format and destination from the brief. Use the supplied copy and product facts. For a personal profile ask for the person's bio when missing. Work in the requested editor when connected. If access is missing, create a portable editable source and identify the remaining import step.

Read brand/context.md for positioning and brand/identity.md for identity. Take exact colours from tokens/tokens.json and logo artwork from assets/logo. Use Saans Regular when licensed and available. Use the guide’s Inter Tight fallback when Saans is unavailable, then the system sans-serif. Disclose the substitution. Keep one primary visual family per layout. Read the status line of each guide section. Voice guidance is provisional; match supplied writing and retain its meaning. Illustrative health scenarios must be recognisable as examples. Never invent clinical results, partner names or personal credentials.

Select the format below. Inspect the closest image in assets/img and the relevant entry in src/compositions.json before composing. Use the bundled still images directly. The full guide and manifest also describe motion assets which are outside this still-image package.

- **Claude Canvas / Artifacts presentation.** Build an editable HTML slide artifact with one section per slide, 16:9 presentation mode, keyboard navigation and printable page breaks. Use the title, text-with-photo and table compositions. Draft the narrative from the audience's question. Preview the densest slide and verify first/last navigation.
- **Miro presentation.** Create ordered, named 16:9 frames in the requested board using its available editing tools. Place headings, body and tables as editable objects and images as separate layers. Set the presentation order if supported. Inspect a frame at presentation zoom. If direct board editing is unavailable, deliver the deck source with frame titles, text, images and coordinates for import.
- **Website.** Use tokens/tokens.css and assets/img/web references. Build a responsive page around one primary action. Use source images at their native aspect ratio where practical, declare meaningful alt text and test navigation and the CTA at phone and desktop widths.
- **Editable document.** Create a DOCX or native document with real heading styles, lists, links and tables. Use a generous outer margin and a single logical reading order. Give dense tables their own space and repeat header rows across pages.
- **PDF guide.** Start with an editable document, short cover, purpose, actionable sections and a final checklist if appropriate. Export an actual PDF with selectable text. Inspect every page for clipped text, broken tables and headings stranded at the foot. Return the PDF and editable source.
- **Photograph.** Read brand/prompts.md. Choose a reference in assets/img/people, xray or abstract to match the brief. Specify subject, action, light, backdrop and crop. Generate a clean image in the requested ratio. Preserve identity for supplied portraits. Return the image; if no image tool is available, supply a labelled production prompt and reference.
- **Instagram.** Decide whether the request is for a clean photograph or a designed post. For the latter use the Instagram composition at 1080 × 1350, keep the subject clear of headline and logo, and inspect at feed size. Deliver the image and any requested caption separately.
- **LinkedIn profile.** Use assets/img/compositions/linkedin-cover-* for cover references. Leave the lower-left avatar area clear. For a personal profile use the person's verified role, achievements and first-person voice. Deliver headline and About as editable copy plus the cover image. Keep text outside the image editable whenever possible.

Before delivery inspect the rendered output, compare it with the selected reference and fix the largest mismatch. Verify the logo contrast, cyan accent, hierarchy, legibility and real download or editor link. Distinguish a finished output from a mockup.
