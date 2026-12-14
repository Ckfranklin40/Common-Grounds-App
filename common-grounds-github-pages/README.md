# Common Grounds · Portland, Oregon / Vol. 01

A self-contained, static cultural guide to Black history, culture, and commerce in Portland. Built for manual upload to `Ckfranklin40/Common-Grounds-App` and GitHub Pages. No installation, build tools, API keys, or paid services are required by the app.

## Upload and publish

1. Unzip `common-grounds-github-pages.zip` on your computer.
2. Open https://github.com/Ckfranklin40/Common-Grounds-App and select **Add file → Upload files**.
3. Upload **index.html** and **README.md** directly into the repository root. Upload the optional `.nojekyll` file too if visible. Do not upload the ZIP itself or place the files inside another folder. Preserve any existing repository files you need; uploading a matching filename replaces it.
4. Commit the upload to your publishing branch, usually `main`.
5. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select your branch and **/(root)**, then save.
6. Wait for GitHub’s deployment to finish. Use the live link displayed in Settings → Pages. With the default repository name and no custom domain, the expected address is https://ckfranklin40.github.io/Common-Grounds-App/ .

GitHub Pages must be available for your repository/account. If the Pages settings differ, follow [GitHub’s publishing-source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

No custom workflow YAML is necessary. The third-party ChatGPT Integration action mentioned in the previous conversation is unrelated to serving this static app and is not included. This package has not been uploaded or deployed for you.

## Preview before uploading

Double-click `index.html` to open it in a modern browser. Search, map markers, routes, and the calculator work locally. Browser storage rules can differ for local files; persistent saved places work best on the published HTTPS site.

Optional developer preview: run `python3 -m http.server 8000` in the folder, then open http://localhost:8000 .

## Included

- `index.html`: the complete app, including styles, JavaScript, original inline SVG illustrations, and starter content.
- `README.md`: upload instructions, customization notes, and limitations.
- `.nojekyll`: optional empty marker to skip Jekyll processing.
- `TEST-REPORT.md`: browser checks and known limits.

The app itself only requires `index.html`. No asset folder, CDN, font download, or network request is needed to render it. External websites and Google Maps load only when a visitor opens their links.

## Working features

- Name, description, address, and neighborhood search, combined with category and area filters.
- Interactive schematic discovery map with business/historic markers, zoom controls, and place details.
- Four starter businesses: kann, AKÂDI, Third Eye Books, and Dirty Lettuce.
- Two historic sites: the Cotton Club and the Dude Ranch, clearly marked as former venues.
- Three neighborhood introductions and two curated route sequences with Google Maps route links.
- Beatrice Morrow Cannady profile and links to further historical research and Paul Knauls’s oral history.
- Saved places stored in the current browser, removal, route-wide saving, and a downloadable text itinerary.
- Illustrative collective-spending calculator, founding philosophy, source notes, and privacy explanation.
- Responsive layouts, visible keyboard focus, skip link, labeled controls, native modal dialogs, Escape dismissal, and reduced-motion support.

## Brand and editorial choices

The typography-led lowercase wordmark and forest/cream palette follow the prior conversation. Forest is `#183A2D`; cream is `#F6F3E9`; sage is `#DCE4CE`; clay is `#975536`; gold is `#D9B96D`. The earlier Manrope/Inter direction is represented here by local Arial/Helvetica fallbacks to keep the file fully self-contained. Georgia provides a restrained editorial accent. No font files or external font services are bundled.

The bridge/map graphics are original vector illustrations. No third-party photos, invented archival portraits, or unlicensed archival media are included. The previously linked video whose transcript was unavailable has not been summarized or attributed in the app.

## Content and sources

The starter selection comes from the earlier conversation, narrowed to entries with accessible supporting sources. Source pages were reviewed December 14, 2026; this is web research, not direct confirmation with owners or an on-site audit. Published ownership information can become outdated. Check hours, addresses, accessibility, operating status, and ownership again before promoting a visit. The guide deliberately does not publish guessed opening hours or accessibility claims.

- [kann official website](https://kannrestaurant.com/) and [Travel Portland: Black Portland](https://www.travelportland.com/culture/black-portland/).
- [AKÂDI official website](https://www.akadipdx.com/) and [City of Portland: In Their Words](https://www.portland.gov/civic/akadi-pdx).
- [Third Eye Books: owners and address](https://thirdeyebag.com/pages/about-us-contact-us).
- [Dirty Lettuce official website](https://www.dirtylettuce.com/) and [Travel Portland’s Black-owned dining guide](https://www.travelportland.com/culture/black-owned-restaurants-portland/).
- [Cotton Club history](https://en.wikipedia.org/wiki/Cotton_Club_(Portland,_Oregon)) and [TriMet Intersections oral histories](https://trimet.org/publicart/pdf/yellowline-intersections.pdf).
- [Dude Ranch and other historic locations](https://www.axios.com/local/portland/2025/02/27/historical-black-landmarks-portland).
- [Oregon Encyclopedia: Beatrice Morrow Cannady](https://www.oregonencyclopedia.org/articles/cannady_beatrice_morrow/).
- [Albina Community Archive: Paul Knauls](https://www.albinacommunityarchive.org/3687).
- Additional research/discovery: [Mercatus](https://www.mercatuspdx.com/buy-black-owned), [Oregon Black Pioneers](https://oregonblackpioneers.org/).

Organizations are linked as sources, not claimed partners. Business summaries are original short descriptions. Links may change after publication.

## Map and routes

The built-in map is a schematic: marker positions are approximate layout percentages, not geocoded coordinates. It is a browsing tool, not turn-by-turn navigation. Google Maps links use published street addresses. Route links pass a sequence of addresses and allow visitors to choose a travel mode. There are no computed distances, walking times, live traffic, geolocation, or street-level map tiles. At higher zoom levels, outer markers may move out of view; use Reset map zoom to see all markers.

Historic addresses do not imply a functioning attraction, interior access, or visitor amenities. The app explicitly identifies former venues. The routes are editorial ideas, not guided tours or guaranteed same-day schedules.

## Customize

Open `index.html` in a plain-text or code editor.

- Change colors in the `:root` CSS variables near the top.
- Edit the `PLACES` array under `EDIT CONTENT HERE` near the end of the file. Each entry has a stable `id`, name, category, district, address, description, visitor note, official/history URL, contextual source URL, schematic `x`/`y` positions, `kind` (`business` or `historic`), and displayed marker number (`symbol`). Use trusted HTTPS links.
- When adding categories or districts, add matching `<option>` entries in the corresponding filters. Keep category/district spelling consistent.
- Edit the `ROUTES` object to change stop IDs; update the visible route cards and stated counts to match. Routes should contain at least two valid places.
- Update the source-review dates and guide counts when reviewing or expanding content.
- Replace the repository issue URL if you copy the project elsewhere. GitHub Issues must be enabled for that correction link to work.
- Replace the graphic with photography only after obtaining permission or confirming an appropriate license and adding credit.

All content changes are made in the file and uploaded again. There is no admin panel, shared database, form inbox, account system, booking engine, or live data feed.

## Privacy and storage

Only saved place IDs are stored under `common-grounds:saved:v1` in local storage. No analytics, cookies, advertising code, or location requests are included. Saved lists do not sync across devices or browsers and can be lost when browser data is cleared. If storage is blocked, the app keeps saves in memory for that visit and reports the limitation. The text export is an optional user-initiated download. External services have their own privacy policies.
