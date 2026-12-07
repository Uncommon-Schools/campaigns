# HANDOFF: Website Redesign Support Work

## Opening message for the next agent

Send this word for word as your first message, then wait for Anthony's go. Nothing else goes out before it, and no action is taken before his go.

> Hi Anthony. I have read the handoff and the instructions in full. The first job is to finish the Drive folder split the last session got wrong: two plain folders and nothing else. "Website Redesign: Batch 1 Page Documents" holds the 16 Batch 1 documents directly, Uncommon org as Editor. A second folder holds the 88 Batch 2 and Batch 3 documents directly, no subfolders, Uncommon org as Commenter; Lindsey, Mary Ann, Anneliese and Courtney are Editors on both; the old folder and the empty subfolders go to the trash. Say go and I do it, or give the second folder its name first.

Last updated: 2026-12-07 by the code agent on the Mac mini, handing off mid-task after misreading the Drive folder split (section 2, first). Read `INSTRUCTIONS.md` section 3 in full first, then section 2 below, then `page-sections-playbook.md`, then the decisions this file names and the last ten.

Where things stand on December 4: Lindsey Miller is the copywriter, writing Batch 1 and Batch 2; the counter SOW is unsigned; the Design Guidelines deck is 16 pages in the repo, three still to be imported into Slides by Anthony; all one hundred and four page documents (Batch 1 to 3, plus the live Homepage document B) are in the shared Drive folder in batch subfolders; every Batch 1 and Batch 2 template has a section list (fifty templates in all); fourteen MediaValet portals exist, one per Batch 1 page except Student Experience, whose portal is being built, all with no access key; Spinutech has Anthony's data visualization feedback and is building the homepage without the stats block; the map's hourly auto-update is dead.

---

## 1. Where things stand

Uncommon Schools is rebuilding uncommonschools.org and its five regional sites with the agency Spinutech. WordPress multisite, soft launch January to February 2027, live by end of March 2027. In the approved taxonomy the regional sites become folders of uncommonschools.org.

- **Copy.** Copywriting is Uncommon's; Spinutech populates the CMS (D-015). Lindsey's SOW of November 2: $30,000 fixed, up to 350 pages, completion January 28, 2027. The counter SOW, https://docs.google.com/document/d/10GsXJ7YMgGbHqSIZFCrV-gdEO37bx0KrfeHQpQUpP7I/edit, is Uncommon's answer; unsigned. The code agent never replies to, resolves or adds a comment, and never accepts a suggestion; Anthony pastes replies himself.
- **SEO.** Spinutech's (Portia, November 10): Julie Rooda built the inventory's keywords and metadata.
- **Design.** Spinutech's wireframes (`wireframes/`) are superseded by the Figma designs in the file Web Redesign (FINAL), created by an agency, not by Anthony (D-096; links in section 4). Their block lists are in `references/figma-design-block-lists.md`.
- **Data visualizations.** Spinutech sent two options for the stats block; Anthony's feedback went to Portia on November 30 (D-106, text in `log.md`). Their reply is awaited.
- **Spinutech's inventory.** "USI Content Inventory Matrix", https://docs.google.com/spreadsheets/d/16SNhrRgH-tizjs79ddF0PHRP3s9zUhgYanbunpWg6Yo/edit, the naming source of truth for pages. One tab per site (MainSite, NYC, NewarkNorthStar, RochesterPrep, BostonRoxburyPrep, CamdenPrep); a page whose Page Template is Standard Content Page has no design; its Meta Description is Spinutech's one-sentence description of the page.
- **Spinutech's FAQ document.** "USI FAQ Recommendations", https://docs.google.com/document/d/1FSKaHsHzQm6k73q6CggQqSKnyv7lZNaBg-zL90xKtRc/edit.
- **Spinutech's Mural board** "Uncommon Schools Template & Page Mapping", read and saved in `references/2026-12-03-spinutech-mural-template-page-mapping.md`: one column per page, the top card the page and the yellow cards below it the sections (D-129).

---

## 2. Current task, first: the Drive folder split, done wrong on December 7 and to be redone

**What Anthony asked (December 7, his words):** "split the batch templates into two folders instead of one. Batch 1 will have its own folder with the share settings left with uncommon org as editor. The second folder will hold all other batches and, the uncommon org needs to be set to commenter (the project team plus lindsey remain editors)". Two plain folders. Nothing else.

**Where the last session went wrong.** It kept the December 4 structure (one folder with Batch 1, Batch 2 and Batch 3 subfolders) and bolted the request onto it: it created the Batch 1 folder, moved the Batch 1 *subfolder* into it, and left the old folder standing with Batch 2 and Batch 3 subfolders inside, then reported it as done with one link. Anthony: "I never asked you to [keep] batch two and batch 3 folders... I also never said to keep the original folder." The lesson: when Anthony describes an end state, build that end state; do not preserve an earlier structure he did not mention. Ask one question if the old structure seems to conflict; do not decide to keep it.

**State right now.** Folder "Website Redesign: Batch 1 Page Documents" 1UpBU5xBNBx1530I-qyK0Ea7xEoDt-1kl exists in Anthony's My Drive, shared correctly (Uncommon org Editor; Lindsey, Mary Ann, Anneliese, Courtney Editors; sharing done with notify off, D-137) and contains the subfolder "Batch 1" 1mHXxTupHOeETOsz2kD2tODWeGXq0-ZJf with the 16 Batch 1 documents. The old folder "Website Redesign: Page Documents" 11W9AEx3T9GKpg4hQnfJCdREqLZnu5Er6 has Uncommon org set to Commenter and the four Editors, and contains subfolders "Batch 2" 1wFHARLjAhIabie783mJONHn974h__5ms (55 documents) and "Batch 3" 1ukDPqAhsunV7WoPKMju6Cxn7RRZwT7zY (33).

**What to do, on his go.** (1) Move the 16 documents out of the Batch 1 subfolder directly into the Batch 1 folder, then trash the empty subfolder. (2) Make a new second folder (name: Anthony's call; the last session proposed "Website Redesign: Batch 2 and Later Page Documents"), share it in Drive's share dialog in the signed-in Chrome window with the four Editors, notify off, and Uncommon Schools as Commenter, then move the 88 Batch 2 and Batch 3 documents directly into it, then trash the empty Batch 2 and Batch 3 subfolders and the old folder. (3) Read permissions back on both folders and on one document in each; the map's links do not change. Every later batch goes straight into the second folder. Moves: the Drive connection's update_file with parentId. Sharing: the scripts in `~/.claude/scratch/uncommon-b2/gdocs/` (`drive_share_dialog.js <folderId>` opens the dialog; `share_add.js <emails>`; `share_send.js` unticks Notify and shares; `share_confirm.js` for the outside-address warning; `share_linkrole2.js Commenter` sets the organization role after General access is switched to Uncommon Schools in the dialog). The Chrome window is on port 9250, signed in as Anthony; `open_window.js` reopens it if it is gone.

## 2a. Section lists for the templates with no design (D-129, D-131, D-135)

The method is `page-sections-playbook.md`; follow it as written. The map's Sections tab lists every page with no design for Batches 1 to 3 with its status.

**Batch 2, complete (December 4).** All thirty-five regional templates with no design carry section lists, and the other twenty Batch 2 templates (regional home, About, Academic Results and Enrollment in each region) were opened the same evening on Anthony's "check": every one already carries its list from its Figma design and a Wireframe row naming the design, so all fifty-five Batch 2 templates have section lists. NYC's seven were proposed and approved one page per message; Newark, Rochester, Boston and Camden were each done in one message and one yes (D-135). The lists, per page type: History (5: Hero/Intro; Where We Began; How We Grew; Our Schools Today; Enroll Now CTA), Leadership (6, from the board's Our People column: Hero/Intro; Regional Leadership; School Leaders; Board of Trustees; Board Meeting Dates and Resources; Apply Now CTA), Explore Our Schools (7), Schedule a Tour (5, or 6 with Take a Virtual Tour in Boston and Camden, which have live tour pages), What to Expect (8), How to Enroll (8, from the board's Enroll column), Enroll Now (the board's Enroll column word for word, 7). Every list, source, Wireframe row text and judgment call is in the `log.md` rows of 2026-12-04. Flagged for Lindsey, not the sections: Newark's Enroll page says no in-person tours today; no Camden Prep page states Camden's founding facts; Camden enrolls through the city's One Camden match.

**Lindsey's flags on Batch 2 (December 5).** All thirty-five Batch 2 templates were read with comments: eleven content flags, all in six NYC templates (History 2, Leadership 2, Explore Our Schools 1, Schedule a Tour 2, What to Expect 3, Enroll Now 1); the other four regions and NYC How to Enroll had no comments. Each flag now has one reply from Anthony's account, posted by the code agent through the signed-in Google Chrome window (D-136): Section line and Component line, no Why. Lindsey's "Content note" on Leadership section 2 (roster and bios) is for Uncommon and stays open. New flags will appear as he writes the other regions; check all thirty-five with comments before answering.

**Next.** Batch 3's thirty-three main-site templates with no design, in map order from the Sections tab (College & Career Readiness first), one page type per message since each list is new; Batch 3 templates have a What is on this page row to rewrite as well. And Lindsey's content flags on the Batch 2 templates as he leaves them, one document per message (playbook section 6).

After each page's sections go in, Lindsey writes and leaves "Content flag" comments on sections he cannot picture; each gets one component recommendation from the Figma designs, in the Component and Why form, which Anthony pastes as the reply (D-130, playbook section 6).

**Batch 1, complete.** All fifteen documents carry section lists: ten from the Figma designs (November 24), five from this work (Student Experience, Working at Uncommon and Enroll Now from the board's columns; Mission and Why Uncommon by analysis; lists in `log.md`, 2026-12-03). Lindsey's fourteen content flags in those five all have Anthony's replies; he resolved the first ten.

**The Drive folders.** See section 2, first. The live Homepage document is "Homepage Content Population B", 1Mlm8p1cUsX4RMcqgxAoros28IG4Za0JCmjG0gm8g2sg, which the map's Homepage V2 row links to.

**The master map.** "Website Redesign: Copywriting Master Map", https://docs.google.com/spreadsheets/d/18fjYqpuM7aTuV_lmAX_QWcYSkGr5Ruq5avV0XFkUB8Q/edit (D-068). Since December 4 the page list is two tabs, "Pages- Batch 1 only" (sheetId 230390908, which still holds every row, in the old order) and "Pages- Batch 2 & beyond" (sheetId 0); the Sections tab (sheetId 353934234) has one row per page with no design for Batches 1 to 3 (Source, Sections added, Flags answered, Notes; Map row refers to the Batch 1 tab). Column P is the Status column. Reviewers are filled for Batch 1 only. The hourly auto-update is dead (reported November 20, no decision).

## 2b. The MediaValet image work (D-109 to D-128, D-133, D-134)

Side agents on December 2 to 4 built a MediaValet collection and a portal for every Batch 1 page (Student Experience's portal was being built last); portals carry no access key. Records: `image-selection/GUIDE.md`, `STATUS.md`, one catalog per page, D-109 to D-128. The portals are what stakeholders get for feedback; each template links to its portal under "Link(s) to images/media" (not checked by the code agent). Anthony prunes inside the portals.

## 2c. Queued

- **Column P task (December 1).** Twenty Batch 2 documents hold Lindsey's copy; his answer on the seven barely started is awaited; then set "LM Draft 1" on the rows he names.
- **Design Guidelines face rule (D-108).** Add to the deck a rule that no headline sits over a person's face, and flag it to Spinutech; Anthony imports deck pages into Slides himself (D-060). Deck: `deck/homepage-design-guidelines/Homepage Design Guidelines.pptx`, 16 pages; his Slides copy lacks pages 2, 5 and 10. Black, never dark navy (D-057).
- **The design retrofit study, lean form (D-099 to D-102).** A lean Google Doc for the project team: every page with no design, the design template to use, and why, in one to three sentences, no block or node numbers. The section lists now going into the documents come from the board and analysis, not from this study; whether the study is still wanted is Anthony's call. The November 29 reading is at `~/.claude/scratch/uncommon-study/build_study.py`; the rejected document 1J2VkLqRH-BFFtqQUCBzrMqeAq_jbA-Sy71naA_iZbxY is shared with no one.
- **Decision numbering.** D-114, D-115, D-116, D-118, D-121, D-123 and D-124 appear twice among the image agents' entries (parallel sessions, December 3); left as they are since the catalogs cite them. Cleaning up is Anthony's call.
- **Other open items.** Round 2 note on the Schedule tab unanswered. Lindsey as owner of the documents. Add Maria Alcon-Heraux to the Reviewers Round 1 cell of Mission and Why Uncommon. The counter SOW's Batch 2 says forty pages.

---

## 3. What Spinutech has told us

Decisions D-012 to D-018 in decisions.md. Timeline in `references/`; transcripts in `meetings/transcripts/`; open either only when the task needs it.

---

## 4. Repo and project reference

The brand voice document for Lindsey has its own record files in `brand-voice/`; that agent writes to none of these three files.

`website-redesign-2026/` contains: the record files; `page-sections-playbook.md` (the section-list and content-flag method, starter message at its top); `references/` (Mural board reading, Figma block lists, Spinutech timeline, screenshots); `image-selection/` (the image agents' guide, status and catalogs); `deck/`; `wireframes/`; `page-decision-data/`; `meetings/transcripts/`; `content-population-v2/`; `00-overview/` to `03-full-redesign/`; `assets/Uncommon Presentation Template.pptx`; `content-population-document-proposal.md` (superseded, D-044).

**How a page document is built (D-091, D-095, D-104).** A Drive copy of the Academic Results (NYC) document, 1oBJ23YF5m5suF7LgeG_Xx28Sdam_duPkoTOQ9_SAUaE, made inside the batch folder, edited box by box (`~/.claude/scratch/uncommon-b2/b3/gen_b3.py`), its name in the map's Page column made the link. Name "<Page> Content Population: Website Redesign"; heading "USI Website Relaunch : <Page>"; Directions and Guidelines word for word; section lines from the design or the playbook; Key Input from Stakeholders from Anneliese's "Website Relaunch: Content Development", https://docs.google.com/document/d/1IumxHkki5R7AYPQHIW2ZEWOgIWRgF-EUl-3WZmTm7hA/edit; Page Information with live links. The benchmark is the Homepage document, Anneliese's rebuild (November 20).

**Anthony's orders for page work.** One page or page type at a time. Before any change, show the exact text as it will appear, one thing per line. Lindsey's copy and every comment stay untouched. List requirements back before a draft with more than one. Documents for the team are lean. Every revision in full (rule 43). Every message ends with who acts next (rule 44). Name the page in the first line; name Figma blocks by their page design and describe them in plain words, never by an agent's label (December 3).

Links not in the repo: the approved taxonomy sheet https://docs.google.com/spreadsheets/d/1kiiq4kodCtIZz0qtf5FWfh1EMvxaTyIdgOhLHY3YN4s (its Navigation Strategy tab holds the menu plan); the Batch 1 and Batch 2 design status list, https://docs.google.com/document/d/16actx1xI0p1jcXaU1429mW8FedFamyvHzi95lmvWYIg/edit; wireframe prototypes, batch 1 https://www.figma.com/proto/wVE9tgqrt8bisnFXd7SHdJ/Uncommon-Schools-Wireframes?node-id=61-2946&page-id=1%3A4038 and batch 2 https://www.figma.com/proto/wVE9tgqrt8bisnFXd7SHdJ/Uncommon-Schools-Wireframes?node-id=474-15170&page-id=474%3A4241; Anthony's design file https://www.figma.com/design/1Jq9rEkeqsJ3YolJZBM16n (page "Page 2", frame "Homepage / Desktop 1440 ALT 3", node 249:583; his data visualization references, node 290-1492). The Figma designs in "Web Redesign (FINAL)", created by an agency, not by Anthony (D-096; never "your design"): the homepage https://www.figma.com/proto/xhQNiNnxM80IK6gCfhqmV9/Web-Redesign--FINAL-?node-id=12208-5032&p=f&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=12208%3A5032&page-id=10588%3A621; the subpage designs https://www.figma.com/proto/xhQNiNnxM80IK6gCfhqmV9/Web-Redesign--FINAL-?node-id=12246-9818&p=f&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=12246%3A9818&page-id=12246%3A3375&show-proto-sidebar=1; Spinutech's tile-style stats option, node 12532-1956.

**Machine notes.** Fetch and pull `main` before reading; other agents commit to the same folder. The Figma connection opens none of the Figma files; the prototype links and the Mural board open in the headless browser: Playwright is installed at `~/.claude/scratch/uncommon-b2/fig/` with Chromium 1248 as executablePath (`cap.js` for prototypes, `mural2.js` for the board, `pubcheck.js` to open a portal link with no sign-in). The live Uncommon sites refuse direct requests from this machine; the fetch tool reads them. Google Docs: read_doc saves the full JSON to a file; several reads in one turn can land in the same saved file, so read one or two per turn and check the documentId; edits carry a revision guard; it cannot post a comment or reply. Google Drive: update_file with parentId moves; share_file takes one email or anyone-with-link only, it cannot change the organization permission; create_file makes folders. Google Sheets: the range parser refused single cells on the page tab on December 4 after the tabs were renamed; quoted tab names work. MediaValet: the image agents' tools are in `~/.claude/scratch/uncommon-mv/` (GUIDE.md section 5); each agent has its own Chrome for Testing window on its own port (9223 to 9237); the code agent's window is port 9240, profile `portal-access`, signed in with the admin account; `pa_one.js` switches a portal's access key off and publishes, `pa_desc.js` clears its description and publishes. Google Docs comments: the connections cannot post or reply; the code agent replies through a Google Chrome window on port 9250 (tools in `~/.claude/scratch/uncommon-b2/gdocs/`: `open_window.js` opens it at the Google sign-in page, Anthony signs in there, `reply.js` posts a reply under a comment matched by its text, `edit_reply.js` edits a posted reply, `replies_state.js` lists each thread's replies). Files cannot be attached in the chat (D-039).

**People.** Anthony Emezu, Creative Director. Anneliese Tint runs the project and holds the stakeholder input. Mary Ann Villanueva, Chief External Officer, decides. Courtney Clayton, Senior Director of Brand and Marketing, Anthony's manager. Lindsey Miller (he), the copywriter, lindseymichaelmiller@gmail.com. Annette Riffle (payment terms), Miriam (legal), Hadley Stein (enrollment), Pat Rometty, Shané Jensen (Newark enrollment), Keith (designer) and Wenni (developer) on Uncommon's side. Spinutech: Portia Griffin (lead), Brittany, Jackson, Meghan McAtasney (UX), Mark Palmer (design), Julie Rooda (SEO), Eric, Wes.

**Key facts you must not get wrong.**

- Uncommon Schools is a network of charter schools. Never "public school" in anything we write (D-019).
- Live site: six domains on one WordPress multisite; the Curriculum Hub is separate. Boston = roxburyprep, Newark = northstar, NYC = nyc, Camden = camdenprep, Rochester = rochesterprep, all .uncommonschools.org.
- Kickoff decisions (D-001 to D-003): WCAG AAA case by case; reference site kippnj.org; look like no competitor; audiences in order prospective families and job candidates, other educators, donors.
- Counts in the counter SOW since November 12: 322 in-scope pages (66 main, 256 regional and school), the five main-site legal pages out (D-056).
- Deck brand rules: Libre Franklin only; blue #1034B3, yellow #FBAE40, panel fill #F2F4FA, borders #C9CED8; sizes locked; no em dashes. Website design rules are in the Design Guidelines deck; black never dark navy (D-057).

---

## 5. Session log

Earlier entries are in git history (commit 3c0b6e6 and before).

### December 2 to 4, 2026 (MediaValet image agents, several sessions)

Rules for choosing photos (D-109 to D-113, D-120); a Homepage redo against the right copy document; collections for all fifteen Batch 1 pages and portals for fourteen, each built before Anthony's prune on his rulings (D-116 to D-128); guide, status and catalogs in `image-selection/`. Recorded in Anthony's words as D-134.

### December 3 to 4, 2026 (code agent on the Mac mini)

Section lists for the five Batch 1 documents with no design, from the Mural board or by analysis, one page per message on Anthony's yes (D-129); fourteen of Lindsey's content flags answered with one Figma component each, pasted by Anthony (D-130); the page sections playbook, the design block list in the repo and the map's Sections tab (D-131); the Batch 1 documents confirmed in the Drive folder, Homepage B moved in, Batch 1 to 3 subfolders made and 104 documents moved (D-132); Uncommon's access changed to Editor by Anthony; the access key switched off and the placeholder cleared on the website portals (D-133); the image agents' work recorded (D-134). Communication failures corrected mid-session are rules in the playbook's section 8.

### December 4, 2026 (code agent on the Mac mini, evening)

Section lists into all thirty-five Batch 2 templates with no design: NYC one page per message, then Newark, Rochester, Boston and Camden one region per message on Anthony's yes (D-135); each template read and checked against its NYC twin and the region's live pages first; every edit read back; one log row per NYC page and one per region; the Sections tab filled for all thirty-five rows. Scratch tools in `~/.claude/scratch/uncommon-b2/sections/` (dump.py, build.py, verify.py, the section and Wireframe texts per page).

### December 5 to 7, 2026 (code agent on the Mac mini)

December 5: Lindsey's eleven content flags on the six NYC Batch 2 templates answered as replies under his comments through the signed-in Chrome window (D-136). December 7: the Drive folder split done wrong (section 2, first) and handed off at Anthony's order; his words: "Clearly your context is too high for you to effectively do this very simple work."
