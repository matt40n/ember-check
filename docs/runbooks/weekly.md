# Weekly check (≈ 20 minutes, fire season only)

The bots do the routine work. This is what's left for a human.

1. **Open issues labeled `bot`.** Each lists orders that failed or warned verification, with the reason.
   For each order: open the source link → find the current order → edit its entry in
   `src/data/restrictions.ts` → `bun run build && bun run check-exhibits` → push to main. Close the issue.
   **A cloud routine does this step first.** When the bot opens or comments on a `bot` issue, a claude.ai routine
   ("Ember Check: handle verify-bot issues", in Matt's claude.ai/code/routines) reads the sources, edits the entry,
   runs build and verify, pushes to `main`, and comments on the issue with each decision and its source sentence.
   It closes the issue only when everything it named was resolved; otherwise its comment says what is left for a
   human. It ignores the Saturday Facebook reminder, and it exits at once when the newest activity on the issue is a
   human's comment, so replying on the issue does not start it again. Check its run log if an issue sits untouched.
2. **Open issues labeled `field-report`.** Someone saw a sign or was told something that disagrees with the map.
   Trust signs over the map; if it's a site-specific quirk, add it to that jurisdiction's `siteNotes`.
   **Season closing dates:** a campground with a Recreation.gov calendar (even for part of its sites) gets its
   closing date from that calendar — `enrich-ridb` reads the last bookable night, and a few days early beats a
   wasted trip. Write a sign's date into `siteNotes` only for first-come, first-served campgrounds that have no
   calendar (Lassen's Big Pine and Cave, Oct 2026), and drop the note once something online carries a date.
3. **Glance at `public/status.json` on the live site** (`/status.json`): `expiringWithin14Days` is what will
   change next. Most orders are rescinded early after the first sustained rain — from late October, expect
   rescission notices rather than replacements.
4. **Nothing to do?** Then there's nothing to do. Don't bump `DATA_VERIFIED_ON` by hand — the verify bot does
   it when every order passes.

## The notice says the change happens on a future date
Agencies usually announce a lift or a new stage a day or two ahead ("lifted effective Friday"). Don't flip the
entry early and don't leave it for later — schedule it:
- Keep the entry's own fields as **today's** rules.
- Point `sourceUrl` (and `noticeUpdated`) at the notice that announces the change; the old page is usually
  already gone, and this keeps the bot passing.
- Add `scheduled: { on: 'YYYY-MM-DD', summary: 'Fire restrictions lift', change: { … } }` with the fields that
  change. Set a field to `undefined` to drop it (`developedSitesListed`, `orderNumber`, `wildernessExempt` when an
  order is lifted). Shasta-Trinity on Oct 1, 2026 is the model entry.
- The app applies it at midnight Pacific on that date, in the visitor's browser (`src/lib/scheduled.ts`). Until
  then every panel, list row and campground card shows it under **Upcoming**.
- `status.json` lists `scheduledChanges`. Once one is `inEffect`, fold `change` into the entry and delete the
  `scheduled` block at the next weekly pass. Nothing breaks if it waits.

Sign-reported season dates go in `siteDates` (structured, feeds the planner), with a short `siteNotes` line for the card. The planner reads `scheduled` and `expires`; nothing else is needed for it to work.

**Upcoming dates go everywhere.** Any opening, closing or rule change we know about must show on every place it
affects, because people plan trips around it. Dated facts flow through `src/lib/upcoming.ts` (scheduled changes,
order end dates, Recreation.gov closing and reopening nights); add a new kind there rather than burying it in notes.

## If the verify bot itself is broken
`bun run verify --stamp` locally, push, and read the failing workflow run. It's almost always an agency
page redesign that broke `pageUpdatedOn()` in `scripts/verify-orders.ts` or `alertCards()` in `src/lib/alerts.ts`.

## "Newer fire alerts since …" / "alerts index not checked"
Both come from the forest's **alerts index** (`fs.usda.gov/r05/<forest>/alerts`), which every USFS entry is
checked against — including the ones whose source is a rescission news release, since that is where a
restriction that comes back after a dry spell will be posted.
- **Newer fire alerts:** the index lists a fire-restriction alert (campfire, fire restriction, Stage 1/2, fire
  ban, restrictions lifted or rescinded) that starts after the entry's `effective` date (or after its last
  human verification, whichever is later) and isn't the entry's own `sourceUrl`. Road, trail and fire-area
  closures are ignored. Open the alert; if it changes the rules, update the entry and point `sourceUrl` at it.
  If it doesn't, set `verifiedOn: V` and the warning stops — the same acknowledgment the news-release watch uses. A district entry (Humboldt-Toiyabe's Carson and Bridgeport) skips alerts
  that name only other ranger districts.
- **Alerts index not checked:** the page loaded but no alerts could be read from it, so the forest redesigned the
  page and nothing is watching for new restrictions. Every USFS entry warns at once. Save the page over
  `src/lib/__fixtures__/usfs-alerts-index-shasta-trinity.html`, get `bun test` passing again, and fix
  `alertCards()` in `src/lib/alerts.ts`. (The old check failed silently this way from the 2026 redesign until Oct 1.)

## Write every entry out in full — never generate one from a loop
`verify --stamp` bumps `verifiedOn` by rewriting `src/data/restrictions.ts` as *text*, anchored on the literal
`id: '<id>',`. An entry whose id is built at runtime (``id: `calfire-${code}` `` in a `.map()`) has no such text,
so the rewrite matches nothing and the entry keeps its old date forever while the run still reports it as passing.
That is how the 11 CAL FIRE units went stale for 11 days (issue #9) — the workflow was green the whole time.
Share prose between similar entries with a `const`, not by generating the entries. The bot now fails the run and
names any passing entry it could not stamp, so this can't rot silently again.

## "The park removed its fire alert" / "posted a fire alert" / "BLM California's status page changed"
These come from each entry's **live status channel**, not its source page. Agencies rarely announce a lift: the
July news release stays posted, and the restriction just disappears from the park's alert banner (Lassen
Volcanic, Sep 3, 2026) or from the field office's section of BLM California's
[fire-restrictions page](https://www.blm.gov/programs/public-safety-and-fire/fire-and-aviation/regional-info/california/fire-restrictions).
- **Alert removed:** check the park's Alerts & Conditions page. If nothing replaced it, set `stage: 'none'` with
  the park's standing rules (usually fires only in campground rings), `confidence: 'medium'`, and a note saying
  there was no rescission notice. Lassen Volcanic and Lava Beds are the model entries.
- **Alert posted or changed:** the alert text is in the issue. Transcribe it. Park alerts are often the only
  place a restriction appears (Whiskeytown's 2026 burn ban never had a news release).
- **BLM section changed:** re-read that office's section. A lifted order usually shows up as a new "BLM lifts…"
  link or a shorter "Current Restrictions in Place" list.
- **Some parks announce a lift only on social media.** Whiskeytown ended its 2026 ban in a Facebook post on
  Sep 24, 2026 ("ends Friday, September 25") and left the "Wood & Charcoal Burn Ban" alert in its feed for weeks
  afterwards, so the bot saw nothing. The bot cannot read Facebook. During the weekly pass, glance at the Facebook
  page of each NPS unit the map shows at Stage 1 or higher (Whiskeytown: facebook.com/WhiskeytownNationalRecreationArea;
  Lassen Volcanic, Lava Beds and Point Reyes have pages too) and record what you find with the post date. The bot prints these links under **Check by hand** in every issue it opens, and on Saturdays with nothing else to report it comments on `Ember Check: weekly manual checks` while any NPS unit is restricted. Add a park's page with `alsoCheck` on its entry.

Use `verifiedOn: V` on the entries you edit; the next verify run accepts their new fingerprints.

## If the fingerprint check nags on a page whose fire text did not really change
`bun run verify --rehash` rewrites every entry's `pageFireHash` and `statusHash` from the current pages (verifiedOn untouched). Do this only after reading the flagged pages.

**Changing the fingerprint recipe** (what `fireSentences`/`fireTextHash` in `src/lib/fingerprint.ts` look at — `bun test` covers it): bump `FINGERPRINT_VERSION` in the same commit. Stored hashes from an older version are re-seeded silently; without the bump every entry warns on the next run (issue #6 was exactly that).

## USFS pages the bot can't read (since Dec 2026)

fs.usda.gov answers the bot's user-agent with 403, while a normal browser still gets the page. The verify script marks those entries SKIP: no issue and no routine run, and `verifiedOn` is left as it is. Ten days after an entry's `verifiedOn`, the SKIP becomes a WARN and an issue opens. Read each listed source page and the forest's alerts index in a browser, set `verifiedOn: V` on the entries that are still accurate, and push. That leaves four days before the map would show them as Unverified.
