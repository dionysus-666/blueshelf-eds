# Authoring the BlueShelf deals site (Edge Delivery Services)

Content is NOT in this repo — it lives in documents. Pick one free content source and connect it once:

## Option A — Document Authoring (da.live) — recommended, no Google/Microsoft account needed
1. Install the **AEM Code Sync** GitHub app on `dionysus-666/blueshelf-eds`: https://github.com/apps/aem-code-sync/installations/new
2. Go to https://da.live → sign in (GitHub/Adobe ID) → **Create site** `blueshelf-eds` for org `dionysus-666` (it wires the content source via the Configuration Service; see https://www.aem.live/docs/setup-customer-sharepoint#da for the tools.aem.live config if you prefer to do it manually).
3. Create a page `index` and another `deals`. Add the table below. Click **Preview** → https://main--blueshelf-eds--dionysus-666.aem.page/deals, then **Publish** → `.aem.live`.

## Option B — Google Drive
Create a folder, share it with `helix@adobe.com`, register it in https://tools.aem.live (Sites → your site → content source), then author Google Docs in that folder.

## The page for the `deal-cards` block
Write a normal doc: a heading, a paragraph, then a table whose first row (merged cell) is the block name:

| **Deal Cards (compact)** |  |  |  |
|---|---|---|---|
| (image) | 65" Class C4 OLED evo 4K | $1,499.99 was $1,799.99 | Free delivery. [Shop now](https://www.bestbuy.com/) |
| (image) | Sony WH-1000XM5 | $299.99 was $399.99 | Top-rated noise cancelling. [Shop now](https://www.bestbuy.com/) |
| (image) | PlayStation 5 Slim | $499.99 | In stock. [Shop now](https://www.bestbuy.com/) |

- The block name `Deal Cards` maps to `blocks/deal-cards/deal-cards.{js,css}` (lowercase, dashes).
- Text in parentheses = variant → CSS class (`compact`, `carousel`).
- Section metadata table (`Section Metadata` | `style` | `highlight`) styles a whole section; `Metadata` table sets title/description/template.

## Local development
```bash
npm i
npx -y @adobe/aem-cli up          # http://localhost:3000 — local code, content proxied from your .aem.page preview
```
`curl http://localhost:3000/deals.plain.html` shows the raw HTML your block receives.
