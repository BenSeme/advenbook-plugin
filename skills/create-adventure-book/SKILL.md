---
name: create-adventure-book
description: Make a printed AdvenBook book of someone's outings (hikes, treks, trail runs, races, bike rides, bikepacking), from Strava, Komoot, GPX files, race results or a typed list; change a book already made; or say where an order is. Use when the user wants a book, album, keepsake or gift of their adventures, asks what an AdvenBook book costs, or asks about their AdvenBook order.
---

# Make an AdvenBook book

AdvenBook prints an A4 landscape book of a person's outings. Each outing has a route map, an elevation profile, stats, photos and a short text. The AdvenBook connector does the layout. Your part is to gather the material, write the texts with the user, and give them the link.

## 1. What is the book about

If it isn't clear, ask. Most books are one trip (Tour du Mont-Blanc, GR20, a Camino, a bikepacking route), one season (a summer of hikes, a year of races) or the months before a big race. Suggest putting in every stage or outing of that adventure, not a single activity.

## 2. Get the outings

Strava gives the best result, because the maps and photos come in on their own. Call `connect_strava` and give the user the link. When they say they are connected, call `list_strava_activities` with the `connection_id` and help them choose (races are marked `is_race`). Keep the title, date, distance, elevation and duration exactly as Strava gives them unless the user asks for a change. Then call `get_my_books`: if they already have a draft, ask in one sentence whether to add to it (`add_to_adventure_book`) or start a new book.

If another Strava connector is already in the conversation, list the activities with their polyline and pass each polyline unchanged as `gps_polyline`, with the activity id as `strava_activity_id`.

Without Strava, a typed list, race results or a watch summary is enough to create the book. After that:

- Komoot: `import_komoot` with a public link to an outing, a collection (each stage becomes an outing) or a profile (you get the list, the user picks, you call again with `tour_ids`). Private outings can't be read: ask the user to make them public or share the link.
- GPX files from Garmin Connect, Coros, Suunto, Polar, Wahoo or any app: `import_gpx` with the GPX text or a public link to the file, up to 20 files per call. FIT and TCX are not read: ask for the GPX export.

The user can also upload GPX files and photos themselves on the book link.

Never invent a distance, time, ranking, date or place. Ask, or leave the field empty. A book holds 1 to 150 outings; past about 30, help the user keep the ones that matter most.

## 3. Photos and texts: ask once

In one short message, ask for photos (public https links, otherwise they add them on the book link) and a few words about each outing: who was there, a moment they remember, the weather, how they felt. Then write each text yourself: 2 to 4 sentences, first person, in the user's language, using only what they told you. If an outing already has a text on Strava, AdvenBook uses it as is: don't ask about it and don't rewrite it. For a race, put the official result in `race_result` and suggest a photo of the bib.

If they have nothing more to give, create the book with what you have.

## 4. Format and price

Leave `format` empty unless the user chooses; AdvenBook then picks one. If they ask:

- Spiral notebook (`carnet`): 4 to 48 pages, for a weekend or a short trip.
- Softcover (`softcover`): 32 to 250 pages.
- Hardcover (`premium`): 24 to 400 pages.

For any price, call `get_book_price`. Never give a price from memory or from a web page.

## 5. Create the book and give the link

Call `create_adventure_book` with a short title (for example "Tour du Mont-Blanc, September 2026"), `language` set to the user's language, `data_source`, `strava_connection_id` if they connected Strava, and one activity per stage or outing, in date order.

Give the user the `claimUrl`. It opens the book: they can look through it, change things and order it on advenbook.com. The final price is confirmed at checkout from the exact page count. Never say the book is ordered or paid: it stays a draft until they order it on the website.

## 6. Change the book

The user can ask for changes in the conversation. Start with `get_book_details`: it gives each page's `page_id` and the photo numbers the other tools need.

- Look, cover, title, format, language of the book, units: `update_adventure_book`.
- One outing (title, text, which photos and in what order, main photo, what the page shows): `edit_book_page`. Write texts from what the user says, in their words.
- Page order, removing a page: `arrange_book_pages`.
- Dedication, a page of photos, a notes page, a before/after page: `add_special_page`. Write a dedication only from the user's words.
- More photos for an outing: `add_photos_to_activity` with public https links. Photos pasted into the chat can't be passed on.

Say in one line what changed; the user sees it when they open or refresh the book link. A book that has been ordered can't be changed: offer a new one instead.

## 7. Follow the order

When the user asks where their book is, call `get_order_status` with the `claimUrl` (or `strava_connection_id` and `book_id`). Give only the dates it returns; never promise a delivery date of your own.
