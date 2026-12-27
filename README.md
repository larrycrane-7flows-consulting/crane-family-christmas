# Crane Family Christmas calendar

A one-page landscape calendar for the family's Christmas week, Tue 12/22 to Sun 12/27, 2026.

**Taken down 2026-12-27, after Christmas. The repo is archived (read-only) on GitHub, not deleted.** To bring the page back: unarchive the repo, turn GitHub Pages back on from `main` with the `christmas.larrycrane.net` domain, and check the Namecheap DNS record below still exists. It was hidden but not private while live, and this repo is public.

- **Hosting:** GitHub Pages from this repo's `main` branch. The `CNAME` file holds the domain. The DNS record is a CNAME for `christmas` at Namecheap, pointing to `larrycrane-7flows-consulting.github.io`. The main larrycrane.net site (Adobe Portfolio) is separate and untouched.
- **Phone layout:** screens up to 900px wide, or 500px tall, get one scrolling card per day instead of the grid. It uses the same `EVENTS` and `HOUSES` lists, shows event times, and skips blank and N/A meals. An event's optional `when` text replaces its times there. If a travel time changes, update `when` too.
- **Time grid:** 7am to 9pm, one column per day.
- **Meal rows:** two sections along the bottom, E&S's House first, then L&J's House, each with breakfast, lunch and dinner. Read-only on the page. Meals come from the `HOUSES` list in `index.html`, which Claude updates when Larry sends changes.
- **Events:** copied by hand from Larry's eM Client calendar. The page does not sync. To change events, edit the `EVENTS` list near the top of the script in `index.html`, then commit and push. The site updates in about a minute.
- **Left off on purpose:** trash/recycling and court reservation reminders. Pickleball (Tue 12/22) and Church (Sun 12/27) were already deleted from those dates in eM Client.

## Change history

| Date | Change |
|---|---|
| 2026-11-30 | Built the page. Added six events from eM Client: John & London's flight in (12/22), Bill & Mom arrive (12/22), Gesells arrive (12/23), Christmas Eve Service and Dinner at Eric & Sus' (12/24), John & London's flight out (12/27). Prefilled 12/24 dinner as "At Eric & Sus'". |
| 2026-11-30 | Added from Larry: Pickleball 9 to 10:30am and Lunch at Club 11am to 12:30pm (12/23), Open Gifts 10 to 11am and Christmas Lunch 2 to 4pm (12/25), Old Town Scottsdale 11am to 3pm (12/26). |
| 2026-11-30 | Moved from OneDrive into this repo and published at christmas.larrycrane.net. |
| 2026-11-30 | Meal rows made read-only. Meals now come from the `MEAL_PLAN` list in `index.html` instead of being typed on the page. |
| 2026-11-30 | Added the meals Larry had typed on the page earlier: N/A for Tue breakfast and lunch, Fri lunch menu, Fri dinner leftovers, Sat lunch in town, N/A for Sun lunch and dinner. |
| 2026-11-30 | Fixed spelling: "desert" to "dessert" in Fri lunch. |
| 2026-11-30 | Added breakfasts (Wed cereal, Thu eggs & pancakes, Fri Einstein bagels, Sun eggs & waffles) and dinners (Tue pot pies, Wed red beans & rice). |
| 2026-11-30 | Wed and Sat breakfast: cereal & yogurt w/ fruit. Moved red beans & rice to Sat dinner. Wed dinner: shredded beef tacos. |
| 2026-11-30 | Blue now means travel only. Old Town Scottsdale changed to copper (outing). |
| 2026-11-30 | Bill & Mom and Gesells arrivals changed to travel (blue). |
| 2026-11-30 | Old Town Scottsdale changed from copper to green. |
| 2026-11-30 | Lunch: Wed at the Club, Thu sandwiches & chips. |
| 2026-11-30 | All events use the same text size. Event boxes grow to fit their text. |
| 2026-11-30 | Removed the time range from event boxes; the left-side time scale shows it. Flight times in the titles stay. |
| 2026-11-30 | Confirmed the 3:30pm Christmas Eve service on sonoranchapel.com/christmas. Added the 5pm Thu option as a note, and the Wed 12/23 5pm family service as a dashed option box. |
| 2026-11-30 | Removed the service options. The family is going to the 3:30pm service so they reach Eric & Sus' by 5pm. |
| 2026-11-30 | Renamed "Bill & Mom arrive" to "Bill & Lynda arrive". |
| 2026-11-30 | Split meals into two houses: E&S's House (listed first, empty for now) and L&J's House (the existing meals). |
| 2026-11-30 | Fri dinner at L&J's: leftovers changed to tamales. E&S's Fri lunch and dinner: at L&J's. |
| 2026-11-30 | E&S's House: N/A for all of Tue and for Wed breakfast and lunch (the Gesells stay at Eric's and arrive Wed afternoon). |
| 2026-12-04 | L&J's House: brie added to Tue 12/22 dinner; ginger cookies added after Wed 12/23 lunch at the Club. |
| 2026-12-04 | Ginger cookies moved out of the meal row: now an activity, "Make homemade ginger cookies," Wed 12/23 1 to 2:30pm (green), after the Club lunch. |
| 2026-12-04 | E&S's House Thu 12/24 dinner: "Lasagna (tentative)," from Eric's 12/4 email ("not 100% yet"). |
| 2026-12-10 | Gesells arrive Wed 12/23 moved to an estimated 5pm. Added "Gesells depart 8am" Sun 12/27 (blue, travel). |
| 2026-12-10 | Added "Resort Tours" Sat 12/26 2:30 to 4:30pm (red). |
| 2026-12-10 | Resort Tours moved to 3 to 5pm so it follows Old Town Scottsdale instead of overlapping it. |
| 2026-12-17 | Wed 12/23: Pickleball moved from 9am to 2 to 4pm (courts were full). Ginger cookies moved from 1pm to 10 to 11am, before the Club lunch. |
| 2026-12-17 | Wed 12/23: Pickleball title now reads "Pickleball - Court 3". |
| 2026-12-17 | L&J's House Fri 12/25 breakfast: "Einstein bagels" changed to "Bagels w/ cream cheese". |
| 2026-12-18 | Sat 12/26: added "Lunch at Hula's 12:30 - 2:00pm" as a note inside the Old Town Scottsdale box. |
| 2026-12-18 | Wed 12/23: Pickleball title now reads "Crane National Pickleball Championship - Anthem CC Court 3". |
| 2026-12-18 | Sat 12/26: lunch note now uses the full restaurant name, "Hula's Modern Tiki". |
| 2026-12-19 | Added a phone layout (one scrolling card per day) after complaints that the page did not work on iPhones. Desktop and print are unchanged. |
| 2026-12-20 | Tue 12/22: Bill & Lynda arrive moved from 4pm to 1pm. |
| 2026-12-20 | L&J's House dinners: Tue "Apps: Brie, Meal: Pot pies"; Wed "Apps: Chips & chile con queso, Meal: Shredded beef tacos"; Sat cornbread added to red beans & rice. |
| 2026-12-20 | L&J's Tue and Wed dinners: "Apps" and "Meal" now on separate lines. |
| 2026-12-22 | Tue 12/22: added "Independence Bowl: Arizona State vs. Washington, 6:30pm on ESPN" (8:30pm ET kickoff). Box runs to 9pm, where the grid ends. |
| 2026-12-27 | Taken down after Christmas: GitHub Pages turned off and the repo archived. Nothing deleted. |
