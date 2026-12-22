Build me a personal app called **Party Pop**.

**Description**
A personal app to track parties I'm interested in or have been to, all in one place. I add an organizer or ticket link, and the app pulls in the event details so I can see what's coming up, compare prices, and jump straight to tickets.

**Functional requirements**

1. Let me add a source by pasting an organizer or ticket URL. Extract each event's name, date and time (in the event's local timezone), location/city, ticket prices and tiers, sold-out status, poster photo, and direct ticket link. Show events as compact cards sorted by upcoming date, with a "Coming up next" hero for the soonest event, search, and filters by city and date. Include an upcoming view and a past view so old events don't flood the main list. Let me manually add or edit an event (including a photo link) if a website can't be read, delete or hide an event so refreshes don't bring it back, and preserve my manual edits when sources refresh.
2. A source link can be a ticket page, an organizer page listing events, an event-collection page, a promoter page, or a social profile like Instagram. Try in order: extract events directly from the page, including ticket tiers that represent passes or individual sub-events (excluding merchandise); follow outbound ticket links from organizer pages and posters to fill in date, venue, city, and prices; for social profiles, save the profile as a source and follow its bio website link as the ticket source — if there are several bio links, pick the ticket/event one and ignore chat-group or newsletter links. If a site blocks fetching or details are missing, never fail silently: keep the source saved, show a clear per-source status for what couldn't be read, keep any partial data, and let me complete it manually.
3. Support event series and weekend passes. A pass appears as one parent card that expands to show its individual events, each with its own date, location, price, and ticket link, without counting the pass and its events as duplicates. Pass children inherit the pass photo. Dedupe must be robust: the same pass or event reappearing under a slightly different name (for example with or without an edition subtitle), or arriving from two different sources, must update the existing entry instead of creating a second card.
4. This is a personal app, so no Favorite / Interested / Going / Attended statuses. Just one check icon to mark "ticket bought," and an icon-only ticket button to save space.
5. Show the party poster photo on each entry, pulled from the source/ticket page and stored by the app so it doesn't break if the source changes, with a playful Sugar Pop placeholder if none is found.
6. Add a visible List | Calendar toggle — not a dropdown. Calendar is a month view with photo dots and bought check badges; tapping a day lists that day's parties, with each individual party inside a weekend pass on its own local date.
7. Always show ticket prices in their original currency. When I tap a non-USD price, show the approximate USD conversion including the exchange rate and its date, and highlight the lowest available price on each card.
8. Put all added organizer and ticket websites in a collapsible Sources section. Include a Refresh all button that manually re-checks every source using the same fallback chain, plus a silent daily refresh. Show when each source was last checked, highlight what's new or changed (with a way to clear the highlights), preserve my ticket-bought marks, photos, and manual edits, and never create duplicates. If a direct fetch fails but the fallback succeeds, the source counts as refreshed — don't leave a stale "couldn't refresh" alert. Removing a source keeps events I marked ticket-bought or added manually.

**Styling**
Sugar Pop: candy pink, lavender, and mint; chunky outlined cards; sticker-style badges; playful but readable. Mobile-first.

**Performance and scale**
Optimize for fast performance and scale so the app stays fast and can handle large entries: server-side search, filtering, and pagination; database indexes on dates and sources; lazy-loaded poster photos; source checks run in the background without blocking the UI; and refresh merges that stay correct with hundreds of sources and events.

**Data durability — remember everything, lose nothing**
Store all sources, events, passes, ticket tiers, poster photos, ticket-bought marks, manual edits, and hidden events in a persistent database — never in-memory or browser-only storage. Data must survive app restarts, updates, and redeploys. Past events stay in the past view for 6 months after they end, then move automatically to an archive: excluded from the main list, calendar, and default search so the app stays fast, but still stored, searchable in the archive, restorable, and included in the export backup. Never hard-delete an event automatically — permanent deletion only happens when I explicitly delete it from the archive. Sources are never archived or removed automatically. A failed or partial refresh must keep the last good data and never wipe or shrink what was already saved; merges are all-or-nothing per source so a crash mid-refresh can't corrupt or lose events. Add an export/import backup (one JSON file with sources, events, and marks) so I can move or restore my data myself.

**Design review — at least 2 performance rounds before calling it done**
Round 1, before building the UI: review the design for performance — data model, indexes, pagination, background refresh, photo storage, and caching — and fix anything that would slow down with large entries. Round 2, after the app works with the example sources: load-test it with a large synthetic dataset (at least 100 sources and 5,000 events, kept out of my real data), measure list load, search, calendar, and refresh-merge speed on a mid-range phone profile, fix the bottlenecks you find, and re-measure. Report what each round found, what you changed, and the final timings. Don't call the app done until both rounds pass.

**Examples — seed these as my starting Sources and run a first check on each**

- https://whitepartybangkok.com/ — organizer homepage, mostly poster images; follow its ticket link to get the weekend pass, individual parties, tiers, and prices (exclude merchandise)
- https://www.instagram.com/unleashbkk/ — social profile with several bio links; follow the ticket link, ignore the chat-group link
- https://glossmagazine.net/glosspresents/ — organizer page of poster images linking out to Eventbrite; follow those links for dates, venues, and prices
- https://www.circuitmom.com/events — organizer events listing linking out to a ticket site; follow the outbound event links
- https://www.instagram.com/dad_sf/ — social profile; resolve it through the bio website link
- https://www.eventbrite.com/cc/afterglow-parties-79629/ — an Eventbrite collection page with many past editions; import the upcoming event(s) and keep past editions out of the main list
- https://www.instagram.com/mull.party/ and https://ra.co/promoters/120252 — the same promoter on Instagram and Resident Advisor; add both sources but dedupe so the same party never appears twice
- https://www.instagram.com/daytimerealness/ — social profile whose bio link is a single Eventbrite ticket page; import that event, and don't invent future dates for its recurring schedule

**Before you call it done, verify against the examples and report per source**
Each seeded source either shows its upcoming events with poster, date, venue/city, prices, and ticket link, or shows a clear status explaining what couldn't be read. Confirm: no duplicate cards (including the same party from two sources and a pass under a name variant), the weekend pass expands to its individual parties, Calendar shows pass parties on their own dates, tapping a non-USD price converts to USD, Refresh all preserves ticket-bought marks without creating duplicates or leaving a stale failure alert, and all data is still there after an app restart. Include the 2 performance-review rounds and their timings in your report.
