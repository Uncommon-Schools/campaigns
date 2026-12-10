# HANDOFF: Website Redesign Support Work

## Opening message for the next agent

Send this word for word as your first message, then wait for Anthony's go. Nothing else goes out before it, and no action is taken before his go.

> Hi Anthony. I have read the handoff and the instructions in full. Where things stand: Justin Salvador is out and Yvanna Saint-Fort is in on all four pages that carried him, with no comments. Next is Anneliese's testimonial document. It needs four fixes: the eleven video spots it misses added to their sites' tables, its wrong note that three regional home pages have no video corrected, its three lines that still name Justin changed to Yvanna, and a section at the top for the nine Monday pages. Say go and I show you the eleven rows as they will read, then build it.

Last updated: 2026-12-10 by the code agent on the Mac mini, at the end of the December 9 to 10 session, handed off at Anthony's request after confusing messages. Two failures to avoid: a fifteen-row table dumped into chat, and a whole-document fix shrunk to one day's pages. The next agent writes plainly (what was done, what is proposed, one decision), keeps the full scope Anthony named, and puts anything table-shaped in a document. Read `INSTRUCTIONS.md` section 3 in full first, then section 2 below, then decisions D-140 to D-145 and the last ten.

The week's deadline is Monday, December 14 at 9 AM, when nine pages go to the executive team, Julie and Brett: Homepage V2, Uncommon PreK, Uncommon Elementary Schools, Our Results, Student Experience (Julie's list) and Homepage V2, Enroll Now, About, Mission, Why Uncommon (Brett's list), all Batch 1, main site. Stakeholder review of those was due end of day December 10; Lindsey rewrites Friday and over the weekend. Anneliese asked Mary Ann on December 9 to approve the nine; her approval had not been seen.

---

## 1. Where things stand

Uncommon Schools is rebuilding uncommonschools.org and its five regional sites with the agency Spinutech. WordPress multisite, soft launch January to February 2027, live by end of March 2027. In the approved taxonomy the regional sites become folders of uncommonschools.org.

- **Copy.** Copywriting is Uncommon's; Spinutech populates the CMS (D-015). Lindsey's SOW: $30,000 fixed, up to 350 pages, completion January 28, 2027; the counter SOW, https://docs.google.com/document/d/10GsXJ7YMgGbHqSIZFCrV-gdEO37bx0KrfeHQpQUpP7I/edit, is unsigned. The code agent never resolves a comment or accepts a suggestion, and adds no comment explaining a copy change unless Anthony asks (December 10).
- **Content for the pages (video, quotes, testimonials, stories).** Maria Alcon-Heraux curates all of it (D-142). Her working list is Anneliese's document, section 2. The code agent's "Where Video Plays" doc (1vEd_8ofMsKCZfiUlfuSzXz_MKqnpCU4oSqVGVQHi8dc, Anthony's Drive) is superseded as her list but holds the 31 video spots with their page links and wording.
- **Data.** Mary Ann (December 8) is concerned that Batch 2 data points are still off; the check (D-140, section 3) found the master sheet covers only enrollment, race and staff. Its edits are pending Anthony's yes.
- **Design.** The Figma designs in Web Redesign (FINAL), by an agency, supersede Spinutech's wireframes (D-096; links in section 5). Block lists in `references/figma-design-block-lists.md`. Anthony's feedback on the two stats-block options went to Portia November 30 (D-106); reply awaited.
- **Spinutech's documents.** Inventory "USI Content Inventory Matrix", https://docs.google.com/spreadsheets/d/16SNhrRgH-tizjs79ddF0PHRP3s9zUhgYanbunpWg6Yo/edit (naming source of truth); "USI FAQ Recommendations", https://docs.google.com/document/d/1FSKaHsHzQm6k73q6CggQqSKnyv7lZNaBg-zL90xKtRc/edit; Mural board saved in `references/2026-12-03-spinutech-mural-template-page-mapping.md` (D-129).

---

## 2. Current task: fix Anneliese's testimonial document (D-142)

**The document.** "Testimonial and Story Needs: Website Copy Pages (Batch 1 and 2)", 1pm2NQBZmAGzo4UODY7fWzZi1-ROqcAFQZQd7eWUUxEM, owned by Anneliese, shared with Anthony December 9, no comments in it that day. One tab: an H1, three intro paragraphs, then an H2 and a six-column table per site (Main site 47 rows plus header, NYC 7, Newark 8, Rochester 8, Boston 9, Camden 9), then an H2 "Reviewed, nothing to fill". Columns: Page (linked to the page document), Where on page, Voice and format, What is needed, Status, Content link (to fill in). Cells 9 pt; header row fill rgb(0.0627, 0.2039, 0.7059), white text, `tableHeader` true; borders 0.75 pt grey (0.6); padding 3 pt; column widths 78 pt times five and 312 pt, fixed. Its scope note says it was built from Draft 1 copy and stakeholder notes, before Draft 2 and without the Figma designs; that is why it misses video spots.

**What Anthony agreed (December 9 and 10).** Switch Maria to this document (one list not contingent on video alone). Fix it as a whole, not just for Monday. Put the nine Monday pages first ("I would suggest having them be the first 9 on the list"). Flag the About NYC replacement due Friday (D-144). He has not yet seen any of the rows as they will read; show them first (rule 43), as a short list in chat if under about twelve lines, otherwise in the document itself and point him to it.

**The four fixes, in this order.**

1. **Eleven video spots missing from her table.** Compared on December 10: her 88 rows against the 31 spots in the Where Video Plays doc; 20 match, 11 are absent. Add each as a row in its site's table, same columns, Status "Placeholder. No video named." unless the Where Video Plays entry names one. The eleven, with the page document IDs:
   - Homepage, mission statement block, "Watch Video" (overlay copy options in the document), 1Mlm8p1cUsX4RMcqgxAoros28IG4Za0JCmjG0gm8g2sg
   - Uncommon PreK, A Day in Pre-K video card, 1k_d8cAHmafPGE4FvZuIKvpIOf_b8l8pZM7J4XdC6D9w
   - Uncommon Elementary Schools, A Day in Elementary School video card, 1T3n7rpsNJxun4aHsOsUKvxFulftnVoq9bAp-YaX4kEc
   - Uncommon Middle Schools, A Day in Middle School video card, 12KSRZwK1aftRuxUHubZTvWU82O4QHYjuhwYOCcIVKtU
   - Uncommon High Schools, A Day in High School video card, 15ZN01gkMMTOFuc84k9VnAwD14jb9rHAYToneymsK8VY
   - Our Results, College Persistence video (the document asks for "the video asset featured in this section"), 17YzanVn0TAXz54JiOzAYC9_1pI8Rs3W2R-_Y1LAdvDI
   - Careers, "Why Build Your Career at Uncommon?" video (her Careers row is only the page-level note), 1wWWvi7hyG1g_1Gc9ayYDvRwCcJO2n1ZFwZIMlGiF7y8
   - NYC regional home, A School Day in NYC video card, 16Ko2OlXwaov4mX11W5SL1I7dgM1pOK2Ekl-p4aB5xT4
   - North Star regional home, A School Day in Newark video card, 1_M-8ZD9VbD_y6RVKbiTQjiKy2NCSKks7j7jSZDuJ-ds
   - Rochester Prep regional home, A School Day in Rochester video card, 1ePdXsMQgGsOXD9845s6kzltn_9ZTiyDIeRJqg7vwDX0
   - Camden Academic Results, College Persistence video, 1jUn5c0DZCDOGuvR9V59aE-FOArRepy5uFaseFmF4RgE
   Her About row (Section 6, Student; quote) says "No photo or video noted"; the design shows a "Watch Video" card there (spot 7), so that Status line gets the video added rather than a new row.
2. **The wrong note.** The "Reviewed, nothing to fill" paragraph says "The NYC, Newark and Rochester home pages also have none." Remove that sentence once the three home-page rows are in.
3. **Three stale lines.** Working at Uncommon Section 5, About NYC Section 6, About Camden Section 6 still say "In copy: Justin Salvador". Change to "In copy: Yvanna Saint-Fort, Principal, Uncommon Schools Camden Prep (replaced Justin Salvador December 9). Video not yet supplied." About NYC adds "Placeholder; a New York City voice replaces her by Friday, December 12." About Camden's note that he led a school outside Camden comes out. The Homepage row gets the same new Status.
4. **The Monday section.** A new H2 "Priority for Monday, December 14" directly above "Main site", one sentence saying what it holds, then a table with the same six columns and styling holding, moved up (deleted from the Main site table): the Main site rows for Homepage (1 row plus the new mission-video row), Uncommon PreK (plus its new video row), Uncommon Elementary Schools (plus its new video row), About, Mission, Why Uncommon, Our Results (3 rows plus the new video row), Student Experience; and the About NYC Friday task as its own row. Enroll Now has no row. Courtney Clayton commented on the Homepage on December 9 at 6:43 PM, assigned to Anthony, that the Uncommon Stories spot is a carousel and needs multiple testimonials; ask Anthony whether that becomes a row.

**How.** Docs connection by index with a revision guard; re-read before every batch. Anthony has edited the file in Docs, so the Docs connection should write to it even though the Drive connection reports canEdit false; test with the first request and tell him at once if it refuses. Rows: `insertTableRow` below the site table's last row, `insertText` into each new cell bottom to top, `updateTextStyle` for the 9 pt size and the page link (blue, underline, url). The Monday table: `insertTable` above the Main site H2, fill, style with `updateTableCellStyle` and `updateTableColumnProperties`, then `deleteTableRow` on the moved rows, bottom to top. Read back and count rows. Show Anthony the finished document, not a chat dump.

**Then, in order.**

1. **Message to Maria and Rachel.** Anthony plans a group chat with Maria and Rachel (Rachel's role unknown; ask). The message says the document replaces the Where Video Plays doc sent earlier, points at the Monday section first, and asks Maria for video links in the last column and to confirm Yvanna's photo. Draft it after he has seen the fixed document.
2. **The About NYC replacement (D-144)** before Friday, December 12: a New York City quote and image. Maria or Mary Ann names the person; the code agent makes the copy change the same way as the swap (section 4) and shows it first.
3. **Yvanna's attribution.** Anthony gave "Principal, Uncommon Schools Camden Prep". The MediaValet record (D-141) names her school as Camden Prep Copewood Elementary. If the attribution should name the school, that is one edit in four documents, on his yes.
4. **The data edits (D-140)**, section 3.
5. Lindsey's content flags on the Batch 2 and Batch 3 templates (playbook section 6, D-136), then the Column P task (section 3c).

---

## 3. Queued: the data edits from the December 8 check (D-140)

The sheet "Uncommon By the Numbers, SY 2026-27", https://docs.google.com/spreadsheets/d/13K_l_8DEhk6QwIPI-ZuRzyZysgbMPob8P4GS0_p5fZo/edit (Rounded column), is the master for enrollment, race and staff figures. Figures that differ are changed in the draft text after Anthony approves the list, each with the comment "Updated to the SY 2026-27 By the Numbers sheet." (D-140; confirm the comment is still wanted after December 10). Resume by showing the NYC page again for his yes, then the other pages.

| Document | Where | Now | Change to |
|---|---|---|---|
| NYC Uncommon Schools Content Population, 16Ko2OlXwaov4mX11W5SL1I7dgM1pOK2Ekl-p4aB5xT4 | Draft 1, Hero paragraph | "serve more than 7,400 students" | "serve about 8,100 students" |
| same document | Draft 1, Regional Results stat and paragraph | "7,400+" and "More than 7,400 students" | "8,100" and "About 8,100 students" |
| Roxbury Prep Uncommon Schools Content Population, 1e4A_Ngc4OvGE6OImKLCNVRvA156BtIDbzdYL5oN5NDs | Draft 1, Hero paragraph | "serve 1,258 Boston students" | "serve about 1,300 Boston students" |
| same document | Draft 1, Regional Results stat and paragraph | "1,258" and "1,258 students were enrolled" | "1,300" and "about 1,300 students were enrolled" |
| Uncommon PreK Content Population, 1k_d8cAHmafPGE4FvZuIKvpIOf_b8l8pZM7J4XdC6D9w | Draft 1 and Draft 2, A Day in Pre-K, stat 1 | "269" | "250" |
| About (1-GgdjOT_-wl-WMICKZDyqjUiU5LaPyfZyKUYWqiTdio), Why Uncommon (19ksA7Lb_kCueZgWJh-5ft7JP0kYKzYhkhAVrfZzRfhY), Our Results (17YzanVn0TAXz54JiOzAYC9_1pI8Rs3W2R-_Y1LAdvDI) | Key Input box, the list "Source documents (added 11/23 ...)" | the line "Uncommon by the Numbers: https://docs.google.com/document/d/1rIDUYQNg_shLEqXfCYfMD-649dhggJRMZ1fXaFkdRc4/edit" | delete the line |

"About" replaces "more than" because the rounded figure is above the actual count. The two 1,258s in the Roxbury Prep document carry comments; change only the digits inside the commented range and flag any comment an edit would remove (D-145). The findings doc, 1wUTMBELvAshTvqd451FInSplcRDr3rCDU6GdggVW_Nk, is in Anthony's Drive; whether it goes to the team is undecided. The figure list and the December 8 text exports of all 104 documents are in `~/.claude/scratch/uncommon-b2/data/` (`docs.tsv`, `txt/<id>.txt`, `build2.py`).

## 3a. Section lists, Drive folders, map, images

Section lists are complete for Batches 1 to 3 (method `page-sections-playbook.md`; D-135, D-139; the map's Sections tab shows status). Lindsey's flags: eleven on six NYC Batch 2 templates answered December 5 (D-136); check all templates with comments before answering new ones. Drive folders (D-137, D-138): "Website Redesign: Batch 1 Page Documents" 1UpBU5xBNBx1530I-qyK0Ea7xEoDt-1kl (everyone at Uncommon Editor) and "Website Redesign: Batch 2 to 6 Page Documents" 1Vr5V46_umX-5ee4bJWSfRkWUWh2Af3nT (Commenter); Anthony owner. The live Homepage document is "Homepage Content Population B", 1Mlm8p1cUsX4RMcqgxAoros28IG4Za0JCmjG0gm8g2sg; its Draft 1 is struck through, Draft 2 is live. The master map, https://docs.google.com/spreadsheets/d/18fjYqpuM7aTuV_lmAX_QWcYSkGr5Ruq5avV0XFkUB8Q/edit (D-068): tabs "Pages- Batch 1 only" (sheetId 230390908), "Pages- Batch 2 & beyond" (sheetId 0), Sections (sheetId 353934234); Column P is Status; the hourly auto-update is dead. MediaValet (D-109 to D-128, D-133, D-134, D-141): a collection and portal per Batch 1 page, records in `image-selection/`; on December 9 Anthony's MediaValet agent put Yvanna Saint-Fort's photos in the Homepage portal and collection in Justin Salvador's place (D-141); the Working at Uncommon portal was not checked; Batch 2 pages have no images selected yet.

## 3c. Queued

Column P task (December 1): twenty Batch 2 documents hold Lindsey's copy; his answer on the seven barely started is awaited; then set "LM Draft 1" on the rows he names. Playbook edit implied by D-139, waits for his yes. Design Guidelines face rule (D-108): flag to Spinutech; Anthony imports deck pages into Slides himself (D-060), his copy lacks pages 2, 5 and 10. Decision numbering duplicates D-114 to D-124 and the retrofit study (D-099 to D-102) are his call. Round 2 note on the Schedule tab unanswered. Add Maria Alcon-Heraux to Reviewers Round 1 of Mission and Why Uncommon. The counter SOW's Batch 2 says forty pages. Alternate revenue streams (Anneliese, December 8): the phrase is in no page document.

---

## 4. How the December 9 swap was made (reuse for the About NYC replacement)

Docs connection, one document per turn, re-read for a fresh revision, `deleteContentRange` then `insertText` per line, bottom to top, read back (log row 2026-12-09). Read each document with comments first and list any whose anchored text the edit touches (D-145). A new comment can be posted through the Chrome window on port 9250 with `~/.claude/scratch/uncommon-b2/gdocs/comment_on.js` and deleted with `del_dup.js` (log rows 2026-12-09 and 2026-12-10); neither is wanted unless Anthony asks.

---

## 5. Repo and project reference

The brand voice document for Lindsey has its own record files in `brand-voice/`. `website-redesign-2026/` holds the record files, `page-sections-playbook.md`, `references/`, `image-selection/`, `deck/`, `wireframes/`, `meetings/transcripts/` and older folders. A page document is a Drive copy of the Academic Results (NYC) document, 1oBJ23YF5m5suF7LgeG_Xx28Sdam_duPkoTOQ9_SAUaE, edited box by box (D-091, D-095, D-104; `~/.claude/scratch/uncommon-b2/b3/gen_b3.py`); boxes: header table, Directions, Guidelines, Draft 1, Draft 2, Draft 3, Key Input from Stakeholders, Page Information.

**Anthony's orders for page work.** One page or page type at a time. Before any change, show the exact text as it will appear. Lindsey's copy and every comment stay untouched unless he has approved the exact edit. Every revision in full (rule 43); every message ends with who acts next (rule 44); name the page in the first line. Since December 8: one item per message; read an instruction by its purpose. Since December 10: what was done, then what is proposed, then the one decision; keep the scope he named; a long table belongs in a document, never in chat; when he says a message is unclear, rewrite it in plain words at once.

Links not in the repo: the approved taxonomy sheet https://docs.google.com/spreadsheets/d/1kiiq4kodCtIZz0qtf5FWfh1EMvxaTyIdgOhLHY3YN4s; the design status list https://docs.google.com/document/d/16actx1xI0p1jcXaU1429mW8FedFamyvHzi95lmvWYIg/edit; the Figma designs in "Web Redesign (FINAL)", created by an agency (D-096): homepage https://www.figma.com/proto/xhQNiNnxM80IK6gCfhqmV9/Web-Redesign--FINAL-?node-id=12208-5032&p=f&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=12208%3A5032&page-id=10588%3A621 and subpages https://www.figma.com/proto/xhQNiNnxM80IK6gCfhqmV9/Web-Redesign--FINAL-?node-id=12246-9818&p=f&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=12246%3A9818&page-id=12246%3A3375&show-proto-sidebar=1. 
**Machine notes.** Fetch and pull `main` before reading. Figma prototypes and the Mural board open only in the headless browser (`~/.claude/scratch/uncommon-b2/fig/`). Google Docs: read_doc saves the full JSON to a file, parse it with python3 -I; edits carry a revision guard; text inserted after a hyperlink inherits its style, so set color and underline explicitly. Text exports and comment replies go through the signed-in Chrome window on port 9250 (`~/.claude/scratch/uncommon-b2/gdocs/`: `export_all.js`, `exp1.js`, `open_window.js`, `reply.js`); scripts run from that folder. Google Drive: create_file converts HTML to a Google Doc. MediaValet tools in `~/.claude/scratch/uncommon-mv/`; the code agent's window is port 9240. Files cannot be attached in the chat (D-039). The auto-mode classifier refuses commits whose text characterizes a person; write record rows about decisions, not people.

**People.** Anthony Emezu, Creative Director. Anneliese Tint runs the project. Mary Ann Villanueva, Chief External Officer, decides. Courtney Clayton, Anthony's manager. Maria Alcon-Heraux curates video, quotes and testimonials. Lindsey Miller (he), the copywriter. Julie and Brett, the executive team. Michael Blake, Lucie Carlino and Hadley Stein comment on the page documents. Ken Herrera, data. Rachel, named for the group chat with Maria, role unknown. Spinutech: Portia Griffin (lead), Meghan McAtasney (UX), Mark Palmer (design), Julie Rooda (SEO).

**Key facts you must not get wrong.**

- Uncommon Schools is a network of charter schools. Never "public school" in anything we write (D-019).
- Live site: six domains on one WordPress multisite. Boston = roxburyprep, Newark = northstar, NYC = nyc, Camden = camdenprep, Rochester = rochesterprep, all .uncommonschools.org.
- Yvanna Saint-Fort's two approved quotes are in D-143 (short one on the story cards, long one on Working at Uncommon). 
- Deck brand rules: Libre Franklin only; blue #1034B3, yellow #FBAE40, panel fill #F2F4FA, borders #C9CED8; no em dashes. Website design rules are in the Design Guidelines deck; black never dark navy (D-057).
- Enrollment figures for anything external come from the By the Numbers SY 2026-27 sheet, rounded column (D-140): total 21,000; NYC 8,100 with Pre-K, 7,800 without; Newark 6,800; Rochester 3,200; Boston 1,300; Camden 1,600 with Pre-K; Pre-K 250; staff 2,900, teachers 1,900.

---

## 6. Session log

### December 8, 2026

The data check: 381 figures in all 104 page documents checked against the By the Numbers SY 2026-27 sheet, findings doc in Anthony's Drive, D-140. No page document changed.

### December 9 to 10, 2026

The Where Video Plays doc for Maria (31 video spots), superseded by Anneliese's testimonial document (D-142). The Justin Salvador to Yvanna Saint-Fort swap in four page documents (D-143 to D-145); seven explanatory comments posted, then deleted on Anthony's order. Anneliese's document compared with the 31 spots: eleven missing, one wrong note, three stale lines. Handed off before any change to her document.
