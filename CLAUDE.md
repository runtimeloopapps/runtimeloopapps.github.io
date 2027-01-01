# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The static website for RuntimeLoop, a studio making puzzle games and learning apps (the site names no platform or location on purpose: owner, 2026-12-09). It is served by GitHub Pages at `https://runtimeloopapps.github.io/` from the `runtimeloopapps/runtimeloopapps.github.io` repo. Pushing to the default branch deploys the site.

There is no build step, package manager, linter or test suite. Every page is hand-written HTML with inline `<style>`. To preview locally, run `python3 -m http.server 8000` from the repo root and open `http://localhost:8000/`.

## Structure

- `index.html` is the whole studio site on one page (design "D", chosen 2026-12-09). Order: sticky top bar, hero, `#games` heading, then one full-width `<section class="band <app>" id="<app>">` per app in its own colours (text and phone pictures swap sides: `.band.reverse`), `#videos` (trailers; YouTube loads only after a tap, via `youtube-nocookie.com`), `#follow` (6 social accounts, all `runtimeloopapps`), `#about` (three promises), `#test` (tester sign-up by email), `#contact`, footer with all privacy links. JavaScript: footer year and `loadVideo()`.
- No design drafts here: this repo is PUBLIC. The website mockups (A, B, C, D) are kept in the private repo `runtimeloop-studio`, folder `website/studio_website_mockups/` (owner, 2026-12-09). Put future drafts there too, never in this repo.
- `assets/apps/` holds the app icons, screenshots and trailer pictures used on the home page (copies from each app's repo, resized for the web).
- `hatekhori/index.html`, `firefly-sort/index.html` and `arrow-puzzle/index.html` are meta-refresh redirects to `../#<app>`. The app's section on the homepage is its real landing page.
- `hatekhori/privacy-policy.html` is the privacy policy the Google Play listing links to (package `com.runtimeloop.hatekhori`). Its URL must not change. It is standalone, with its own inline styles and a dark-mode palette, and it has a "Last updated" date that should be bumped whenever its content changes.
- `arrow-puzzle/privacy-policy.html` is the privacy policy for Smooth Arrow Puzzle: Tap Away (package `com.runtimeloop.arrowpuzzle`), linked from Google Play and from the game's Settings. Its URL must not change. The game is public on Play since 2027-01-01; its home-page section has the Play badge. Its back link goes to `../#apps`. Its source is `../runtimeloop-arrow-puzzle/docs/store/arrow_puzzle_privacy_policy.html`: keep the two files identical, and change them only together with the game.
- `firefly-sort/privacy-policy.html` is the privacy policy for Firefly Sort: Color Puzzle (package `com.runtimeloop.fireflysort`), linked from Google Play and from the game's Settings. Its URL must not change. The game is public on Play since 2026-12-27; its home-page section has the Play badge. Its source is `../runtimeloop-firefly-sort/store/privacy/privacy-policy.html`: keep the two files identical, and change them only together with the game.
- `assets/` holds shared images. `banner-web.jpg` is the Open Graph/Twitter preview image, referenced by absolute URL in the `<meta>` tags.
- The earlier purple design was kept in an `old-backup/` folder outside the repo; it is not on this machine. The current page reuses its layout, but not its colors.

## Conventions

- Design tokens are CSS custom properties on `:root` in each page. The studio palette (`--bg`, `--accent` blue, `--accent-2` cyan) comes from the logo and banner. Hatekhori has a warm palette of its own (`--paper`, `--marigold`, `--ink`, `--clay`, `--sand`) that is used only inside its app card and on its policy page.
- Fonts come from Google Fonts: Manrope (`--sans`) for Latin text and Hind Siliguri (`--bangla`) for Bangla. Wrap Bangla text in an element with `lang="bn"` and the Bangla font.
- When a game goes public on Play, change its "In testing" chip and "Play it before launch" button to the Play badge (like Hatekhori's).
- To add a new app, follow the pattern: add a full-width band section in `index.html`, add `<app>/index.html` as a redirect to `../#<app>`, and add `<app>/privacy-policy.html` for the Play Store listing.
- The pages already have accessibility features: `aria-labelledby` on sections, `.sr-only`, `:focus-visible` outlines and `prefers-reduced-motion` handling. New markup should keep them.
- Contact email: `runtimeloop.apps@gmail.com`.

## Keep in step with the Hatekhori app

This repo is cloned beside the app at `../hatekhori/` (a separate repo; never merge the two). The Hatekhori card and `hatekhori/privacy-policy.html` state facts about the app, and Google Play's reviewers check the policy against it:

- Section: 50 Bangla letters and English A to Z, numbers 1 to 100, ten short games, ages 3 to 6, works offline, the Play link (`com.runtimeloop.hatekhori`). "No ads" and "No purchases" were removed on purpose (owner, 2026-12-09: a later version may add them).
- Policy (version-wise; text of 2027-01-01): 1.1.0 and earlier have no internet permission, no ads and no data; **1.1.1** contains the Google Mobile Ads SDK switched off (INTERNET + ACCESS_NETWORK_STATE, AD_ID removed), shows no ads and collects nothing; "a later version" shows child-directed Google AdMob **banner ads only** (no full-screen, no rewarded). When the version with ads ships, put its version number in the policy. Android backup may keep a copy of the progress in the parent's own Google account. Also: the `<queries>` explanation, the Parent Zone links behind a parental gate, "Reset progress", what progress is stored, the contact email and package name.

If an app change (new letters, games or features, a permission or dependency, stored data, ads or purchases, age range, email) makes any of this untrue, tell the owner first and name the text affected. Then update the app and this site together, bump the policy's "Last updated" date, and keep `../hatekhori/store/privacy/index.html` identical to the live policy. Push only when the owner says so.
