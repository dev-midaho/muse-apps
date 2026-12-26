# Party Lineup 🎉

A personal party tracker built with Muse. Paste an organizer or ticket link and Party Lineup pulls in the event details — poster photo, date, venue, ticket tiers and prices — so you can see what's coming up, compare prices, and jump straight to tickets.

![Style](https://img.shields.io/badge/style-Sugar%20Pop-ff8fab)

<img src="https://raw.githubusercontent.com/dev-midaho/muse-apps/1e6e193ce8555d23fc15664e048f8d4adab91176/spaces/party-pop/preview.jpg" alt="Party Lineup light mode (pre-rename screenshot)" width="300"> <img src="https://raw.githubusercontent.com/dev-midaho/muse-apps/1e6e193ce8555d23fc15664e048f8d4adab91176/spaces/party-pop/preview-dark.jpg" alt="Party Lineup dark mode (pre-rename screenshot)" width="300">

*Light mode: pink Sugar Pop. Dark mode: purple on dark gray. Both over the layered Ticket Sweep background. (Screenshots predate the Party Lineup rename and latest spec.)*

## What it does

- **Add by link** — ticket pages, organizer listings, event collections, promoter pages, and Instagram profiles all work as sources, with a fallback chain that follows outbound ticket links and bio links
- **Weekend passes** — one expandable card per pass with each included party inside; separately-sold parties stand alone
- **Coming up next spotlight** — regular card, full portrait poster, gradient frame and sticker, with its own Hide button
- **Poster photos** on every entry, stored by the app
- **Collapsed search & filters** — events first, controls behind one button with an active-filter badge
- **List | Calendar toggle** — month view with photo dots; pass parties land on their own dates
- **All available ticket tiers** — plus the highest-priced sold-out tier struck through, so you can see the price jump; automatic plain-text USD conversion on load
- **Promo coupon** — dashed "Promo: MANDJ" tap-to-copy chip on Unleash and Gloss cards
- **Map links** — tap a venue to open it in Google Maps
- **Bookmark want-to-buy list** — icon-only, no bought-check button or status clutter; Muse can buy bookmarked tickets in chat with your payment approval, never auto-buy
- **Refresh all with a floating progress pill** (sources in batches of 4, list never blanks, no per-source list) **+ silent daily refresh**, a 5-minute manual-sync cooldown, quiet "Updated" markers, no duplicates
- **Hidden view** — hide parties you're not interested in, unhide them anytime from Search & filters
- **Light/dark mode** — pink Sugar Pop by day, purple on dark gray by night, over a layered Ticket Sweep background
- **Data that sticks** — persistent storage, archive after 6 months, JSON export/import backup (`party-lineup-backup.json`; old Party Pop backups still import)

## Build your own

Copy everything in [`prompt.md`](prompt.md), paste it into Muse, and swap the example links for your own party links. Muse builds your version as a Space.

The example links in the prompt are the parties I actually go to — White Party Bangkok, Unleash BKK, Gloss Presents, Circuit Mom, DAD SF, Afterglow, MÜLL, Daytime Realness, Winter Party, Purple Foundation, and Ric Sena Presents — because each one breaks a naive prompt in a different way: poster-only pages, bio links, collections full of past editions, the same promoter on two platforms. The prompt includes the fallback chain that handles all of them, plus performance criteria, a 2-round design review, and a verification checklist.

## The story

My first prompt failed on real party links. This is the version after fixing it — which turned out to be the better story anyway.
