# Hampyong Noodle website: deploy and launch checklist

## What is in this folder
- `index.html` home page (menu, photos, FAQ, groups, visit). Full SEO: title, description, canonical, Open Graph, Twitter, JSON-LD (Restaurant, Menu, WebSite, FAQPage).
- `404.html`, `privacy.html`, `accessibility.html`
- `robots.txt`, `sitemap.xml`, `site.webmanifest`, `llms.txt`, `humans.txt`, `security.txt` (+ `.well-known/security.txt`)
- Icons: `favicon.svg`, `favicon.ico`, `favicon-16/32/48.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`; share image `og-image.jpg` (1200x630)
- `_headers`, `_redirects` for Netlify or Cloudflare Pages (other hosts: copy the rules into their config)
- `img/`, `logo.png`, `logo-banner.png`

## Before you go live
1. Host on Cloudflare Pages, Netlify or similar (free). Point `hampyongnoodles.com` DNS at it, redirect www to the apex, force HTTPS.
2. Toast ordering link: in `index.html` find `const ORDER_URL=""` and paste the Toast online ordering URL. Until then "Order online" shows the "coming soon" pop-up.
3. Google Analytics 4: create a property, then paste the gtag snippet where the `Google Analytics 4` comment sits in `<head>` of `index.html` (and the other 3 pages).
4. Check the Korean copy with a native speaker.
5. Confirm hours (11:00 AM to 9:30 PM daily) with the owner. The site, schema and FAQ all say this.
6. When you have 10+ real Google reviews, add AggregateRating to the Restaurant schema. Not before.

## Google Business Profile (the biggest local-SEO lever)
- Primary category: **Korean restaurant**. Additional: Noodle shop, Restaurant.
- Name exactly: Hampyong Noodle (match the sign). Address and phone must match the website character for character: 2625 Old Denton Rd Ste 464, Carrollton, TX 75007, (972) 242-2445.
- Website: https://hampyongnoodles.com/ . Add order link once live. Hours: daily 11:00 AM to 9:30 PM.
- Description (about 750 chars max):
  > Hampyong Noodle is a Korean noodle house in Carrollton's new K-Town. We serve fresh, never-frozen mul naengmyeon and bibim naengmyeon, plus galbitang, seolleongtang, LA galbi and handmade-style dumplings. Grab a tray, self-service with no tipping. Our large private room fits family gatherings, church groups, birthdays and company dinners. Open daily 11 AM to 9:30 PM at 2625 Old Denton Rd, Ste 464.
  (Remove "handmade-style" unless the owner confirms the dumplings are handmade.)
- Upload 20+ real photos (food, interior, exterior, private room). Add the menu. Post weekly.
- Attributes: dine-in, takeout, group-friendly, private dining room.

## Search Console and Bing
1. search.google.com/search-console: add `https://hampyongnoodles.com/` as a URL-prefix property, verify (DNS TXT is best), submit `https://hampyongnoodles.com/sitemap.xml`, then Request Indexing on the home page.
2. Bing Webmaster Tools: import from Search Console. Claim Bing Places.
3. Apple Business Connect: claim and match NAP. Also Yelp, Nextdoor, TripAdvisor, Facebook.

## Reviews
Ask every happy customer in person, and put a QR code to your Google review link at the register. Aim for 5 new reviews a week. Reply to every review within 48 hours. Do not mirror the reviewer's words back at them.

## Content ideas (one per month)
"What is naengmyeon? Mul vs bibim", "Best Korean cold noodles in Carrollton", "How to order for a group of 20", "A guide to Korean soups: galbitang vs seolleongtang".

## Test after launch
Visit `/robots.txt`, `/sitemap.xml`, `/nope` (should show the 404 page). Test the share preview at opengraph.xyz. Run Google's Rich Results Test on the home page. Run PageSpeed Insights on mobile.
