# Folio Walk launch tracker

A checked box records work verified on the linked draft branch. Public release still requires merging and testing the combined build. See [store and device checks](release.md) for the full procedure.

## 1. Release setup · [PR #13](https://github.com/itstemo/NewTabWikipedia/pull/13)

- [x] Use a provisional independent name and preserve installed identifiers.
- [x] Include privacy manifests and font licenses in both native bundles.
- [x] Inspect an unsigned device archive for matching versions and resources.
- [x] Build a Chrome ZIP, run helper tests and validate ZIP integrity.
- [x] Draft privacy, support and individual enrollment guidance.
- [ ] Confirm name availability and verify the public privacy URL after merge.

## Image sources · [PR #14](https://github.com/itstemo/NewTabWikipedia/pull/14)

- [x] Link Chrome plates and the native zoom viewer to Commons file credits.
- [x] Check thumbnail and original URL handling with Swift and Node fixtures.
- [ ] Confirm credit requirements for each supported license, including widgets.

## 2. Chrome

- [ ] Handle offline startup, retries, overlapping refills and settings changes.
- [ ] Add local saves, recent entries, Previous and section discovery.
- [ ] Exercise the unpacked extension in a clean browser profile.

## 3. iOS reader

- [ ] Keep the restored article stable and reuse fetched candidates offline.
- [ ] Add local saves, history and consistent actions from widget links.
- [ ] Recover after image failures and verify the app on a simulator.

## 4. Widget

- [ ] Resolve exact articles across editions and cache eviction.
- [ ] Verify timeline scheduling, fallback behavior and image budgets.
- [ ] Add compact Lock Screen discovery and test gallery layouts.

## 5. Combined build and publishing

- [ ] Test the combined branches, including both packaged products.
- [ ] Review content suitability, image rights and final disclosures.
- [ ] Enroll as an individual with Apple and the Chrome Web Store.
- [ ] Check real device signing, App Group sharing, widget interactions, accessibility and offline behavior.
- [ ] Prepare screenshots, complete store forms, test via limited distribution and obtain publisher sign-off.

## After launch

- [ ] Compare illustrated layouts and curated topic suggestions with the default feed.
- [ ] Test an optional on-device explanation against source section links, including unsupported languages and devices.
