# Toolbox Meeting Design Rules

Every presentation in this repository MUST feel uniquely crafted for its own topic: never a cloned template with swapped text, and never generic AI slop.

## Core Rule: Every Deck Must Differ in Design, Structure, and Content

Before creating a new toolbox talk, inspect the existing topic folders so the new deck clearly differs from every previous deck across **all four dimensions**:

1. **Color Palette**
   - Pick a fresh, topic-appropriate palette limited to 2-3 core colors plus 1 accent color (neutrals excluded).
   - Do **not** reuse the same background + ink + accent combination from another deck.
   - Match illustrations, dividers, cards, and hyperlink colors seamlessly to the new palette.
   - Vary dark vs. light pacing (dark opener + light closer, dark middle section, all-light layout, or high-contrast accent slides).

2. **Typography**
   - Vary font pairings, weight hierarchy, casing, and scale to match the mood of the topic.
   - Avoid mechanical ALL-CAPS with wide letter-spacing and avoid bolding every key word.
   - Verify rendered line wrapping in LibreOffice PDF export so text never clips or collides.

3. **Slide Layouting & Rhythm**
   - Do **not** repeat the same fixed slide sequence across decks (for example: left-text/right-hero -> left-image/right-bars -> left-desk/right-list -> centered checkbox box -> 4 vertical columns -> dark closing).
   - Choose layouts that naturally serve each concept, and avoid nested bordered boxes or decorative colored left stripes with no state meaning.
   - Slide count may adapt naturally to the topic (typically 5-8 slides for a 5-minute talk).

4. **Content Framing & Humanized Copy (Anti-Slop Rules)**
   - Tailor the narrative arc, headings, examples, and closing takeaway specifically to the topic. Avoid recycling boilerplate lines across decks.
   - **No em dashes (`—`) or double hyphens (`--`)** anywhere in slide copy or speaker notes. Use periods, commas, colons, or parentheses.
   - **Write plainly and directly.** Avoid AI buzzwords (*unlock, elevate, empower, seamless, game-changer, cutting-edge*), negative parallelism (*"It is not X, it is Y"*), aphorism formulas, teaser reveals, faux-intimate openers (*"We've all been there"*), dramatic mic-drop lines, and scare quotes on ordinary terms.
   - **Use natural sentence case** for list items, bullet points, kickers, and card descriptions.
   - **Avoid decorative clutter:** no eyebrow pill badges above the title, no random emoji in headings, no decorative arrows (`→` / `↗`) on every link or button, no fake status dots, and no flat placeholder illustrations unrelated to the topic.
   - **Verify WCAG AA contrast** on every text/background pairing (4.5:1 for normal text, 3:1 for large text 18px+). Do not guess contrast by eye.
   - **Verify every number and citation.** Use only real peer-reviewed sources with clickable DOI links (inline on relevant slides and listed on the references/closing slide), include honest study caveats where relevant, and never invent stats or anecdotes.
   - Include a matching `speaker-notes.md` and PDF export for every deck.

## Existing Deck Identities (For Reference, Do Not Clone)

| Topic | Palette Mood | Opener / Closer | Dominant Layout Style |
| --- | --- | --- | --- |
| **Decision Fatigue** | Warm cream `#F2EEE3`, charcoal `#1B222B`, terracotta `#B33E20` | Light / Dark | Editorial serif, scale + battery meter, centered checklist, 4 vertical columns |
| **Perfectionism vs Done** | Warm cream `#F2EEE3`, charcoal `#1B222B`, terracotta `#B33E20` | Light / Dark | Editorial serif, value bars, desk loop list, centered checklist, 4 vertical columns |
| **Default Mode** | Cool mist `#EEF3F1`, forest pine `#162C28`, sage teal `#2F6F62`, deep amber `#8A530D` (bright `#E3A23B` on dark only) | Dark / Light | Modern sans (`Liberation Sans`) + `Bitstream Charter` pull quote/stats, split comparison cards, open detour cycle, open 2x2 signals with `~1 in 5` hero stat, open 2x2 habit rows with `+60%` hero stat, sunlit closer |
| **Ask the Goal Behind the Request** | Warm-cool paper `#F7F8FA`, deep indigo `#1B2440`, cobalt `#244B8E`, berry `#9E2A4B` (`#F9CBD6` / `#F2B8C6` on dark only) | Cobalt opener / Dark middle (Slide 4) / Light closer | 7 slides, `Bitstream Charter` serif display + `Liberation Sans` dialogue/body, chat thread comparison, geometric iceberg diagram, indigo fixation slide, open 3-question matrix, Ask vs. Ship split, vertical numbered bibliography |
| **Handoff With Context** | Warm ivory-stone `#FAF9F6`, deep espresso-olive `#1F241D`, deep plum `#5B2A55`, deep teal-veridian `#0D6B68` (`#88DCD8` / `#B4EAE7` on dark only) | Split ivory/plum opener / Dark plum middle (Slide 4) / Light sources + dark espresso footer band | 6 slides, `Liberation Serif` display + `Liberation Sans` body + `Liberation Mono` ticket fields, stacked horizontal ticket anatomy, 3-hop context leak diagram, native vector before/after bars, 4-line template workbench |
