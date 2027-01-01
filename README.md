# TTS Underhive Campaigns

A free fan site. Stats come from Munda Manager's public campaign feed.

| File | What it is |
|---|---|
| `data/site.json` | Campaigns, dates, announcements, player time zones, menus. **You'll edit this one most.** |
| `data/maps.json` | Where each territory sits on a campaign's map |
| `data/rules.json` | The text of Campaign Rules, Narrative Events and the Tools Guide, plus the keyword list |
| `data/reports.json` | The battle reports players have written |
| `data/events.json` | When each narrative event runs and how it ended |
| `index.html` | The site's design and code |
| `data/data.json` | A starter copy of the stats, shown only until live ones load |
| `record.html`, `data/history.json` | The cycle recorder and the stats it has saved |
| `LICENSE.txt` | MIT License for the site's code. Necromunda and its names belong to Games Workshop and aren't covered by it |
| `images/banner.png` | The banner picture. It is see-through ink, so each page shows it in its own colour |
| `images/card.png` | The picture shown when the link is shared, on Discord for example. The words beside it are at the top of `index.html` |
| `manifest.json`, `sw.js`, `images/icon-*.png` | Make the site installable and keep a copy for offline use |

To edit on GitHub: open the file, click the pencil, make the change, click **Commit changes**. The site updates in a minute or two.

## How stats update

When someone opens the site, their browser asks Munda Manager for the campaign numbers, then keeps the answer for 30 minutes before asking again. A visitor never sends more than 9 requests a minute; Munda Manager's limit is 10. To change the wait, edit `refreshMinutes` in `data/site.json`.

Rosters load on an active campaign's Gangs page, once the campaign's own numbers are in: one gang at a time, the visitor's tracked gangs first, with the table updating as each arrives. Twelve gangs take a minute or two. A roster less than 30 minutes old isn't asked for again (`rosterHours` in `data/site.json`, where 0.5 is half an hour), and each gang is asked for at most once a visit. A gang's own page asks for that one gang's roster, and Compare Gangs for its two, by the same rules. Loading pauses when they leave the page and stops if Munda Manager refuses. Until then the site uses the newest rosters it has: the ones saved on the visitor's device, the latest recording in `data/history.json`, or `data/data.json`. OoA/GP divides a recorded roster by the games played in that recording, and a live one by today's games.

**Update Rosters.** The button at the top right of an active campaign's Gangs page asks for that campaign's numbers and then every gang's roster, however new the saved ones are, and the table changes as they arrive. It stays within the same 9 requests a minute, so twelve gangs take a minute or two. It can be pressed once every 3 minutes for each campaign; sooner than that, a message above it counts down. If Munda Manager refuses, it says so and stops, and the numbers on screen stay. That message stays up in place of the countdown. With no message to show, the line reads "Stats by Munda Manager".

## Common edits in data/site.json

**Set a campaign's dates.** `start` is the day Cycle 1 begins, at midnight UTC-5. `listsDue` runs to the end of that day; the sign-up link disappears when it passes. Status, countdown and Schedule all follow these two.

**Pick up a campaign part-way.** Use `now` instead of `start`. Everything before that phase counts as complete:

    "now": { "phase": "Downtime", "ends": "2027-01-03" }

**Set Deaths/Retired by hand.** Add `"gone": 9` to a campaign. Without it, the site counts killed and retired gangers from the rosters. The number on the Memorial tile uses it when it is higher than the number of gangers listed.

**Mark a retired ganger as dead.** Add their name to `"died"` on the campaign, for example `"died": ["Angel Face", "Ray Demption"]`. Use it when Munda Manager has somebody as retired who was really killed. It changes the Memorial, not the totals. Leave off notes in brackets such as "(RIP)".

**Time zone label.** `"zone": "NA"` on a campaign adds "NA Timezones" to its card on the home page and "(NA)" to its name in the status bars and the side menu. It also gives the campaign its own "Sign up (NA)" button on the Welcome page. `"All"` shows on the card only. Leave it out for no label.

**Add a campaign's Vox Channel button.** Paste its Discord channel link between the quotes of that campaign's `"vox": ""`. The Vox Channel tile on the campaign's main page and in the side menu appears as soon as there is a link. The button on the home page and in the status bar says Sign up until the list deadline passes, then turns into Vox Channel by itself, greyed out if there is no link.

**Rules page.** The tiles are the `rules` list in `data/site.json`: `label`, `note`, `url`, and an optional `icon`. When a new FAQ comes out, change its `url` and `note` there.

**Territory map.** It sits on the campaign's main page, beside the vox-log. On phones and narrow screens the map comes first and the vox-log goes below it. `data/maps.json` holds each campaign's layout: for every hex its column, its row, and the first 8 characters of the territory's Munda Manager id. Names, owners and colours come from the live stats, so the map keeps itself up to date. A campaign with no layout and no scene shows no map and gives the vox-log the full width, and a territory missing from the layout is named under the map.

**Scene.** The picture behind the territory map. `"scene": "dome"` on a campaign in `data/site.json` draws the Dust Falls dome; without it the campaign gets the hive spire. A campaign with a scene shows its map right away, as a picture only, before it has any territories. Once it has a layout in `data/maps.json` and territories on Munda Manager, the hexes and the list of gangs appear by themselves. The scene also picks the icon on the campaign's home page card: the icon in `pic` with the scene's name, or the hive. Both pictures are drawn by code in `index.html` (`domeCity()` and `backdrop()`) in the campaign's `colour`, so there are no image files.

**Campaign Start** in a campaign's top bar is the day lists are due, or the first day of Cycle 1 if there is no list deadline.

**When a campaign ends.** After its last cycle it says INACTIVE. `archiveAfterDays` (14) days later it leaves the top bar and moves to the Campaign Archive on the main page. This happens by itself.

**Recording a cycle (Arbitrator).** Open `record.html` at the end of your site's address. When a cycle has ended, press the button, wait, and download `history.json`. On GitHub, open the `data` folder, choose **Add file** and **Upload files**, drop it in and press **Commit changes**. It replaces the old one. Nothing on the site links to this page, but anyone with the address can open it. They can only download a copy for themselves; the site changes only when you upload. Each ganger is saved with their Munda Manager id. Recordings made before ids were saved keep working.

**Cycle changes.** The Gangs page reads `data/history.json` and shows what each gang gained or lost since the recording before. Nothing to set up: upload the new `history.json` to the `data` folder after recording a cycle and it appears. A cycle that was never recorded is skipped, and the page says which one it is comparing with. `"recordFrom": "Downtime"` on a campaign makes that its first recording: earlier ones are left out of Standings and the recorder no longer offers them, but the Memorial still reads any already in `data/history.json`.

**Banner buttons.** While a campaign takes sign-ups, every page of it has two buttons at the top right of the banner. "Sign up" uses the same link as the sign-up banner. "Gang Creation Rules" goes to the heading with that name in the campaign's own rules, so if the heading is renamed, change the name in `index.html` too, or the button is left out. Both go away when gang lists are due.

**Sign-up banner.** Before Cycle 1, a campaign with sign-ups shows a banner at the top of its main page, in the place and format of the "Event running" banner. It links to the sign-up sheet until gang lists are due, then counts down to Cycle 1, then the first event takes its place. It follows `listsDue` and `start`. On the home page, the campaign's card shows a sealed event box, "Event starts in 28d 2h", until then.

**Player cap.** `"cap": 12` on a campaign limits its players, and its `signup` must be a link to its own tab of the sign-up sheet, ending in `gid=`. The site counts the names in column A of that tab, from row 2 down, and shows "8 of 12 signed up" on the banner, the home page card and the Welcome page. On the card the count takes the timeline's place until gang lists are due. When every place is taken, the sign-up links go, the card's button becomes Vox Channel and the banner points to campaigns with room. Take a name off the sheet and the place opens again. Each visitor's browser asks Google Sheets for the number only, not the names, at most every 5 minutes, so the sheet has to stay viewable by anyone with the link. If it can't be read, the last number from that day is used, and without one sign-ups stay open with no count. Without `cap` there is no limit.

**Memorial.** Lists everyone killed or retired, from the recordings in `data/history.json` and any newer rosters. It fills itself in. Its tile is on every campaign's main page, after Territories, with the number of dead and retired, even when that is 0. The tile comes from `menu` in `data/site.json`. A ganger deleted before a recording was made can't be listed, only counted with `gone`. "By Cycle 3" means no earlier recording exists to say exactly when. Gangers are matched between recordings by id; where a recording has no ids, by name, type and numbers.

**Ganger links.** Pressing anywhere in a ganger's box on the Memorial opens their Munda Manager page. A gang's box on the Gangs page opens the gang's own page on this site. If the ganger's id isn't known, as in the Post-Rebellion Cycle 3 recording, it opens their gang's page instead. Munda Manager may ask visitors to sign in.

**Gang colours.** Each gang has the colour its player picked on Munda Manager. Its row or card on the Gangs page is in that colour, and so is its name in the territory map's list, on the Memorial, and wherever else gangs are listed in colour. Names in dark colours are lightened so they can be read. Similar colours are left as they are: they are the players' choice.

**Most Wanted.** The living gangers with the most Out of Actions, with the higher Rating first when they tie. Rating here is the ganger's credit cost on Munda Manager. Where a campaign's rules mention the "Most Wanted board", its page links to that bounty rule. The top three sit above the table on the Gangs page, and the heading opens a page with ten posters. It fills itself in and asks Munda Manager for nothing extra: it uses each gang's newest roster, from the last recording or from the visitor's device, and the page says how old the oldest one is. The dead, the retired and the enslaved drop off. With no Out of Actions yet, nothing shows on the Gangs page. The face goes by type, and the first that fits is used: leader, champion, vehicle, beast, brute, hanger-on, specialist, prospect, ganger. The drawings are in `pic` in `index.html`.

**Gang pages.** Every gang has its own page, opened from its name on the Gangs, Battles, Territories and Memorial pages or from Tracked Gangs. It shows the gang's numbers, its gangers by type, the fallen, its battles and its territories, and it has its own address to share. Everything on it is in the gang's colour, like its vox-log, with near-black and near-white shifted to a mid tone so the text stays readable; the background, header and menu stay in the campaign's. The pages make themselves for every campaign with gangs on Munda Manager; there is nothing to set up. Ganger types come from Munda Manager. Pressing a ganger opens their Munda Manager page. The Fallen list is the same one the Memorial uses. "All Gangs" goes back to the Gangs page. Beside it, the arrows open the previous and next gang from A to Z, going round at the ends, and the list opens any gang. The Fallen, Battles and Territories headings open the campaign's Memorial, Battles and Territories pages. At the foot is a vox-log of that gang's latest engagements and challenges, and any captives, 10 entries at most, on the same dark screen as the campaign's, tinted with the gang's Munda Manager colour. The text always keeps the same brightness, so any colour can be read. Under it is the gang's backstory, on the same kind of screen, taken from the backstory section of its Notes tab on Munda Manager. It comes with the roster, so it needs no request of its own. Only its words and paragraphs are kept, not its formatting, up to 20,000 characters. A long one shows its first lines and a "Read more" button. A gang without one shows nothing there, and its other notes are never shown.

**Battle Reports.** Every battle is a vox-tape with a side for each gang, on a shelf by cycle, ordered by the date of the battle. The stories are in `data/reports.json`, under the campaign's `slug`. "Write report", on a gang's page or a blank side, opens the Google Form with the campaign, gang and battle filled in. Nothing goes on the site by itself: read the answer in the Form, then add it to `data/reports.json`:

    { "date": "2026-12-17", "place": "Scrap Mine", "gang": "Smite Club", "title": "Bones",
      "story": [ "First paragraph.", "Second paragraph." ] }

`date` and `place` come from the form's Battle answer, exactly as written there. `gang` is the gang's name on Munda Manager; if a gang is renamed, change it here too. Leave out Discord names.

A side stays "Blank" until the phase after the battle's cycle ends, and Downtime counts as a phase: Cycle 2 battles close when Cycle 3 ends, Cycle 3 battles when Downtime ends. Then it says "Record lost" and the button to write goes away. The last cycle stays open for one more cycle's length. This follows the Schedule by itself, `ends` included. A report added to the file later still shows.

**Narrative events.** Each event is a file on the campaign's Narrative Events page, with one tape: Side A is the briefing, Side B the conclusion. While an event is open it also shows, with the time left, on the campaign's main page and on its card on the home page. Before the campaign starts, a released event can be read but neither of those shows, and its file gives its dates in place of a countdown. Several can be open at once; the one closing soonest comes first.

`lists` in `data/events.json` holds the events of each Narrative Events book, by the book's `id` in `data/rules.json`, or its `slug` if it has none. `when` is the phase it belongs to and `section` is the `slug` of its text in that book:

    { "when": "Cycle 2", "section": "event-2" }

- **To issue an event,** add its section to the book in `data/rules.json`. It opens as soon as the text is there, even before its cycle starts, and closes when that phase ends. Until then the file is sealed: it shows the line for that phase from the Event Schedule and the day the phase starts, and there is no text on the site to find. The seal never opens by itself.
- **To give it another closing date,** add `"ends": "2027-02-01"` beside `section`. It closes as that day starts, UTC-5.
- **How the text is split.** `lore` and `verse` blocks play on Side A. Everything after a heading that starts with "Quickstart" is the Quickstart page, or `quick` in `data/events.json` can list one. The rest is Full Rules.
- **To give it its own icon,** draw it as a 24-row icon in `pic` in `index.html` and put its name beside `section`: `"icon": "sack"`. It takes the broken seal's place wherever the event shows. This repository is public, so add an icon only when its event is issued.
- **Optional extras** beside `section`: `lead` (the line under the name) and `facts` (the boxes under it).
- **To record how it ended,** use `results`, by campaign and then by section. Everything in it is optional. `won` can be `true` or `false`, for a Complete or Failed stamp. `done` on a gang means it got the job done. With results from two or more campaigns, the file compares them.

      "results": { "vigil": { "event-1": {
        "won": true,
        "outcome": [ "First paragraph.", "Second paragraph." ],
        "leads": "One line on what it leads to.",
        "gangs": [ { "gang": "Smite Club", "did": "Got the intel", "done": true } ]
      } } }

**Event results form.** Events have no Live Battle in Munda Manager, so players report them on a Google Form and the Arbitrator adds the rewards. `forms` in `data/events.json` holds its link, by the same name as the book in `lists`, with the form's own numbers for the `campaign`, `event` and `gang` questions, which the site fills in. "Report results" shows on the event's page, and "Report event results" above the battles on each gang's page, from the event's start until the next phase ends. The form's choices must read exactly like the site: `Vigil`, and `Event 1 (Cycle 1)`. Take the book out of `forms` to hide the buttons.

**Story So Far.** The second tab of Narrative Events lists every phase so far with its battles, its events and three of its reports, by itself. To add your own words to a phase, put them in `results` under the campaign's `story`: `"story": { "Cycle 1": "What happened." }`.

**Battles on phones.** Battles by Cycle shows one cycle at a time, picked from a list, the way Matchups shows one gang. It starts on the current cycle, or on the latest one played when no cycle is running.

**Campaign Replay.** Opened from the banner on the Territories page or the button on the territory map. It plays the map from empty to now: the starting territories as they were assigned, then one battle at a time. It can follow one gang. Nothing is stored for it and it asks Munda Manager for nothing extra: it takes who holds what today and undoes the battles, newest first; what is left was assigned at the start. Before the Downtime a battle is over an unclaimed territory; after it, over one the defender owns. A campaign needs a map in `data/maps.json` and at least one territory held. A battle that doesn't fit the map is left out and named under it.

**Compare Gangs.** Opened from the Compare button on a gang's page or "Compare Two Gangs" on the Battles page. It shows two gangs' numbers on bars in their colours with the better number bright and the other dimmed, the rating gap, their top gangers and the battles between them. If the two colours are hard to tell apart, the second gang's is striped. Every pair has its own address to share. It asks Munda Manager for those two rosters only, by the same rules as the gang pages.

**Tracked Gangs.** A visitor can pick any gangs, in any campaign, from the "Track a Gang" list on the Gangs page. Each one is highlighted across its campaign and added to the "Tracked Gangs" tab at the bottom of every page. On a computer the tab shows a full card for each gang. On a phone it shows two short lines each, four gangs at most, and "Expand gangs" opens the rest in a list that scrolls. The grips change the order, which decides who shows first, and × stops tracking a gang. Pressing a gang, or its stats button, opens its own page; the MM button opens Munda Manager. Until a gang is tracked, the tab tells them to go to their campaign. It is hidden when no active campaign allows it, and gangs in archived campaigns are left out. The list is saved only on their device. To turn it off for a campaign, add `"myGang": false` to it.

**Post-Cycle column.** The wording is under `schedule` › `postCycle` in `data/site.json`: `default` covers every phase without its own line. `note` is the line under the table. `"postCycle": true` on a campaign shows the column.

**Rules and sign-ups per campaign.** `books` lists which rules a campaign shows, and `"signup": true` adds the sign-up link. It can also be a link in quotes, for a campaign with its own sign-up tab. A campaign can have its own version of a rulebook: give that book an `id` in `data/rules.json` and list the id in `books`. Post-Rebellion does this with `pr-campaign-rules` and `pr-narrative-events`. `blurb` on a book is the line at the top of its contents page. Add `"blurbRed": true` beside it to make that line a red box.

**Show a button in the guide.** In `data/rules.json`, write `[[Save]]` to make the word look like a button. `[[edit:Edit]]`, `[[swords:...]]`, `[[book:...]]` and `[[dots:...]]` add an icon. `**words**` makes them bold, and `[words](#tools-guide-post-cycles)` links to another page of the site (use the part of its address after the `#`, sign included).

**The guide's drawn menus.** These are the `screens` blocks in `data/rules.json`. The words, and the step numbers (`n`), can be edited there.

**Announce a section early.** In `data/rules.json`, a section with `"soon": true` shows a "Coming Soon" page and is marked "Coming soon" in the contents list. This repository is public, so leave `blocks` empty until the text can be seen. To publish it, fill in `blocks` and remove `"soon"`. Narrative events don't need this: an event without a section is shown sealed.

**Collapse a long section.** In `data/rules.json`, add `"fold": true` to a Narrative Events section to show only its first lines and a "Read more" button on How Events Work. Use it on one section per book. The Campaign Hook has it.

**Number a list.** Lists in `data/rules.json` have no numbers. Add `"num": true` beside a list's `ol` to number it, for steps that must be done in order.

**Add a keyword.** In `data/rules.json`, add a line to `keywords`: `{ "term": "Frenzy", "kind": "Condition", "match": ["Frenzy"] }`. `match` lists the exact spellings to mark. `kind` is the label in the pop-up and can be left out. Story text (`lore`) never links keywords.

**Extend a cycle.** Add an `ends` line under that campaign. Later cycles move with it.

    "ends": { "Cycle 2": "2027-02-05" },

**Change how long Downtime is.** Edit `downtimeDays` under `schedule`.

**Link or add a campaign.** `mundamanagerId` is the last part of the campaign's Munda Manager address, in quotes. To add another campaign, copy a whole `{ ... }` block, put a comma between the blocks, and give it its own `slug` (lowercase, no spaces) and `colour`.

**Site feedback.** `feedback` in `data/site.json` is the Google Form behind the "Site feedback" button at the bottom of every page: its `url`, and the form's own number for its `page` question, which the site fills in. Take it out to hide the button.

**Visitor counter.** `counter` in `data/site.json` is the site's GoatCounter address, where the visits show up. It uses no cookies and counts each page separately, so `/vigil` is Vigil's main page and `/vigil-gangs` its Gangs page. All of a campaign's gang comparisons count as one page, and so do its battle reports. Only the live site counts. To leave your own visits out, open the site once with `#toggle-goatcounter` at the end of its address on each device and reload; doing it again turns counting back on. Delete the `counter` line to stop counting.

**Post an announcement.** Leave out `campaign` to show it everywhere.

    "news": [
      { "date": "2027-01-04", "text": "Cycle 1 begins.", "campaign": "vigil" }
    ],

**Set player time zones.** Use Munda Manager usernames.

    "players": {
      "joercoll": { "timezone": "UTC-5" },
      "another-player": { "timezone": "UTC+8" }
    }

To show something different in one campaign, give that campaign its own list. It wins over the one above.

    "timezones": { "joercoll": "AM", "another-player": "AUS" }

To label everyone else in a campaign, give it a `timezone`. Only that campaign's own list wins over it.

    "timezone": "NA",

**If the site says "The campaigns did not load"**, there's probably a missing comma or quote in `data/site.json`. Paste the file into jsonlint.com to find it, or undo the change from the file's History on GitHub.

## Installing it on a phone

- **iPhone or iPad:** open the site in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, tap the three-dot menu, then **Add to Home screen** or **Install app**.

Open it once while online. After that the rules, events and last-loaded stats work without a signal.

## New versions of the site

`index.html` and `sw.js` both carry a release number. When the one on GitHub is higher than the one a visitor has, their saved copy is replaced and the page reloads once by itself, at the same spot. The site checks when it opens and whenever someone comes back to it, at most once a minute. Always upload those two files together.

Edits to the files in `data/` show on the next page load without any of this. To make them show in apps that are already open too, raise the release number in both files.
