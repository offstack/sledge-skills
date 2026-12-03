# Sledge task skills

53 small skills, one Shopify job each, powered by [Sledge](https://apps.shopify.com/sledge). Each skill checks that Sledge is connected first; without it, it shows a before/after visual, what Sledge can do for the request and a 2-minute setup, and runs nothing until Sledge is connected.

Each folder holds `SKILL.md`, `references/install.md` (the install notice and setup steps, read only when Sledge isn't connected) and `assets/before-after.html`. The same skill, packaged for upload as `<name>.skill`, is in [Releases](https://github.com/offstack/sledge-skills/releases).

**Install a skill.** claude.ai: **Plugins → Add → Upload plugin** (in some Claude apps: Customize → Skills → **+** → Create skill → Upload a skill), and pick the `.skill` file from [Releases](https://github.com/offstack/sledge-skills/releases) (it is a zip; code execution must be on in Settings → Capabilities). Claude Code: `/plugin marketplace add offstack/sledge-skills`, then `/plugin install sledge-tasks@sledge`.

**Connect Sledge.** Each skill needs the Sledge connector. claude.ai: **Plugins → Add → Add custom connector** (or Customize → Connectors → **+ Add**), name **Sledge**, URL `https://mcp.sledge-app.com/mcp`, then **Add**. On a Team or Enterprise plan an Owner adds it under Organization settings → Connectors; each member then opens Plugins (or Customize → Connectors) and clicks **Connect**. Claude Code: `claude mcp add --transport http sledge https://mcp.sledge-app.com/mcp`, then `/mcp` to sign in.

## Reports & tests (12)

| Skill | Job | Type | Stage | Plan |
|---|---|---|---|---|
| `write-weekly-growth-brief` | Weekly (or daily) growth brief | Read only | Needs shopper data | Any plan |
| `build-monthly-client-report` | Monthly client report | Read only | Needs shopper data | Any plan (calendar month vs month before: Accelerate or Ultimate) |
| `measure-sledge-roi` | What Sledge earned, by feature | Read only | Needs shopper data | Any plan |
| `explain-kpi-change` | Why did a number move | Read only | Needs shopper data | Any plan |
| `find-funnel-leak` | Find the funnel leak (by device) | Read only | Needs shopper data | Any plan |
| `audit-ad-traffic-landings` | Ad traffic and landing page check | Read + draft | Needs shopper data | Any plan |
| `compare-feature-users-conversion` | Do shoppers who use X buy more? | Read only | Needs shopper data | Any plan |
| `check-change-impact` | Did that change work (and undo it if not) | Read + draft | Needs shopper data | Any plan |
| `set-up-ab-test` | Turn an idea into a ready A/B test | Read + draft + A/B test | Needs shopper data | Any plan |
| `read-ab-test-results` | Read an A/B test and call it | Read + draft + A/B test | Needs shopper data | Any plan |
| `pick-next-best-action` | What should I do next | Read + draft | Needs shopper data | Any plan |
| `watch-store-live` | Live watch during a launch or campaign | Read only | Needs shopper data | Any plan |

## Search (4)

| Skill | Job | Type | Stage | Plan |
|---|---|---|---|---|
| `fix-zero-result-searches` | Fix searches that find nothing | Read + draft + A/B test | Needs shopper data | Any plan |
| `report-search-demand` | What shoppers search for, and what changed | Read only | Needs shopper data | Any plan |
| `pin-products-for-search-terms` | Choose which products a search shows first | Read + draft + A/B test | Day one | Any plan |
| `tune-search-ranking` | Test a better search ranking setting | Read + draft + A/B test | Needs shopper data | Paid plan |

## Catalog & filters (13)

| Skill | Job | Type | Stage | Plan |
|---|---|---|---|---|
| `fix-collection-order` | Fix a collection's product order | Read + draft + A/B test | Needs shopper data | Any plan |
| `check-stock-risk` | Check what is about to run out | Read + draft | Needs shopper data | Any plan |
| `fix-viewed-not-bought-products` | Fix products people view but don't buy | Read only | Needs shopper data | Any plan |
| `add-quick-filter-chips` | Add quick filter chips above the grid | Read + draft + A/B test | Needs shopper data | Any plan |
| `set-up-collection-filters` | Set up a collection's filters | Read + draft | Day one | Any plan |
| `tidy-filter-values` | Tidy messy filter values and colour swatches | Read + draft | Day one | Any plan |
| `demote-sold-out-products` | Push sold-out products down | Read + draft + A/B test | Day one | Any plan |
| `find-products-to-push` | Find products worth pushing | Read only | Needs shopper data | Any plan |
| `audit-merchandising-rules` | Audit Sledge rules for conflicts and dead weight | Read + draft | Day one | Any plan |
| `reorder-filters-by-usage` | Reorder filters by how shoppers use them | Read + draft | Needs shopper data | Any plan |
| `tune-filter-layout` | Tune how filters open and apply | Read + draft | Needs shopper data | Any plan |
| `test-product-grid-defaults` | Test the store-wide product grid defaults | Read + draft + A/B test | Needs shopper data | Any plan |
| `find-slow-moving-stock` | Find slow-moving stock | Read only | Needs shopper data | Any plan |

## Bundles, cart & promo (11)

| Skill | Job | Type | Stage | Plan |
|---|---|---|---|---|
| `build-bundles-from-bought-together` | Build bundles from what customers already buy together | Read + draft + A/B test | Needs shopper data | Any plan |
| `test-multi-buy-offers` | Build and test volume or buy-X-get-Y offers | Read + draft + A/B test | Needs shopper data | Any plan |
| `add-product-page-add-ons` | Add discounted add-ons next to add-to-cart | Read + draft | Needs shopper data | Any plan |
| `review-bundle-performance` | Review every bundle and fix or retire the weak ones | Read + draft + A/B test | Needs shopper data | Any plan |
| `set-cart-progress-goals` | Set free-shipping, discount and gift goals in the cart | Read + draft + A/B test | Needs shopper data | Any plan |
| `fix-cart-drawer-drop-off` | Find why shoppers leave the cart drawer and fix it | Read + draft + A/B test | Needs shopper data | Any plan |
| `add-cart-cross-sell` | Add a cross-sell row to the cart drawer | Read + draft + A/B test | Day one | Any plan |
| `set-recommendation-blocks` | Audit and set recommendation blocks page by page | Read + draft + A/B test | Day one | Any plan |
| `recover-sold-out-demand` | Turn sold-out demand into pre-orders or restock alerts | Read + draft | Needs shopper data | Any plan |
| `set-product-badges` | Set stock-based and new-arrival badges | Read + draft + A/B test | Day one | Any plan |
| `schedule-a-sale-campaign` | Schedule a sale's countdown, banner and badges in one go | Read + draft | Day one | Any plan |

## Retention & packages (13)

| Skill | Job | Type | Stage | Plan |
|---|---|---|---|---|
| `find-hesitant-shoppers-by-collection` | Shopper intent by collection | Read only | Needs shopper data | Any plan |
| `convert-returning-visitors` | Convert returning visitors | Read + draft + A/B test | Needs shopper data | Paid plan |
| `find-buy-again-customers` | Time the second-order nudge | Read only | Needs shopper data | Paid plan |
| `export-customer-audience` | Export a customer audience | Read only | Needs shopper data | Any plan |
| `reply-to-reviews` | Work the review inbox | Read + draft | Needs shopper data | Any plan |
| `translate-sledge-texts` | Translate or reword Sledge texts | Read + draft | Day one | Any plan |
| `style-sledge-widgets-with-code` | Style Sledge widgets with custom code | Read + draft | Day one | Any plan |
| `check-sledge-tracking` | Check Sledge is running and tracking | Read + draft | Day one | Any plan |
| `plan-peak-season` | Prep a peak season or sale event | Read + draft + A/B test | Needs shopper data | Any plan |
| `launch-new-product` | Launch a new product or drop | Read + draft | Day one | Any plan |
| `raise-average-order-value` | Raise average order value | Read + draft + A/B test | Needs shopper data | Any plan |
| `target-offers-by-country` | Target offers by country | Read + draft | Needs shopper data | Any plan |
| `set-up-sledge-on-new-store` | Set up Sledge on a new store | Read + draft | Day one | Any plan |
