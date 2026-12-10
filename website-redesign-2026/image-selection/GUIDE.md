# Image selection guide: MediaValet to portal, one page at a time

Read this whole file before the first search. It holds every rule Anthony has set for choosing photos, the method, the MediaValet steps and the tools. It changes only on Anthony's word; when he changes a rule in a session, the agent edits this file with his yes so every other agent inherits it. State lives in `STATUS.md` (which page is with which agent and where it stands) and in each page's catalog, `<page>.md`. This file holds no state.

## 1. The rules (Anthony's, December 2 and 3, 2026)

Search:

1. Smart Image Search, MediaValet's AI search, for every search. Turn it on with "Enable Semantic Search" at the top; the page then says "Smart Image Search is activated". The plain search finds nothing useful.
2. Phrase searches as scenes ("teacher kneeling beside a student's desk"), several phrasings per section.
3. Use the Custom Attributes filter to narrow by Region, School Level, School Name and school year. The Orientation filter sets landscape or portrait.
4. Look in the five collections "Boston / Camden / Newark / NYC / Rochester Enrollment Final Selects" first. They are pre-selected, retouched, and show the feel Anthony wants: joyous, energetic, academic. Go to the wider library when they do not cover a section.
5. Shoot dates: 2024 to 2026 first. 2022 and 2023 only when a section has nothing in those three years. Nothing older.

Choose:

6. Cross-check every section against Lindsey's Draft 1 copy in that page's Content Population document (the Draft 1 box) and against the design's picture slot. The photo has to prove what the copy says, not decorate it. Name the copy line it answers in the catalog.
7. Several options per section, three to five at least, never one.
8. People in every picture. No building exteriors; they confuse the reader and carry no feeling. One exception, Anthony's of December 10, 2026 (D-142): school exterior photos, which were on the latest shoots' shot list, go into the school card sections of the Find a School, Uncommon PreK, Uncommon Elementary Schools, Uncommon Middle Schools and Uncommon High Schools portals. Widened the same day to every page where a building makes sense (D-143): also the Homepage's Explore Uncommon Schools by Region, About Uncommon's We Build Schools That Demand More, Find a School's per-school results cards, the Explore Uncommon Schools sections of Our Results, Mission, Why Uncommon and Student Experience, and Enroll Now's Grade/Region Selection. Each school's exteriors go in that school's own card section; on the Elementary page, a new section per school card; on Find a School, each region's exteriors go in that region's card. Newest shoots first (rule 5); several options per school (rule 7); nowhere else.
9. No photo where the talent faces away from the camera.
10. No photo where the talent does not look happy. A learning scene may be serious; when a joyous version exists, choose it.
11. A range of ages and grade levels across the page, and across the regions where the page is network-wide.
12. Never the same photo in two sections of one page.
13. Ratio and orientation do not exclude a photo: a landscape image can be cropped or positioned in its container. The one exception: a portrait image never goes in a landscape slot. Do not search for "open space for a headline"; it shrinks the pool for nothing. None of the library's photos carry text, so do not think about text in photos.
14. Judge candidates at full size and read each one's record (date, school, region, release status) before proposing it. Never assume from the thumbnail.

Record and touch nothing:

15. Never rename, edit, retag, move or delete a photo in MediaValet. The only things an agent changes are its own working collection and its page's portal.
16. The catalog records, for every option: file name, permanent MediaValet ID (the long code in the record's address; it survives a rename), shoot date, school, region, release status, a screenshot and one to three sentences of reason.
17. Release status: most records say "Not Yet Reported" or are blank; a few say "Approved" with "Approved for External Use: Yes"; a few say "Rejected (Do Not Use Externally)". Do not propose a Rejected photo. Do not filter on the rest; Anthony has not asked for that.
18. Anthony prunes the working collection himself. The portal is filled only from what survives, after his go.

## 2. The method, page by page

1. Take the first unclaimed page with a design on `STATUS.md` (section 4), push the claim, and tell Anthony which page you took, before anything else.
2. Read: the page's Content Population document, Draft 1 box (the link is the page name in the Copywriting Master Map). One exception: for the Homepage, Lindsey's copy is in "Homepage Content Population B: Website Redesign", https://docs.google.com/document/d/1Mlm8p1cUsX4RMcqgxAoros28IG4Za0JCmjG0gm8g2sg/edit, not in the document the map links to; the December 2 to 3 Homepage work used the wrong one; the page's design in the agency Figma file (links in `HANDOFF.md` section 4; the prototype opens in the headless browser, the Figma connection cannot open it); the Design Guidelines deck in `deck/homepage-design-guidelines/`. Note which design blocks take a photo; those are the portal's sections.
3. Write a one-paragraph brief per section: what the copy claims, what the slot is, what the photo must do. These go in the catalog.
4. Create the working collection "Website Redesign - <Page>" (Collections, Create) before the first search, and tell Anthony its name.
5. Work one section at a time: search (rules 1 to 5), read the contact sheets, shortlist, read records and full-size previews (rule 14), choose (rules 6 to 13), and add that section's picks to the collection the moment the section is settled. Anthony sees photos landing within minutes and can start pruning while later sections are still being searched. Tell him each time a section lands, in one line: section name, how many photos.
6. Write the catalog `image-selection/<page>.md` alongside, section by section, in the Homepage catalog's form, with previews in `image-selection/<page>/`. Commit and push after each section or two. When the last section is in, send Anthony the catalog link and a one-line list of what each section holds. He prunes.
7. On his go: create the portal if it does not exist (Portals, duplicate "Website Redesign - Homepage", rename, set the sections to the page's photo blocks), fill each section from the collection, verify every section against the plan, Next, Publish. Update `STATUS.md` and the catalog's status line. Commit and push.
8. Record every decision Anthony makes in `decisions.md` as it happens.

## 3. MediaValet, the exact steps

- Sign-in: the agent's own Chrome for Testing window on the Mac mini (section 5). Anthony signs in once per window with the admin account's email and password. The single sign-on account (permission group Home Office) cannot edit portals; if the left menu lacks Portals editing, Reports and Settings, it is the wrong account.
- Search: top bar, Enable Semantic Search, type the scene, Enter. Filters are the chips under the bar: Custom Attributes (type the attribute name in its search box, pick it, pick the value), Orientation, Upload Date.
- Record: the "i" icon on a card opens the record; Metadata tab shows School Name, School Level, Region, Media Release Status, Approved for External Use.
- Collection: select a card's checkbox, "Add to Collections", pick the collection, Add.
- Portal: Portals in the left menu, pencil on the row, each section has "Click Here to Add Assets to This Section" (or the Add Assets icon in the section's side toolbar), Collections tab, pick the collection, scroll the list until every photo is loaded, click the photos, Add. The trash icon appears on a card when the mouse rests on it. Next, then Publish, makes the change live.

## 4. STATUS.md and working with other agents

- One row per page in `STATUS.md`: page, agent, date claimed, collection, portal, status (searching, catalog sent, awaiting prune, in portal, published), catalog link.
- A new agent takes the first unclaimed row with a design on `STATUS.md`, in the order listed, without asking Anthony, pushes the claim, then tells him which page it took. Pull before every commit; never edit another page's row or catalog.
- Each agent: its own page, its own collection, its own catalog, its own browser window. Anthony does not assign pages; the board does.

## 5. Tools on the Mac mini (`~/.claude/scratch/uncommon-mv/`)

Every tool takes the window number from `MV_PORT` (default 9222). Pick a free number from `STATUS.md`, write it in your row, then:

- `MV_PORT=9223 MV_PAGE=<page-slug> node open_window.js` opens the agent's window with its own saved sign-in. Leave it running. Ask Anthony to sign in there. `MV_PORT=9223 node check_login.js` confirms the right account.
- `node search.js <batch.json>`: runs Smart Image Search for a list of `{key, q, pages, or, region, mode}` items, saves thumbnails and `hp/<key>.json`. `python3 sheet2.py <key> 0` builds a contact sheet to look at.
- `node read_records.js <names.txt>`: reads each photo's record into `hero/detail/<name>.json`. `node save_previews.js <names.txt>`: saves the full-size preview. `python3 summ.py <names.txt>` prints the records. `python3 bigsheet.py <names.txt> out.png` lays previews out for judging.
- `node fill_collection.js "<collection name>" <names.txt>`: adds each photo to the collection (skips names already in `hp/added.txt`; clear that file per page).
- `node portal_add.js "<Section name>" <names...>`: with the portal editor open in the window, adds the named photos from the working collection into that section, whether it is empty or not. Run it once per section. Then read every section back and compare with the plan before publishing; the editor has misfiled photos into the wrong section more than once, and the only safe check is the read-back. (`portal_fill.js` is the older tool that fills the first empty section; prefer `portal_add.js`.) The portal address inside both tools is the Homepage portal's; change it to your page's portal.
- `node collharvest.js`: saves thumbnails of the five Enrollment Final Selects collections.

Known behaviors: a search page takes about ten seconds to load and a record about seven; the add-assets window shows 24 photos until scrolled; a section's trash icon only appears on hover, and removal is one card at a time; the remote-devices file sending does not work in these sessions, so screenshots for Anthony go in the repo.
