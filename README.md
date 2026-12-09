# alsambar-data

Machine-readable data for **[alsambar.art](https://alsambar.art/)**, the work of glass artist Al Sambar.

- **Feed:** https://data.alsambar.art/artworks.json ([Art Spotter artworks/0.1 format](https://artspotter.pages.dev/artworks))
- All listings, buy links and sales go through https://alsambar.art/.

## Editing

Open `artworks.json`, click the pencil icon, change the piece, and click **Commit changes**. The live feed updates within a minute or two.

- Sold piece: change `"status": "available"` to `"sold"` (or `"reserved"`).
- Hide a piece: delete its `{ ... }` block in `works`.
- Always update `"updated"` at the bottom to today's date (YYYY-MM-DD).
- Keep price/status in step with the visible text on alsambar.art.
