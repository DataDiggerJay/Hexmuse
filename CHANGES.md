# Creatormatchr: changes in this version

## Files
- list.html: rewritten as the ONE list page (replaces list_v2.html, list_v3.html and the old v1 list.html)
- list_demo.html: now only forwards to list.html?demo (kept so old links still work)
- builder.html, index.html, pricing.html: updated
- Delete list_v2.html and list_v3.html; they are no longer used.

## Builder
- "List name" is now "Page title", shown exactly as written. A hint warns when the number in the title doesn't match the numbered creators, before and after fetching.
- Page layout radios removed.
- "Create page" opens the list page in a new tab immediately; that tab shows live progress, then the finished list.
- "Preview with demo data" opens list.html with sample creators (using your title if you wrote one).

## List page: black bar (builder lists only)
- View dropdown: Compact cards (new, default) · Horizontal rows · Collapsible rows.
- Save as HTML: downloads one public-ready file with all data inside (no black bar, no pink placeholders, placeholder-only sections left out, view picker kept).
- Homepage sample list (list.html?demo) has no dropdown and no save button.

## List page: content
- Compact cards: about 3x shorter per creator; Instagram + shortlist buttons in the header, location beside the handle.
- "Compare at a glance" table moved below the last creator; size filters and search moved above the creators.
- Emails fully open everywhere (bio and Email row) with a Copy button; "Show all emails" toggle removed.
- Rows with no data are hidden (Bio, Bio website, Email, Top Viewed Recent Reels, Brand collabs): no "Not listed" / "Not listed in bio" text anywhere. In compact cards a lone half of a pair spreads to full width.
- Removed: Niche row, "Why they made the list".
- Renamed: Website -> Bio website, Top Reels -> Top Viewed Recent Reels.
- Brand collabs show brand names ("Boots, Charlotte Tilbury, Glossier, MAC +4"), found in captions from @mentions, "partnership with" phrases and brand hashtags. Clicking a name, +N or "View all posts" opens a pop-up with all brands on top and the posts below; clicking a brand filters the posts.
- "Get a free custom creator list": rewritten as a free service (no account, no card, what brands get, 2 working days, shortlist carried over).
- New FAQ "Is Creatormatchr free for brands?"; "Which brands work with these creators?" now answered from the data.
- Fixes: "Jump to the list" no longer skips the Spotlight row; filters also apply to paid rows; shortlist links open collapsed rows; CSV adds email, brands, Reel views and is safe from spreadsheet formulas.

## Homepage and pricing
- Every list title is "Top X Y Influencers on Instagram in 2026" (cards, recently updated, search). Niche and footer links read "Y Influencers".
- "Free for brands" made clear in the hero, the "why" section and "For brands".
- Pricing: "Suggested in custom lists for brands" removed from Spotlight and the comparison table; a line says featured spots are the only paid product.

## Update 3
- Instagram is now a bigger link on the @handle (Instagram icon + ↗); "Add to shortlist" is a small "☆ Shortlist" pill in the card's top-right (star only on mobile). All three views.
- "Get listed" is the promoted action: header button, hero, sidebar, and a highlighted "Get listed on this list" panel (free listing + featured plans) right after the comparison table. On the homepage, "Get listed" replaces the header button and the creators card; on pricing, the header button.
- The custom list is no longer promoted: removed from the header, hero and shortlist box; kept as a plain "Need a custom creator list?" section near the bottom of the list page, and a text link in the homepage "For brands" card.
- New brand collab logic that doesn't need @mentions. A post counts when its caption: discloses (#ad, #sponsored, #gifted, "paid partnership"…); uses a #BrandxCreator tag; names a partner ("partnered with", "sponsored by", "gifted by", "available on"…); or names a known brand plus promo wording (discount code, % off, link in bio, PR package…). Brand names come from ~300 known brands (plain words, hashtags, handles), #BrandxCreator tags, partner phrases, and @mentions when present. Everyday-word brands (Boots, Dove, Apple, MAC…) only count mid-sentence with their capitals or as hashtags. The creator's own label (@handle in their bio) and other creators on the list are left out. Each post in the pop-up says why it counts.
- Builder keeps more captions when browser storage is tight, so the new logic still has text to read.

## Update 4
- Search box moved onto the same line as the profile count (right side; full width on mobile), so it no longer floats alone when the size filters wrap.
- Mobile "Download shortlist" bar stays on one line and only appears once a creator is shortlisted.

## Update 5
- Stats strip: "Reel views" is now "Median Reel views" in compact cards too; new "Total posts" stat (posts on the profile) in all three views and in the CSV. Compact cards keep one row of 8 stats; horizontal and collapsible rows show them as 2 rows of 4 (2 columns on phones). The ⓘ icons stay on the same line as their label.

## Update 6
- ⓘ explanations open on hover (and on keyboard focus) and close when the pointer leaves; on touch screens a tap still opens and closes them.

## Update 7: fetching adapts instead of stopping (builder)
- Rate limit from Meta → the builder waits and retries the same creator, using Meta's own wait estimate when it sends one, otherwise 1, 2, 4, 8, then 15 minutes. A countdown shows in the builder and in the list tab.
- If Meta's wait would be longer than 30 minutes (or 5 waits in a row don't help), the run pauses instead of keeping the tab open for hours.
- Each request gets 30 seconds. A timeout, dropped connection or temporary Meta error is retried once; then that creator is skipped and the run carries on.
- Progress is saved after every creator (never the token). "Resume" continues with the next creator, even after closing or reloading the builder; "Discard" drops it. An expired token stops the run: paste a new one and press Resume.
- When the browser can read Meta's usage headers, the gap between creators grows with usage (1.5s under 50%, then 4s, 10s, 30s, 60s) and "Meta usage N%" shows next to the call count. If Meta doesn't expose those headers to the browser, the waits above still apply.
- Timers keep accurate time while the builder tab is in the background.
- Posts: still 100 by default in one call; if Meta says that's too much data, it falls back to 50 full posts + the next 50 with fewer fields (likes/comments aren't used for older posts).
