# AdvenBook plugin

AdvenBook prints a book of your outings: hikes, treks, trail runs, races, bike rides. Each outing gets a page with its route map, elevation profile, stats, your photos and a few lines of text. The books are A4 landscape. You can pick a hardcover, a softcover or a spiral notebook. Shipping is included in the price for more than 190 countries.

This plugin lets Claude make the book with you in a conversation.

## What you can ask

Some examples:

> Make a book of my Tour du Mont-Blanc from my Strava activities.

> Add the stages of my Komoot collection, here is the link.

> Put the summit photo on the cover and add a dedication for my dad.

> Where is my book? Has it shipped?

Claude asks where your outings are (Strava, Komoot, GPX files, or a list you type), asks once for photos and a few words about each day, then writes the short texts with you and creates the book. You get a private link to look through it. After that you can keep asking for changes in the same conversation: cover, style, language, texts, photos, page order, a dedication. Paying and ordering happen on advenbook.com, not in the chat.

## What is in this repository

- `skills/create-adventure-book/SKILL.md`: the steps Claude follows to make a good book.
- `.mcp.json`: the address of the AdvenBook connector, `https://www.advenbook.com/api/mcp`. It needs no key.

The connector has 14 tools.

To find the outings: `connect_strava` gives you a link to advenbook.com where you connect Strava and pick your outings directly on the site, then `get_my_books` finds the book in your account. `import_komoot` reads a public Komoot outing, collection or profile. `import_gpx` reads GPX files from any watch or app. `add_photos_to_activity` adds photos from public links.

To make the book: `get_book_price` gives the prices, `create_adventure_book` creates the book and `add_to_adventure_book` adds outings to a draft already in your account.

To change it: `get_book_details` reads the book page by page. `update_adventure_book` changes the look, the cover, the title, the format or the language. `edit_book_page` changes one outing (title, text, photos, what is shown on the page). `arrange_book_pages` reorders or removes pages. `add_special_page` adds a dedication, a page of photos, a notes page or a before/after page.

After ordering: `get_order_status` says where the order is (checked, printing, shipped, tracking number).

Garmin, Coros, Suunto and Polar watches can sync to Strava, so connecting Strava covers them too. Otherwise, export a GPX file from the watch app.

Setup guide: https://www.advenbook.com/en/use-advenbook-with-ai

## Your data

To make a book, Claude sends AdvenBook the outings you chose: titles, dates, distances, elevation, GPS tracks (or GPX files and public Komoot links), photo links and texts. Photos are copied to AdvenBook so they can be printed. Connecting Strava is optional and happens on advenbook.com.

Nothing is ordered or paid from the chat. Once a book is ordered, Claude can no longer change it. The order status never includes your address or payment details.

- Privacy policy: https://www.advenbook.com/en/privacy-policy
- Terms: https://www.advenbook.com/en/terms-of-service
- Contact: contact@advenbook.com
