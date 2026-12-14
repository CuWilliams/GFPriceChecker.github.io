# Changelog

Release history for the **GF PriceChecker website** ([gfpricechecker.com](https://www.gfpricechecker.com)).

Changes to the iOS app are tracked separately in the [app repository](https://github.com/CuWilliams/GFPriceChecker).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Versioning

The site is a continuously deployed static site: every merge to `main` is live within a minute or two. Tags mark meaningful states rather than deployments.

- **Minor** (`1.1.0` → `1.2.0`) — a content release: new pages, a substantive rewrite, or a new site feature.
- **Patch** (`1.2.0` → `1.2.1`) — corrections, copy fixes, dependency-free housekeeping.
- **Major** — a redesign or a change in what the site is for.

Routine blog posts and announcements are content edits, not releases, and don't get tags.

To cut a release: move the `[Unreleased]` entries below into a new version heading, then tag `main` and publish a matching GitHub Release so the two don't drift apart.

```
git tag -a v1.3.0 -m "Short description of the release"
git push origin v1.3.0
gh release create v1.3.0 --title "v1.3.0 - Short description" --notes-file <notes>
```

---

## [Unreleased]

The site is retired at the end of December 2026: the gfpricechecker.com domain is not renewed
past December 29, GitHub Pages is turned off, and the repository is archived as a record.

GF PriceChecker is no longer in development. Budget 2026 proposes a flat $1,000 celiac claim
under the Medical Expense Tax Credit, which removes most of the record-keeping the app was built
for. The site now records that, rather than promoting a coming release. A change in what the site
is for, so these entries suggest **2.0.0**.

### Added
- The blog post "A Good Day" and announcement 4, on the Budget 2026 measure and the end of the
  app's development.
- Caption tracks for the three walkthrough videos. Each `<video>` on the features page has a
  `<track kind="captions">` loading a `.vtt` of the same captions that are burned into the
  video, written by the app's demo pipeline alongside it
  ([#20](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/20)).

### Changed
- The status banner reads "GF PriceChecker is no longer in development, and this site closes at
  the end of December 2026." with a link to the announcement (state `maintenance`). Announcement
  4 says the same, and that the domain and support email stop working with it.
- The home page hero says the app is no longer in development, and the Celiac Canada advocacy
  card now covers the Budget 2026 flat claim and that it isn't law yet.
- The beta page is a closed-beta notice: no TestFlight link, export advice for existing testers,
  and a link to the open-source code. The features page's beta call to action now points to the
  code on GitHub.
- FAQ 2 mentions the proposed flat claim; FAQ 7 asks "Is the app still available?" and answers
  no.
- Ten carousel screenshots (slides 2–4 and 6–12: onboarding, pair review, receipt detail and
  verification, product detail, Library, export and the dashboard) are cut from the app's
  scripted demo pipeline, from the same build and data as the videos
  ([#17](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/17),
  [CuWilliams/GFPriceChecker#98](https://github.com/CuWilliams/GFPriceChecker/issues/98)). The
  product screens now lead with the size-adjusted differential. The ten files total 1.6 MB, down
  from 7.2 MB.
- The launch screen screenshot (carousel slide 1) shows the app's GF monogram in place of the
  retired wordmark, matching the app's change in
  [CuWilliams/GFPriceChecker#100](https://github.com/CuWilliams/GFPriceChecker/issues/100).
- The status banner reads "Build 11 is on TestFlight!" It still said build 8.
- The status banner's text lives only in `data/status.json`. Six pages each carried a hardcoded
  fallback ("Beta Testing! Join our TestFlight beta program.") for before JavaScript ran, which
  had to be edited by hand alongside it and had already drifted once ("Coming Soon!" on five of
  six pages). Each page now holds an empty placeholder that keeps the banner's line while the
  file loads, so the page doesn't jump, and the banner is hidden if the file fails to load
  ([#18](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/18)).

### Removed
- `CNAME`. The custom domain goes with the registration, and the site with it.
- The unused `.beta-steps` and `.beta-focus-list` styles. Their only user, the beta page's
  join steps and testing focus list, went with the closed-beta notice.
- The unused `.media-note` style. Its last user, the carousel's note, went with the new
  screenshots.

## [1.3.0] - 2026-10-31

New walkthrough videos from the app's scripted demo pipeline, and the app's GF monogram across the site ([#19](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/19), [#25](https://github.com/CuWilliams/GFPriceChecker.github.io/pull/25)).

### Changed
- The three walkthrough videos now show the current build. They are generated by the app's
  scripted demo pipeline
  ([CuWilliams/GFPriceChecker#45](https://github.com/CuWilliams/GFPriceChecker/issues/45)) with
  captions burned in, at the same 1920×1080 spec, and come to 4.4 MB together against 102 MB
  for the January recordings. The videos section's media note about outdated recordings is gone.
- The video posters, `logo.svg`, `favicon.png`, `apple-touch-icon.png` and `favicon.ico` show the
  app's GF monogram icon in place of the retired wordmark. The posters are 1920×1080 to fill the
  player, and each one carries its video's title.
- The Open Graph image shows the new icon and "Track what gluten-free products really cost". Its
  old copy, "Compare, Save, Claim … simplify your Canadian tax deductions", promised a deduction,
  and the old reporting poster's tagline read "Generate CRA-Ready Tax Reports". Neither could be
  found by the copy sweep, being text in an image.
- Screenshots 08, 10 and 14 (pair review, receipt verification, Reports dashboard) now show
  the current build. They come from the app's scripted demo pipeline
  ([CuWilliams/GFPriceChecker#44](https://github.com/CuWilliams/GFPriceChecker/issues/44)),
  cut from the same scripts as the walkthrough videos, and are about half the size of
  the files they replace. The carousel's media note now says which screenshots are current.
- Carousel screenshots have descriptive alt text in place of "GF PriceChecker screenshot N",
  and every slide's path is root-relative.
- The headline figure is now called the **size-adjusted differential**, matching the app's build 11
  rename ([CuWilliams/GFPriceChecker#66](https://github.com/CuWilliams/GFPriceChecker/issues/66)).
  The features page, home page, FAQ and beta page called it a "unit price differential" or
  "unit price totals", which reads as a price per gram; it is a dollar amount per package. Card
  titles that describe the method ("Unit Price Comparison") stay, and dated blog posts and
  announcements are left as written.
- The public contact address is now `support@gfpricechecker.com`, replacing
  `gfpricechecker@gmail.com` everywhere it appeared: the footer, the home page's JSON-LD `email`,
  the "Email Us" buttons on the FAQ and beta pages, the contact sections of the privacy policy and
  terms, and the README
  ([CuWilliams/GFPriceChecker#62](https://github.com/CuWilliams/GFPriceChecker/issues/62)). The app's
  Contact Support link moves to the same address in the same change.

### Added
- Every page links `apple-touch-icon.png`, so a site saved to an iPhone's Home Screen shows the
  app icon, and `favicon.ico` is served from the site root, where browsers request it by
  convention and previously got a 404.
- `scripts/validate-data.js`, a dependency-free schema check for the hand-edited files under
  `data/`, wired to a `Validate Data Files` workflow that runs on every push and pull request to
  `main` ([#12](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/12)). It asserts the
  required fields on every blog post, announcement, and FAQ entry, rejects duplicate and
  anchor-unsafe `id` values, requires real `YYYY-MM-DD` dates, and validates the status banner's
  state and link fields.

### Removed
- Unused assets: `og-image-original.png`, `favicon-32.png` (identical to `favicon.png`),
  `logo-512.png` and `logo-minimal.svg`, and three committed `.DS_Store` files.
- Carousel screenshots 02 and 03, two onboarding screens from January 2026. The app has since
  rewritten both, and screenshot 03 read "Generate professional reports for CRA tax filing",
  the kind of claim v1.2.0 removed from the site's copy. The carousel is now twelve slides.

### Fixed
- Dropped `starttls: true` from the blog reminder workflow. `dawidd6/action-send-mail` has no such
  input, so it was being passed and ignored; STARTTLS on port 587 comes from leaving `secure`
  unset, which is already the case. No change in behaviour.
- The loaders now skip data entries missing the fields they need to render, warning in the console,
  instead of interpolating `undefined` into the page. A blog post without an `id` previously left
  the home page's "Read More" link pointing at `#post-undefined` — a dead anchor that rendered
  perfectly and reported nothing.
- Pointed every absolute URL at the canonical host, `https://www.gfpricechecker.com`
  ([#14](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/14)). `CNAME` has held `www`
  since June, but all 51 URLs in the markup and config used the bare apex, which 301-redirects — so
  every self-referencing canonical, Open Graph and Twitter URL, JSON-LD entry, `sitemap.xml`
  `<loc>`, and the `Sitemap:` line in `robots.txt` pointed at a redirect. The apex still redirects
  to `www` as before; only the stated canonical changed.

---

## [1.2.0] - 2026-08-12

Content overhaul aligning the site with the app as it works today ([#11](https://github.com/CuWilliams/GFPriceChecker.github.io/issues/11), [#13](https://github.com/CuWilliams/GFPriceChecker.github.io/pull/13)).

### Changed
- Rewrote site copy to describe the app as it works today: unit price differential adjusted for
  package size as the headline metric, the three-step capture review (name, price, size), optional
  size entry, and the receipt verification flow.
- Removed claims that the app's reports are CRA-compliant or accepted by the Canada Revenue Agency.
  The Medical Expense Tax Credit is now presented as context for why the app exists, with the
  ~3%-of-net-income threshold stated plainly. This matches the app, which removed agency branding
  from its own interface in April 2026.
- Updated the advocacy section on the home page: petition e-6853 was declined by the government in
  March 2026.
- Replaced the "Coming Soon" / waitlist calls to action with links to the TestFlight beta, live
  since January 2026.
- Corrected the privacy claim on the features page — backup files are not encrypted.
- Rewrote `README.md` to document this website repository rather than the iOS app.
- Repurposed this changelog for the website; it previously tracked app development.
- Archived the original build plans to `Documents/archive/`.

### Added
- Announcement covering build 8 and the move to unit pricing.
- FAQ entries on unit pricing, optional size capture, receipt verification, and data storage.
- Notes above the screenshot carousel and walkthrough videos flagging that they show an earlier
  build.

### Fixed
- The pre-JavaScript status banner fallback still read "Coming Soon! GF PriceChecker is currently in
  development" on five of six pages, contradicting the beta call to action alongside it whenever
  JavaScript was slow, blocked, or disabled.
- Announcements rendered as a single unbroken block with Markdown links shown as literal text.
  Paragraph handling now uses the same `preserveLineBreaks` helper as the blog, promoted from
  `blog-loader.js` into the shared `utils.js`.
- The home page printed the entire text of the latest announcement instead of a preview.
- Every blog post and announcement date displayed one day early for readers west of UTC — including
  everyone in Canada. `YYYY-MM-DD` strings were parsed as UTC midnight and then rendered in local
  time; they're now built as local dates.
- Stale `lastmod` dates in `sitemap.xml`; `blog.html` claimed January while carrying posts through
  August.

---

## [1.1.0] - 2026-08-12

Pre-overhaul snapshot: the site as it stood before the content rewrite above.

### Added
- Beta page with TestFlight instructions, testing focus areas, and the public join link.
- Developer blog rendered from `data/blog.json`, with a GitHub Actions workflow that emails a
  reminder to write one whenever a pull request merges.
- Three walkthrough videos with poster images, and a fourteen-slide screenshot carousel.
- "Why GF PriceChecker Exists" section on the home page covering the Medical Expense Tax Credit and
  Celiac Canada's advocacy.
- Cloudflare Web Analytics across all pages.
- Custom domain via `CNAME`.

### Changed
- Extracted the navigation and footer into runtime-injected components under `components/`.
- Extracted shared helpers into `assets/js/utils.js` (`fetchJSON`, `escapeHtml`, `formatDate`,
  `renderEmptyState`, `renderCard`).
- Site-wide status moved from "coming soon" to public beta.

## [1.0.0] - 2026-01-03

Initial public site.

### Added
- Home, features, announcements, FAQ, privacy, and terms pages.
- JSON-driven content system for announcements, FAQ entries, and the status banner.
- Design system with shared tokens (`DESIGN-SYSTEM.md`), base and component stylesheets.
- SEO metadata, Open Graph tags, JSON-LD structured data, `sitemap.xml`, and `robots.txt`.
- Accessibility pass: skip links, ARIA labelling, keyboard-navigable carousel.
- MIT license.
