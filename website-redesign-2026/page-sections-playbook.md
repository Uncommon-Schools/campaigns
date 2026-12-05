# Page sections playbook

How a code agent gives a page document its section list when the page has no design, and how it answers Lindsey's content flags afterwards. Written 2026-12-03 from the session that did Batch 1 (D-129, D-130, D-131); regional-twin rule added 2026-12-04 (D-135). Anthony's rule: this is the method for every page document with no design.

## Starter message (Anthony pastes this to open a session)

> You are the code agent for the Uncommon Schools website redesign. Work only inside the folder Uncommon-Schools/campaigns/website-redesign-2026. Read campaigns/CLAUDE.md first and follow it exactly. Your task is the page sections playbook, page-sections-playbook.md in that folder, for Batch N. Your first message to me is the opening block at the top of HANDOFF.md, word for word, and you take no action before I say go.

The agent still runs the start-of-session steps in INSTRUCTIONS.md section 6 (fetch and pull, read the instructions, the handoff and the named decisions). Then it reads this file. Then it waits for go.

## 1. Which pages

The Copywriting Master Map, Pages tab, is the page list. A page needs this work when its document still carries the line "No wireframe for this page yet. The section list will be added when there is one." in the three draft boxes. The map's Sections tab lists every such page for Batches 1 to 3 with its status; add Batch 4 to 6 rows there when those batches are reached (a page with no design is one whose inventory row says Standard Content Page, or has no template).

Work in map order. Regional pages come in sets of five (one per region): decide the list once per page type, then check each region's document for anything that differs before editing it.

## 2. Sources, in this order

1. Spinutech's Mural board "Uncommon Schools Template & Page Mapping", read on 2026-12-03 and saved as `references/2026-12-03-spinutech-mural-template-page-mapping.md`. The live board is https://app.mural.co/t/bayshoresolutions5389/m/bayshoresolutions5389/1789497278977/0655035e853bd0f0de32075791e8018ee2bdbf36; it opens as a visitor in the headless browser (script `mural2.js` in the scratch folder `~/.claude/scratch/uncommon-b2/fig/` on the Mac mini, which has the browser library installed). Re-read the live board only if Spinutech says it changed. Never change anything on it.
2. Today's live page, if there is one (the document's Today's page row). The live sites refuse direct requests from the Mac mini; the fetch tool reads them.
3. The inventory's description of the page: the Meta Description cell of the page's row in the USI Content Inventory Matrix (one tab per site). Spinutech's SEO team wrote these and they say in one sentence what the page is for.
4. Anneliese's stakeholder input, already copied into the document's Key Input from Stakeholders box; the source is her "Website Relaunch: Content Development" document.
5. The ten Figma designs, block by block: `references/figma-design-block-lists.md`.

## 3. Building the list

**When the board has a column for the page.** The top card of the column (blue, sometimes pink or magenta) is the page. The yellow cards below it are the sections, in the board's order and the board's words; do not rename them. An orange card ("Noted from USI", a request from Uncommon's side) becomes a section when the team's input for the page asks for the same thing; say so in one line. Teal cards (SEO requirements such as "H1: ..." and "Breadcrumbs"), purple notes, and pink, salmon or magenta cards (not in the board's colour key; they read as open questions) are not sections and are left out. A yellow FAQs card stays a numbered section; the FAQ copy itself goes under the FAQs line at the bottom of the box, where Lindsey already writes it.

**When the board has no column.** Build the list from sources 2 to 5. Every page opens with "Hero/Intro" (every board column does) and ends on the call to action the team's input requires (Enroll Now for family pages, Apply Now for careers pages). Between them, one section per thing the page has to do, named in plain words or in the board's module names (its Reusable Module Library column: Intro/Text, Image + Text Feature, Story/Testimonial, Results/Stats, Accordion/FAQ, Steps/Process, Card Grid, CTA and so on). Five to eight sections. Each section must trace to a source; one line of reasoning per section, quoting the source where it helps. A section with no source is not proposed.

Batch 1 lists, for reference: Mission (analysis): Hero/Intro; Our Mission; What We Believe; Our Story; Results/Stats; Story/Testimonial; CTA. Why Uncommon (analysis): Hero/Intro; What Makes Uncommon Different; Our Approach by Grade; Serving Students with Disabilities; Our Impact; Story/Testimonial; CTA. The board-column lists are in the log rows of 2026-12-03.

## 4. Showing Anthony

One page, or one regional page type, per message. The message holds exactly this and nothing else:

1. First line names the page and says where the list comes from (the board column, or analysis).
2. "In each of the three draft boxes, replacing the line ..." followed by the numbered lines as they will appear ("1 Hero/Intro:" and so on, one per line).
3. The new Wireframe row text, and, where the document has a What is on this page row (Batch 1 and 3 documents do; Batch 2 documents do not), that row's new text.
4. For an analysis list, one line of reasoning per section, numbered.
5. At most one judgment call, stated in one line (for example an orange card kept, pink cards left out).
6. The closing line: who acts next.

Regional twins of an approved page type: prepare the whole region in one message, each list in full with its Wireframe row text and any difference marked; one yes covers the region (D-135).

Nothing goes into a document before his yes. Do not describe other cards on the board, do not list what was excluded beyond the one judgment line, do not use labels of your own for design blocks (name the page design and describe the block in plain words: "a photo on one side and a headline, a paragraph and three bullets on the other").

## 5. Editing the document

1. Read the document fresh (the Docs connection saves the full JSON to a file; read one or two documents per turn, since several reads in one turn can land in the same saved file; check the documentId in each file).
2. Find the three draft-box lines "No wireframe for this page yet. The section list will be added when there is one." and the Wireframe row (Batch 1 and 3: "None yet. The inventory matrix names the template Standard Content Page, and none of Spinutech's ten wireframes is one."; Batch 2: the same no-wireframe sentence as the boxes) and the What is on this page row if present ("No wireframe yet, so the sections of this page are not known.").
3. Edit bottom-up in one batch so earlier indices stay valid: for each target, delete the text (not its paragraph mark), insert the new text at the same index, and for the section lines set bold on and italic off over the inserted range. The section lines are one paragraph each, joined by newlines. Send the edit with the document's revision id as the guard; if it is refused, re-read and rebuild (someone else edited; on 2026-12-03 it was a date cell).
4. Wireframe row wording. Board column: `None yet. The sections come from Spinutech's Mural board "Uncommon Schools Template & Page Mapping", the <Page> column under Main Site.` Analysis: `None yet. The Mural board has no <Page> column. The sections were built from <the sources used>.` What is on this page row: `<N> sections, listed in the draft boxes, from Spinutech's Mural board.` or `<N> sections, listed in the draft boxes.`
5. Read the document back and check the three boxes and the rows. Lindsey's copy and every comment stay untouched; the section lines go above his FAQ answers when he has already written them.
6. Log the document (section 7) before the next message.

## 6. Lindsey's content flags

After sections go in, Lindsey writes to them and leaves a comment reading "Content flag: Intended component and copy requirements need confirmation." (sometimes with a specific question) on sections he cannot picture. The task, set by Anthony on 2026-12-03 (D-130): one recommended component per flagged section, from the ten existing Figma designs.

1. Read the document with comments included. Each comment carries the quoted word; match it to the section line it sits on (he flags the sections he left empty, which confirms the match).
2. For each flag choose one block from `references/figma-design-block-lists.md` that carries that kind of content. One recommendation, never options (rule 8).
3. Show Anthony one document per message, each entry in this form, which he pastes as the reply himself (the code agent never posts or replies to comments):

   Section N, Name
   Component: on the <Page> page design, the <section as a reader sees it> (what it holds, in plain words).
   Why: one sentence tying it to the page's content or the team's input.

4. After his approval, record the document in the log and the Flags answered date in the Sections tab.

Since December 5 the code agent posts the replies itself through the signed-in Google Chrome window on the Mac mini (D-136); each reply is the Section line and the Component line, no Why. Show the entries to Anthony in full before posting. Tools: `~/.claude/scratch/uncommon-b2/gdocs/` (`open_window.js`, `reply.js`, `edit_reply.js`, `replies_state.js`). Check the document later to confirm his replies landed.

## 7. Records

- `log.md`: one row per document when its sections go in (what replaced what, the source, the edit method, read back) and one row per document when its flags are answered.
- `decisions.md`: only when Anthony decides something new (a rule, a change of method). The method itself is D-129 and D-130; this file is D-131.
- The map's Sections tab: Source, Sections added, Flags answered, Notes, filled as each page is done.
- `HANDOFF.md` at session end, as the instructions require.
- Commit and push the record files the moment they change; pull first, because other agents work in the same folder.

## 8. What went wrong on 2026-12-03, so it is not repeated

- A message that mixed the section list with other cards from the board was called confusing; the fix is section 4 above.
- Design blocks named by the agent's own labels meant nothing to Anthony; name the page design and describe the block.
- A judgment call left to Anthony as raw data instead of being made and stated in one line.
- The History list for Batch 2 was shown before Anthony had said Batch 2 was next; "next" after a task means the next part of that task, and when the task is finished, say so and ask.
