# REVAMP BRIEF — PORTFAFA V8 (execute using the terminal and file tools)

Project folder: /home/hatch/workspace/data-portfolio-site
Current live version: index.html (V7, cream/forest editorial per GEMINI_VISUAL_SPEC_2026-11-25.md)
Safety backup already made: index_v7_live_backup_20261207.html — do NOT touch it.

## Deliverable

Build the new design as a NEW file: index_v8_draft.html in the same folder.
Do NOT overwrite index.html. Do NOT touch demo.html, CNAME, images, PDFs, or any backup file.
Single self-contained HTML file, same as V7 (inline CSS/JS, Google Fonts allowed).

## Locked — preserve 100% from index.html (V7)

- Every text string, in BOTH languages (EN and ID toggle must keep working with the same strings)
- Every price and number exactly (Rp79.000, Rp119.000, Rp399.000, Rp719.000, USD rates, all package contents)
- Every link exactly (Fastwork, Freelancer, Projects.co.id, LinkedIn, mailto, PDF, demo.html)
- Every image asset and its meaning (Foto_Profil.jpg, Porto_*.jpg, V2_* before/after plates, og-image)
- All sections and their order: hero, walkthrough, services (#offers), work (#work),
  process (#process), pricing (#pricing, incl. IDR/USD panel toggle behaviour), FAQ, contact/footer
- Working features: EN|ID language toggle, dark mode toggle, before/after slider,
  walkthrough stepper, FAQ accordion, lightbox, scrollspy navbar
- No testimonials, no new contact form, no photo of a person in the hero (rules from V7 spec still apply)

## New design direction — V8 "Swiss Archive"

A clean break from V7's cream/forest editorial look:
- Light theme: paper white #FAFAF8 background, ink #141414 text, ONE accent: deep teal #0E5F56.
  Dark theme: #101211 background, #EDEDE6 text, accent lifts to #3EC6B4.
- Typography: "Space Grotesk" for display/headings, "Inter" for body, "JetBrains Mono" kept for
  labels/numbers/prices. Oversized hero headline (clamp 44–76px), tight leading, uppercase
  micro-labels with letter-spacing.
- Layout: strict 12-column Swiss grid feel, hairline rules (1px) instead of soft shadows,
  square corners (radius 0–4px), generous whitespace. Services and Work as a bento-style grid
  of bordered cells. Sticky top bar, slim, with the 5 menu items + EN|ID + dark toggle.
- Motion: keep it subtle and fast (150–250ms, cubic-bezier(.33,1,.68,1)); respect
  prefers-reduced-motion. Hover: accent underline sweep on links, cells lift max 2px.
- The before/after slider, stepper, accordion, lightbox must be restyled to match, fully working.
- Mobile-first responsive: bento collapses to one column, hero type scales down, tap targets ≥44px.

## After building

- Start a local static server on port 8078 serving this folder, and leave it running.
- Take screenshots of index_v8_draft.html with a headless browser if available
  (desktop 1440px and mobile 390px, light theme) into a new folder qc8/.
- Report: what you changed, file size, and any locked item you could NOT preserve and why.

Do not ask questions. Just execute and report.
