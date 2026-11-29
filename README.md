# Project 52: Ironwall — Winter Rebuild V66.8

**Release:** V66.8 Real-Life Transfer, November 29, 2026–February 28, 2027 (92 calendar days).

## Deployment and data safety

This is the PUBLIC GitHub Pages application. It contains no personal photo payload, private restore, personal recovery measurements, or Google Doc identifier. Never commit the separate personal JSON files or private preview to GitHub.

1. On the current live Ironwall site, open Data and export a **complete** backup including photos. Keep it somewhere private. Verify the downloaded file is present. Do this before changing GitHub.
2. Extract this ZIP. Replace the repository's website files with its contents at the root of the existing `main` branch. Include hidden files and the `scripts` and `.github` folders. Do not change the existing GitHub Pages repository path or the application storage namespace. Do not upload the ZIP itself as the website. The GitHub Actions verification workflow runs `npm test`.
3. Open the same live site after GitHub Pages finishes publishing. Use the existing update/reload control if available. Confirm version **66.8** in Data. The approved Nov 29 campaign epoch migrates once; it archives the earlier campaign, preserving historical evidence. If already on the new epoch, it does not reset again.
4. Import the separately delivered **PRIVATE PLAN UPDATE** JSON through Data's import control. It merges the personal plan (including journal archive link, dated recovery benchmarks, and confirmed gift statuses), without replacing active daily logs, photos or accumulated progress. No need to import an emergency restore if the live data is healthy.
5. Set the journal conversation URL in Home > Journal settings. Use your private ChatGPT conversation URL, not a share URL. Open the Google Doc archive and confirm access. Say “save it” in your dedicated journal chat; manually check Journal in Today after the document entry is saved. No automatic Google Docs sync or chat creation is promised.
6. Export another complete backup after confirming the new version and imported plan. Test a reload, journal persistence and a brief airplane-mode reopen on your own iPhone before relying on offline operation.

**Emergency restore:** The separate full restore file is derived from the recovered Nov 18 backup and the approved Nov 29 private plan. It is NOT a fresh copy of your live iPhone. It contains ten photos and historical records; it replaces current state and the photo vault when confirmed. Use only if local records are unavailable, after exporting your current data. Prefer your newest device backup if it is newer. Do not import it routinely.

## Behavior and scoring

Six scored standards; seventh visible journal checkbox is independent. A wall brick requires all six plus a completed honest closeout. Thirteen Saturday review gates use at least five eligible core days, five eligible rehab days, and five eligible training days (within clinical restrictions); the two physical sets may differ. Lapse dates do not count; a lapse breaks the attention streak but does not erase unrelated historical achievement. Earned weekly drops roll forward, one per qualifying week. $1,000 total allocated cap, recorded spending only; banking does not transfer money. Already acquired or banked drops stay recorded even if evidence changes. The seven Scripture verses repeat throughout the challenge. The reset playbook, quiet mode, seven-day comparison, and four-phase real-life transfer plan are separate from reward eligibility. Recovery milestones do not constitute clinical clearance.

## Tests and limitations

Run `npm test` (Node 22 recommended; no packages required). The tests include repository structure/privacy, service-worker lifecycle simulation, date and reward boundaries, strength-entry transaction behavior, migration, journal isolation, Scripture rotation, behavior and transfer evidence. Browser UI checked on a 390 x 844 simulated mobile viewport with an in-memory test adapter because the execution environment blocks HTTP(S) navigation. The real PWA install, iOS storage, external-link handoff, and live deployment still require device acceptance. Calendar links open prefilled events; they do not silently sync. Private backup validation checks SHA-256 integrity, not authentication or encryption. Keep private backups secure.
