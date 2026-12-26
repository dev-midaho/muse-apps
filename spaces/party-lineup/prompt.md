Build me a personal app called **Party Lineup** (display name and page title):
- A party tracker where I add an organizer or ticket link.
- The app pulls in the event details — poster, date, venue, ticket tiers and prices.
- So I can see what's coming up, compare prices, and jump straight to tickets.

**Functional requirements**

1. **Sources by link**
   - Add a source by pasting a URL: ticket page, organizer listing, event collection, promoter page, or social profile.
   - Extract each event's name, date/time (event's local timezone), venue/city, prices/tiers, sold-out status, poster photo, and ticket link.
   - Fallback chain, in order:
     - Extract directly (tiers can be passes or sub-events; exclude merchandise).
     - Follow outbound ticket links from organizer pages and posters.
     - For social profiles, follow the bio website link — if several, pick the ticket/event one, ignore chat-group/newsletter links.
     - On later refreshes, extract the remembered ticket URL directly first, skipping the profile → bio-link hop; re-check the bio link only on failure, when no upcoming parties are found, or weekly.
   - Never fail silently: keep the source saved with a clear status, keep partial data, let me complete it manually.

2. **Passes and dedupe**
   - A pass is one parent card expanding to its individual events (own date, venue, price, ticket link; children inherit the pass photo only when they have no poster of their own).
   - Parties sold separately from a pass are standalone cards.
   - Dedupe robustly, pass children included:
     - Same event under a name variant, from two sources, or in the same time slot updates the existing card.
     - Name matching covers short/prefixed variants (e.g. "ROAR" vs "ROAR – Thursday Opening Party", "Masterbeat: Cruise" vs "CRUISE") with same ticket/date/time safeguards so distinct parties never merge; duplicate pass parties (including name variants) auto-merge on refresh so they can't return.
     - Combined vs per-tier pass groupings reconcile, a shared party can belong to multiple passes, and a name-only placeholder is absorbed into its complete counterpart, never left as a "Date TBA" duplicate.
     - Dateless re-extraction never downgrades known dates/prices.
   - On a complete extraction, retire stale rows the source no longer lists — but never retire bought, bookmarked, manual, hidden, or past rows.
   - Partial sources may retire stale duplicates only with guards; a count-drop sanity check stops a bad/truncated refresh from deleting real cards, and bought/manual/bookmarked/hidden pass parties are protected.
   - A pass must never be parented to its own duplicate — no parent cycles that hide a party from Upcoming.
   - Shared pass nights stay attached to the visible/bookmarked pass; a hidden pass keeps only its exclusive nights.

3. **Cards and views**
   - Compact cards sorted by upcoming date: portrait poster (natural ratio, stored by the app), name, date/time, venue/city, ticket tiers (requirement 9), badges (NEW for parties first seen in the last 7 days, PASS + party count, sold-out).
   - A refresh change in the last 7 days (date, venue, city, or price) gets a quiet "Updated" marker — small gray text with a tiny dot, no colored pill — with a "Clear new / updated highlights" control. A NEW party never also shows Updated; one freshness marker at a time.
   - A party's own poster is never overwritten by pass artwork.
   - Missing or dead posters auto-repair on refresh: if a saved poster URL no longer loads, fall back to the ticket page's own share image (og:image) or other ticket-page artwork, store the repaired poster in the app, and backfill existing cards; honest placeholder when none exists anywhere — never invent one.
   - Each card shows the ticket host as text (e.g. sickening.events); the ticket button opens the link — no separate copy-link button.
   - Upcoming / Past / Archive views with counts.
   - "Load more" accumulates into the list instead of replacing it.

4. **Coming up next spotlight**
   - The soonest eligible event is a regular card in a gradient frame with soft glow and a tilted bright-pink "Coming up next" sticker/tag; the frame border is the same thickness on all sides (top, bottom, and sides).
   - Never crop portrait posters into a landscape hero.
   - Keeps all controls (bookmark, ticket button, Edit, Hide).
   - Hiding it (not interested) promotes the next party.
   - A spotlight pass expands in place instead of repeating below.
   - Multi-day passes stay in Upcoming/bookmarked until they end; the spotlight skips bought, sold-out, and already-started parties.

5. **Collapsed search & filters**
   - View tabs, search, and city/date filters behind one button labeled with view + count (e.g. "Upcoming (11) · Search & filters"), with active-filter badge and clear button.
   - Inside:
     - Bookmarked (count) and Hidden (count) toggles.
     - City filter full-width on its own row, offering only cities with matchable cards.
     - Dates as one full-width Dates button (single calendar icon) showing the selected range (e.g. "Dec 29 – Jan 2, 2027"); tapping opens From/To stacked full-width with Clear/Done — From/To can never invert.
   - Search text is literal, never SQL wildcards (%, _ match themselves), and search input is debounced.

6. **List | Calendar toggle** (visible, not a dropdown)
   - Month view with photo dots, bookmark icon marks, month navigation.
   - Tapping a day lists that day's parties, pass parties on their own local dates.
   - Hidden parties and children of hidden passes never appear unless the Hidden toggle is on.

7. **Personal controls**
   - No Interested/Going/Attended statuses, and no bought-check button in the UI.
   - One icon mark on every card, spotlight, expanded pass party, and calendar day card: a bookmark (want-to-buy list), plus icon-only ticket button, Edit and Hide.
   - No BOOKMARKED text label or badge — the filled icon alone shows the state.
   - Bought is an agent-only server-side mark with no UI button, so Muse can mark a party bought after buying it in chat, which clears its bookmark.
   - Expose the bookmarked list as a readable data action (ticket links, tiers, promo flags) so Muse can read it and buy in chat:
     - A bookmarked pass plus its bookmarked parties count once; bought parties and parties inside a bought pass are excluded.
     - Checkout to the final total.
     - I approve payment.
     - The ticket site emails the receipt/ticket.
     - Then Muse marks it bought — never auto-buy.
   - Hide is reversible via the Hidden toggle (only hidden parties, each with Unhide); hidden parties stay out of Upcoming/Past/Archive/calendar/search unless it's on.
   - Hiding keeps the bookmark; unhide restores it.
   - Manual add/edit (name, date/time, venue, city, price, ticket link, photo link):
     - The edit form edits the full tier list instead of wiping tiers.
     - Validate dates/times/prices/URLs and imported backups before saving.
     - Editing never locks untouched fields against refresh.
     - Hide/delete so refreshes don't bring events back.
   - Bookmarks, manual edits, photos, and hidden events survive refreshes, dedupe, and export/import.

8. **Promo chip**
   - Unleash BKK and Gloss Magazine events show a "Promo: MANDJ" chip (my promoter code); tap copies it with a "Copied" confirmation. If no promo code is available for a party, don't show a promo chip at all — no empty or placeholder chip.
   - It's a dashed coupon — the one exception to the no-dashed-borders rule:
     - Light gray background, dark text, charcoal dashed border.
     - Border turns solid briefly while showing "Copied", in both themes.
   - Matched by organizer source, so future events get it automatically and other cards stay clean.
   - Show in list, spotlight, and calendar day views.

9. **Prices and USD**
   - Show every ticket tier still available first, then the one highest-priced sold-out/unavailable tier at the bottom of the tier list (struck through, marked "Sold out") so I can see how much the price has jumped; other sold-out tiers stay hidden.
   - Applies everywhere: spotlight, list, expanded pass parties, calendar day view.
   - Refreshes keep sold-out tiers still listed on the ticket page; a tier removed from the page entirely is not kept as price history.
   - Tiers render as Soft Blocks: borderless soft-tinted rounded rectangles — all available tiers the same light green, the sold-out tier light gray.
     - No pills, no dashed borders, no tap behavior; prices read as info, not buttons.
   - USD conversion shows automatically on load as plain colored text beside each non-USD tier ("≈ $261", whole dollars).
     - Rate fetched once per currency and cached daily.
     - Rate + date shown once under each card's prices.

10. **Map links**
    - Venue lines are tappable (pin, dotted underline, navigation arrow) opening a Google Maps search for venue + city.
    - Applies on cards, spotlight, pass parties, and calendar day view.

11. **Add panel and refresh**
    - Header icon buttons (theme, Refresh, +) are icon-only, no text labels underneath.
    - The + button opens an "Add to Party Lineup" panel under the header:
      - Source-link entry.
      - "Add party manually" button.
      - The full Sources list (label, status, event count, resolved ticket link, last-checked, per-source refresh/remove).
      - Export/import backup.
      - No Sources section buried at the bottom.
    - Refresh all re-checks every source via the fallback chain, plus a silent daily refresh.
    - Never duplicate; fallback success counts as refreshed (no stale "couldn't refresh" alert).
    - Removing a source keeps bookmarked/manual events (and server-side bought state).
    - During Refresh all:
      - Sources pull in batches of 4 (e.g. 12 sources = 3 batches, progress stepping 0/12 → 4/12 → 8/12 → 12/12 with "Batch X of 3"), and the list updates once per batch.
      - Progress is a floating pill under the header that stays for the whole run — checked/total count and progress bar, no per-source list.
      - List stays on screen, never blanks to "Loading parties…" during sync; updates swap in place preserving scroll position and expanded passes.
      - Refresh icon spins only while a sync is really in flight and can't be double-tapped.
    - Manual syncs have a 5-minute cooldown stored server-side:
      - Repeat taps within it start no checks and show "All caught up ✨ Parties don't update that often — try again in X min".
      - The daily silent refresh, per-source refresh, and a new source's first check are unaffected.
    - Sync must never spin forever:
      - Claim each source check atomically with a unique per-attempt key, so background-task dedupe never swallows a re-check marked "checking".
      - Refresh merges are serialized (lock/queue); stale/superseded checks never merge, and only current-source events get linked to that source.
      - Completion settles the source to done/partial/error.
      - Each source check times out after 3 minutes: it settles keeping last good data and late results are dropped. (Separate from the 5-minute manual-sync cooldown and 5-minute stuck-check recovery, which stay the same as each other.)
      - A check claim that never settles at all auto-recovers after 5 min (the same duration as the manual-sync cooldown) keeping last good data.
    - Every sync run logs total/per-batch/per-source durations and the path taken; expose a sync-log data action so Muse can read a plain diagnostic summary (slowest source, timeouts, likely fix).

**Design**
- Sugar Pop: candy pink, lavender, mint; chunky outlined cards; sticker badges; playful but readable.
- "Ticket Sweep" background:
  - Layered big rounded ticket-shaped rectangles sweeping diagonally from the corners (nine or so).
  - Smaller tickets along the edges, rings and sparkles.
  - Fixed behind the scrolling list.
- No dashed-border designs anywhere except the promo coupon (requirement 8).
- Light/dark toggle (moon/sun) next to Refresh:
  - Light = pink Sugar Pop on pale pink.
  - Dark = purple shapes and accents on dark gray, with all borders white (cards, buttons, chips, inputs, posters, calendar) so they stay visible — only the promo coupon keeps its charcoal dashed border on light gray.
  - Remember the choice, else follow system.
  - When set to follow system, track system theme changes live.
- Mobile-first, big tap targets; background never fights the cards.

**Performance and durability**
- Fast at scale: server-side search/filter/pagination, indexes on dates and sources, lazy posters, background source checks, correct merges with hundreds of sources/events.
- Persistent database only — sources, events, passes, tiers, posters, bookmarks, edits, hidden events survive restarts, updates, redeploys.
- Past events archive automatically after 6 months:
  - Out of main list/calendar/default search.
  - Still stored, searchable in Archive, restorable, in the export.
  - Permanent deletion only by my explicit action.
  - Sources never auto-removed.
- Failed/partial refresh keeps last good data; per-source merges are all-or-nothing.
- JSON export/import backup of sources, events, tiers, posters, bookmarks, hidden state, and bought state as `party-lineup-backup.json` (old Party Pop backups still import).

**Verification — performance, edge cases, and race conditions**
- Before calling it done, run an explicit verification pass covering:
  - **Performance — 2 rounds:**
    - Round 1 before UI: data model, indexes, pagination, background refresh, photo storage, caching.
    - Round 2 after examples work: synthetic load test (100+ sources, 5,000 events, kept out of real data); measure list/search/calendar/refresh-merge on a mid-range phone profile; fix bottlenecks, re-measure; no perceptible delay on real data.
  - **Edge cases:** empty/past-only sources, missing posters/prices/dates, sold-out-only tiers, name variants, pass children sold separately, hidden/bookmarked/bought combinations, bad or truncated refresh data, invalid manual input and imports.
  - **Race conditions:** overlapping refreshes, double-tapped sync, per-source refresh during Refresh all, stale/superseded checks finishing late, edits/bookmarks/hides made while a sync is in flight, and merges running concurrently — none may duplicate, resurrect, or lose data.
- Fix what the pass finds, re-verify, and report findings, changes, and final timings per area.

**Examples — seed as starting Sources, run a first check on each**
- https://whitepartybangkok.com/tickets/ — states pass inclusions vs separately-sold parties; follow ticket link for dates/venues/tiers/prices, exclude merchandise; separately-sold parties are standalone
- https://www.instagram.com/unleashbkk/ — several bio links; follow the ticket link, ignore the chat-group link
- https://glossmagazine.net/glosspresents/ — poster images linking to Eventbrite; follow for dates/venues/prices
- https://www.circuitmom.com/events — listing linking out to a ticket site; follow outbound links
- https://www.instagram.com/dad_sf/ — bio link
- https://www.eventbrite.com/cc/afterglow-parties-79629/ — collection with many past editions; import upcoming only
- https://www.instagram.com/mull.party/ and https://ra.co/promoters/120252 — same promoter, both sources, never duplicate the party
- https://www.instagram.com/daytimerealness/ — bio link is one Eventbrite page; import it, no invented recurring dates
- https://winterparty.com/2027/events.html — festival listing; follow outbound ticket links
- https://purplefoundation.org/tickets — organizer tickets page
- https://ricsenapresents.com/#upcoming — upcoming-events section; follow outbound ticket links

**Verify checklist — the item list for the verification pass above, report per source**
- Each source shows upcoming events (poster, date, venue/city, price, ticket link) or a clear status.
- Confirm:
  - No duplicates (name variants, two sources, pass children, same-slot, no "Date TBA" placeholders).
  - Stale rows retire without touching bought/bookmarked/manual/hidden/past.
  - Pass expands to exactly its included parties; separately-sold stand alone.
  - Every available tier first (all the same light green), then the one highest-priced sold-out tier at the bottom in light gray, struck through (other sold-out tiers hidden; a tier removed from the ticket page is not kept), as Soft Blocks with plain-text USD automatic on load, prices not clickable.
  - No pass is parented to its own duplicate (no cycles hiding a party from Upcoming); shared nights stay with the visible/bookmarked pass, a hidden pass keeps only exclusive nights, and duplicate pass parties auto-merge on refresh.
  - Bookmark-only mark everywhere, with no bought-check button and no BOOKMARKED label.
  - Bookmarked filter works; Muse marking bought server-side clears the bookmark.
  - Bright-pink "Coming up next" tag, quiet gray "Updated" marker, uncropped spotlight poster with working Hide.
  - Hidden toggle + Unhide work, and hidden parties (and hidden-pass children) stay out of views/calendar/search.
  - Missing/dead posters backfill from the ticket page's share image (og:image) or artwork and display; honest placeholder otherwise.
  - Filters start collapsed; Dates is one range button (From/To can't invert); city filter full-width with only matchable cities; search treats %/_ literally.
  - Load more accumulates; data survives restart.
  - Promo coupon per requirement 8; no other dashed borders.
  - Venue lines open Google Maps; editing edits the full tier list, validates input, untouched fields still refresh.
  - Hiding keeps the bookmark and unhide restores it; spotlight skips bought/sold-out/started; multi-day passes stay in Upcoming until they end.
  - Dedupe unit tests cover name variants and pass groupings.
  - + panel manages sources/manual events; header buttons icon-only.
  - Refresh shows the floating progress pill (batches of 4, count + bar, no per-source list), list never blanks, scroll/expanded passes preserved, bookmarks preserved, no stale alert.
  - A source check past 3 minutes settles keeping last good data with late results dropped; the sync-log action returns a readable diagnostic summary.
  - Repeat tap within 5 minutes shows the "All caught up ✨" cooldown label and starts no checks.
  - A stuck check auto-recovers keeping last good data.
  - Both themes render Ticket Sweep readably; dark borders white; follow-system tracks OS theme changes.
- Include the performance / edge-case / race-condition verification results with timings.
