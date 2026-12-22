# Wineries Without Walls website

A static site for GitHub Pages: Events (home), About, Makers, News and Contact. No build step and no monthly cost.

## Events from a shared Google Calendar

1. Create one Google Calendar for the group, make it public, and share edit access with each member.
2. In `index.html`, fill in `googleCalendarId` and `googleApiKey` in the `CONFIG` block. Restrict the API key to the site's domain.
3. Until that's set, the site reads `data/events.json` instead.

### How to enter an event (the standard every member follows)

- **Title:** the event name people will see, e.g. "Winter Warm-Up".
- **Start/end time:** real times; use "All day" only if times aren't set yet.
- **Location:** venue name first, then the street address: `Lakewood Vineyards, 4024 State Route 14, Watkins Glen, NY 14891`
- **Description**, one item per line:
  ```
  Wineries: Chaos Cellars, Little Clover Wine Company, Vagabond Wines
  Town: Watkins Glen
  Pin: 42.41806, -76.90056
  Tickets: $15 in advance, $20 at the door
  Buy: https://link-to-ticket-page
  Also: With a market featuring local makers
  Flyer: https://link-to-the-flyer-image
  Link: https://instagram.com/p/...
  ```
  Spell winery names exactly as on the Makers page so each winery card shows "Next pouring". `Town` places the map pin (Canandaigua, Naples, Branchport, Penn Yan, Hammondsport, Himrod, Dundee, Geneva, Waterloo, Seneca Falls, Romulus, Ovid, Lodi, Hector, Burdett, Watkins Glen, Union Springs, Aurora, King Ferry, Interlaken, Lansing, Trumansburg, Ithaca, Rochester). `Pin` puts the map marker exactly on the venue: in Google Maps, right-click the spot and click the numbers at the top to copy them. Without `Pin`, the marker goes to the town centre. `Tickets`, `Buy`, `Also`, `Flyer` and `Link` are optional. `Buy` adds a "Buy tickets" button. For `Flyer`, upload the image to the `assets/events` folder on GitHub (Add file → Upload files) and write its path, e.g. `Flyer: assets/events/winter-winederland-2026.jpg`. A portrait JPG around 1100px wide loads fastest.

Past events drop off automatically. In `data/events.json`, leave `date` empty (`""`) for an event whose date isn't set: it shows as "Date TBD" after the dated events, with a map pin but no calendar entry.

## Members and news

Edit `data/members.json` (add `logo` as an image path, `website`, and `instagram` handle) and `data/news.json` (a member brand's name goes in `by`). In a news entry, `date` sets the order (newest first), and two optional fields are `dateLabel` (shown instead of the date, e.g. "Fall 2026") and `image` (a thumbnail path in `assets/news/`, with a short description in `imageAlt`).

## Go live with your own domain

1. Create the group's GitHub account and a repository; upload these files.
2. Settings → Pages → deploy from the `main` branch, root folder.
3. Settings → Pages → Custom domain: enter the domain and add the DNS records GitHub shows at your registrar. Turn on **Enforce HTTPS**.
4. Connect the Contact form and email signup by pasting a form service URL (e.g. Formspree) and the email tool's signup URL into `CONFIG`.

## Instagram feed

The home page shows @winerieswithoutwalls posts through Behold (same as chaos-cellars.com):

1. Sign up free at behold.so and connect the @winerieswithoutwalls Instagram account (it needs to be a Business or Creator account).
2. Create a feed, set the layout (a grid of 6 or 8 posts works well), and copy its Feed ID.
3. Paste it into `beholdFeedId` in the `CONFIG` block of `index.html`.

Until then, the section shows a link to the Instagram account.

## Member logos

Put each logo in `assets/makers/` and set `logo` in `data/members.json` to its path. Transparent PNG or WebP, around 600px wide, looks best.

## Analytics (GoatCounter)

The site counts page views and these clicks, without cookies or personal data:

| In the dashboard | What it means |
| --- | --- |
| `click/tickets/<event>` | Someone clicked **Buy tickets** for that event |
| `click/calendar/<event>`, `click/directions/<event>`, `click/flyer/<event>` | Planning to attend: saved the date, got directions, opened the flyer |
| `click/member-website/<winery>`, `click/member-instagram/<winery>` | Visitors we sent to a member |
| `click/www-instagram/...` | Clicks to the group's Instagram |
| `click/outbound/<site>` | Any other outside link |
| `/`, `/about`, `/makers`, `/news`, `/contact` | Page views |

Setup: create a free account at goatcounter.com with the site code `winerieswithoutwalls` (the code is set as `goatcounterCode` in `CONFIG`). Counting only runs on the live site, not on previews.

Tip: tag the links you share so the dashboard shows where people came from, e.g. the Instagram bio link `https://winerieswithoutwalls.github.io/?utm_source=instagram` and flyer QR codes `?utm_source=flyer`.
