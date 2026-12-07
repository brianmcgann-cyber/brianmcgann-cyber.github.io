# Adding a Friday issue

Clarence Today is plain HTML. There is no build step. Copy a folder, paste the week’s stories, and update three lists.

The blank starting point is `issues/_template/index.html`. That folder begins with an underscore, so GitHub Pages does not publish it. You can also copy the newest folder under `issues/` and replace its stories.

## Each week

1. Copy `issues/_template` to `issues/YYYY-MM-DD` (for example `issues/2026-12-11`).
2. In that folder’s `index.html`, replace every placeholder:
   - `<title>`, meta description, canonical URL, and the Open Graph and Twitter title, description, and URL. Use `https://clarencetoday.com/issues/YYYY-MM-DD/`.
   - The visible date in the byline, and the prev/next links in the nav and at the bottom of the issue.
   - Remove `noindex` so the line reads `<meta name="robots" content="index, follow">`.
3. Paste the stories inside `<article class="issue">`. Keep the wording as published. Each headline is an `<h3 id="slug">`. Make the slug from the headline: lowercase, drop apostrophes and other punctuation, and use hyphens between words (`clarence-quilt-mural-finished-on-main-street`).
4. Keep the subscribe button and the header “Subscribe for Free” link pointed at `#subscribe` on this site. The green band is the existing Beehiiv form (`data-beehiiv-form="0f2e40f9-9684-43f1-bc3f-3f13cdaa35a4"`). Do not send readers to clarencetoday.beehiiv.com.
5. On the previous issue’s page, add the link forward to this one: the nav item, the pager at the bottom, and `<link rel="next" href="https://clarencetoday.com/issues/YYYY-MM-DD/">` in the head. This page’s older link should point at that previous issue.
6. On the homepage (`index.html`), show the new issue in the latest-issue block. Link each headline to `/issues/YYYY-MM-DD/#story-slug`. Move the issue that was featured into the Recent issues list. Leave `id="issue-nov27"`, `id="issue-nov20"`, and `id="issue-nov13"` on those list items so old shared links keep working.
7. On `archive.html`, add a new list item at the top:
   ```html
   <li id="issue-monD">
     <a class="issue-date" href="/issues/YYYY-MM-DD/">Month D, YYYY</a>
     <p class="issue-heads">Headline one · Headline two · Headline three</p>
   </li>
   ```
   The `id` matches the old homepage style (`issue-dec4`, `issue-nov27`) so archive links keep working.
8. In `sitemap.xml`, add a block for the new URL and set its `<lastmod>` to the issue date. Update the homepage and archive `<lastmod>` to the day you publish.

Do not put merchandise prices on the site. Do not edit `CNAME` or `robots.txt`.

Shared styles live in `style.css`. Issue pages link to it as `/style.css`, and images and the favicon use root paths (`/shop-banner.jpg`, `/favicon.ico`) so they still resolve under `/issues/YYYY-MM-DD/`.
