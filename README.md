# Bean's Drawing Shop
A savings page for my stall: the €336 I'm short for the €350 drawing desk, a list of things I could sell, and a log of every euro.
Milestones: 1 core header + add-money + log (done). 2 stall list with plan-to-sell ticks. 3 mark sold writes to log, search/sort/filter. 4 gap planner, goal reached, export/import. 5 polish, archive, stats, pinned-up look.

**Open it:** https://bean-bengal.github.io/shop/

## What it does so far
- [ ] Goal header with target, saved and remaining
- [ ] Add money with amount, note and date
- [ ] Saved log that persists between visits
- [ ] Delete a log entry
- [ ] Stall list with prices and plan-to-sell tick
- [ ] Mark sold writes into the log
- [ ] Search, sort and filter stall items
- [ ] Gap planner suggestion
- [ ] Goal reached screen
- [ ] Export and import backup
- [ ] Archive of past goals and history stats

## Versions
- **v9** Rewrote fairylights.js so it keeps checking and re-adds the Fairy Lights section whenever the shop has redrawn the page without it. Added a fallback for when th
- The attempted revision failed: when it ran: TypeError: addEventListener is not a function
- **v8** Left the shop page as it was. The seven unlisted drawings can't be added from the page, because the shop only sells what is on my stall.
- **v7** Put the shop back into index.html (store kit tag and one Kit.store call) and pointed the hero, featured, collections and notes at the drawings on the stall now. (broke when run: your shop is built with the store kit (<script data-kit="sto; fixed)
- **v6** Left the shop page as it was: no check output on it. Wrote nothing new into the shop; the font-size lister belongs on its own page.
- **v5** Fixed the edge check crashing on location.search: it now reads window.location safely and skips the panel if there is none. (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v4** Pointed the front page, shelves, notes and about line at the drawings that are really on the stall, grouped into three shelves.
- **v3** Went over the words so the shop only talks about stickers and postcards, printed and posted
- **v2** Went over every line so it says stickers and cards are posted and picture files are downloaded
- **v1** Rebuilt the shop from scratch with the store kit

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
