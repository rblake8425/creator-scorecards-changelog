# Changelog

Every production release of Creator Score Cards, newest first. Entries describe what changed for users and for the reliability of the service. Dates are US Eastern.

<!-- New releases are inserted below this line automatically. -->

## v2.1 · Privacy, legal compliance and SEO rebuild (December 17, 2026)

- Privacy choices: analytics, affiliate tracking and session replay now run only after you opt in, and the browser Global Privacy Control signal is honored.
- Marketing emails are opt-in, and every email has a one-click unsubscribe.
- New accounts confirm they are 18 or older.
- Auto-renewal terms appear beside every subscribe button, every price shown comes straight from billing, and the free trial is 14 days everywhere.
- A copyright page and takedown process for rights holders.
- Fonts and all images are now served by the app itself.
- Terms of Service and Privacy Policy updated.
- Keyword competition score rebuilt from the strength of the channels that actually rank, with the scoring criteria shown.
- More accurate SEO rank tracking and keyword gaps.
- Shorts, long-form and live are identified by one classifier with extra checks, the same way everywhere.
- Comment sentiment now comes from one source across the app.
- Fixed an error that stopped some large reports from loading, and a crash when a page loaded right after an update.
- The in-app changelog now updates automatically with every release.

## v2.0.1 · Decisions API fix (December 13, 2026)

- Fixed AI judging for suggested competitors, Topic Radar relevance and comment sentiment, which were falling back to the older method.

## v2.0 · Channel Cards, Outlier Map, Topic Radar rebuild (December 13, 2026)

- Channel Cards (Elite): a one-page profile of any competitor's last 30 uploads in one format, with snapshots you can compare over time and image export.
- Outlier Map (Elite): every upload plotted against the channel's own typical performance, so breakout videos stand out at a glance.
- Topic Radar rebuilt: outlier scores now measure each video against its own channel, searches are faster and cheaper, and saved searches can be re-run and compared. Pro plans get monthly searches.
- SEO Radar returns far more search suggestions, and keyword reports can now be saved, re-run and compared.
- Suggested competitors are ranked by how closely they match your channel and format.
- Video format (Shorts, long-form, live) now comes only from YouTube's own classification, everywhere in the app.
- More honest numbers: no invented keyword volumes, real comment sentiment counts, corrected milestone projections and upload cadence, and real competitor history in Compare Performance.
- Clearer AI grading for titles and thumbnails on a published 1 to 5 rubric.
- Every metric we calculate is labelled as our own analysis of public YouTube data.
- A short first-visit walkthrough for new users.
- Fairer benchmarks that count each real channel once.
- Terms of Service updated.
- Automated browser testing on every change.

## v1.9 · Nightly competitor tracking and trusted scores (November 30, 2026)

- Tracked competitors now refresh automatically every night, so your competitive view is always current.
- Channel audit scores are calculated entirely from verified data on the server, making them more trustworthy.
- Niche benchmarks load faster.
- Better accessibility: every icon button now has a clear name for screen readers.
- Stricter automated quality checks on every change, plus removal of unused code.
- AI features keep running smoothly after a provider model change.

## v1.8 · Reliability, privacy and smarter AI (November 30, 2026)

- AI features now pick the right model for each task and each plan, which keeps answers fast and costs sustainable. Comment sentiment analysis is more accurate.
- AI answers are cached, so repeat questions come back faster.
- Searches are shared and cached for 24 hours, so common lookups are quicker and use fewer YouTube API calls.
- The app bundle is about a third smaller, so pages load faster.
- Fairer usage limits: hourly caps on AI and search per account, and limits that hold steady even when the YouTube API is under strain.
- Outside services now time out and retry cleanly instead of hanging a page.
- An alert fires when channel data goes stale, so problems are caught before users notice.
- Clearer data-retention rules, with automatic cleanup of stored YouTube data on schedule.
- Channel images load through the app itself, which is faster and more private for users.
- Pricing page limits now match what each plan actually includes.
- Stronger protection for connected-account credentials and sign-in sessions.
- Terms of Service updated.

## v1.7 · Billing and data-integrity hardening (November 29, 2026)

- Hardened billing: subscription changes, cancellations and plan upgrades are handled more reliably. Paid users now change plans through a secure billing portal.
- The cancel screen shows the correct number of days left in a billing period.
- Top Lists and channel comparisons refresh on schedule again.
- Account deletion now removes or anonymizes every piece of a user's data in one step.
- Daily usage limits are enforced exactly, even under heavy simultaneous use.
- Benchmarks and performance snapshots are calculated from verified data on the server.
- A nightly check confirms billing records and account records agree.
- Better error monitoring and a hardened health check.

## v1.6 · Faster audits and saved history (November 29, 2026)

- Every channel audit is now saved, so your dashboard's audit count and Recent Audits stay up to date.
- Channel audits run once per view instead of once per tab, which makes them faster.
- Pages recover on their own after an update instead of showing a blank screen.
- Video thumbnails load reliably everywhere.
- Legal pages read properly on phones.
- Smarter use of YouTube data so channel discovery keeps running all day.

## v1.5 · Account and navigation upgrades (November 29, 2026)

- Edit your profile, verify your account with Google, and set up to three growth goals.
- Breadcrumb navigation makes it easier to find your way back.

## v1.4 · Monitoring, analytics and privacy (November 28, 2026)

- Updated Privacy Policy: clearer disclosure of how Google user data is used, which service providers and AI providers are involved, and how backups are handled.
- Better error monitoring, with a separate staging environment and alerts for scheduled jobs and backups.
- Accurate page-view and checkout analytics.
- Admin traffic reports fixed.
- Backup restore tests now alert on failure.

## v1.3 · On-demand off-site backups (November 28, 2026)

- Admins can trigger an off-site backup on demand and see the result of the last one.

## v1.2.1 · Backup fix (November 28, 2026)

- Fixed a case where the nightly backup could stop early.

## v1.2 · Off-site backups (November 28, 2026)

- Daily off-site backups, with an automatic monthly test that restores them to prove they work.
- Backups expire within 30 days, in line with the Privacy Policy.
- Improved admin health checks for connected YouTube accounts.

## v1.1 · Background job engine (November 27, 2026)

- Background work (refreshes, reports, discovery) now runs in its own dedicated process from a durable job queue, so heavy jobs never slow down the site.
- Accurate API quota tracking across processes.

## Independent infrastructure (November 26, 2026)

- Creator Score Cards moved from its original hosted app builder to its own dedicated server, removing the last outside platform dependency.
- Fixed a burst of repeated requests that could slow pages down.
- Full backups, accurate revenue reporting, and the app's own file storage.
- Updated for YouTube's changes to public view counts.
- Completed a stability and security review.
