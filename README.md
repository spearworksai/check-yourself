# Check Yourself

A free checklist for getting your name, home address and phone number off people-search sites.

People-search sites sell a profile of you: every address you have lived at, your phone numbers, your age and your relatives. You never agreed to any of it. This page walks you through removing yourself, one site at a time, in the order that clears the most ground first.

Eleven opt-outs clear nearly eighty sites, because a handful of parent companies own most of them.

## Why it matters if you run a small business

- **Your home address is probably public.** If you have ever run a business from home, registered an LLC, or pulled a permit, there is a good chance your address is on these sites.
- **Your customers can find it.** So can an unhappy customer, an ex-employee, or a scammer who wants to sound like they know you.
- **Paid removal services mostly do not work.** In a 2024 Consumer Reports test, doing it by hand removed 70% of profiles. The best paid service removed 68%. Most removed far less. This list is the by-hand method, written down.

## How to use it

1. **Open the page.** Download this folder and double-click `index.html`. It opens in your web browser. Nothing to install.
2. **Type your name, city and state.** Then click **Build my list**.
3. **Work top to bottom.** Click each **Opt out** button. It opens that company's own removal form in a new tab.
4. **Check your email.** Many sites send a confirmation link that can take half an hour to arrive. The removal does nothing until you click it.
5. **Tick Done only after you confirm.** The progress bar tracks how many sites you have cleared.
6. **Add the reminder.** Records come back over time. The page makes a calendar reminder to redo the list every six months.

Plan on about an hour the first time and about fifteen minutes after that.

## What it does not do

- **It does not remove you for you.** You fill out each form yourself. That is why it works.
- **It does not send your information anywhere.** What you type stays in your browser. There is no server, no account, no email signup and no tracking. Close the tab and it is gone.
- **It does not remove public records.** Property deeds, voter rolls and court filings are public by law, and they keep refilling these sites.
- **It does not clear you from Google.** Google's own removal tool hides the link, not the page. The page itself stays up.
- **It does not fix your business listings.** Hiding your home address on your Google Business Profile is separate work, and it can cost you local search ranking. Do the personal opt-outs first.
- **It is not legal advice.** It tells you where the forms are and what to expect.

## Need help with the business side?

Spearworks AI helps owner-operated businesses get found by customers while keeping the owner's home address out of it: Google Business Profile, directory listings and local search. Book a free consult at [spearworksai.com](https://spearworksai.com).

## For technical readers

- **One file.** `index.html` holds the markup, CSS and plain JavaScript. No build step, no dependencies, no frameworks. Works opened straight from disk (`file://`) or served by any static host.
- **No network calls.** A Content Security Policy in the page (`default-src 'none'`) blocks every outgoing request the page could make on its own: no fonts, scripts, images, analytics or form posts. The only traffic is what the visitor starts by clicking an outside link.
- **No storage.** Nothing is written to cookies, `localStorage` or `sessionStorage`. Checkbox state lasts only as long as the tab.
- **Calendar reminder.** Built in the browser. The Google Calendar button is a prefilled template link. The `.ics` button is a `data:` URI with an `RRULE` that repeats every six months. Neither contains the visitor's name.
- **Updating the list.** Edit the `BROKERS` array near the bottom of `index.html`. Each entry has a name, the number of sites it covers, a difficulty label, the opt-out URL and a note.
- **Link checking.** Broker sites block automated requests and change their forms without notice. Check links in a real browser, and confirm the page is still the removal form, not a redirect to a search or sales page.

## Sources

- Consumer Reports, *Data Defense: Evaluating People-Search Site Removal Services*, August 2024.
- California Privacy Protection Agency data broker registry, for which companies own which sites.
- Every opt-out flow was walked by hand in September 2026.

## License

- **Code** (HTML, CSS and JavaScript): MIT. See `LICENSE`.
- **Written content** (page copy, broker notes and this README): CC BY 4.0. Reuse it freely, with credit to Spearworks AI and a link to spearworksai.com. See `LICENSE-CONTENT`.
