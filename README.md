# Sledge skills

Skills that let Claude work as a Shopify team member, powered by [Sledge](https://apps.shopify.com/sledge).

| Skill | For |
|---|---|
| `sledge-cro` | Conversion rate, AOV, search, bundles, A/B tests |
| `sledge-ecommerce-manager` | Weekly reviews, funnels, launches, the promo calendar |
| `sledge-merchandiser` | Collection sorting, filters, badges, product pages |
| `sledge-dtc-brand` | Growth for a DTC brand: drops, BFCM, retention, reports |
| `sledge-store-manager` | One or several stores and the team around them |
| `sledge-agency` | Client stores at an agency |
| `sledge-freelancer` | Client stores as a freelancer or VA |

Also in this repo: **[53 task skills](tasks/README.md)**, one Shopify job each (fix zero-result searches, build bundles, read an A/B test, plan peak season…). Use a persona skill for a role, a task skill for one job; with both installed, the task skill takes the job.

Each skill runs its work through the Sledge connector. Without it, the skill shows what Sledge can do and how to set it up, and changes nothing.

## Set up Sledge

1. Install Sledge on your Shopify store: https://apps.shopify.com/sledge
2. In Claude, add a custom connector named **Sledge** with the URL `https://mcp.sledge-app.com/mcp`, then connect your store.

## Install a skill in Claude

1. Download the skill you want from [Releases](https://github.com/offstack/sledge-skills/releases) (a `.skill` file).
2. In Claude, open **Plugins → Add → Upload plugin** (in some Claude apps: **Customize → Skills → + → Create skill → Upload a skill**) and pick the file.
3. Make sure the Sledge connector is on in your chat, then ask Claude about your store.

### Claude Code

```
/plugin marketplace add offstack/sledge-skills
/plugin install sledge-skills@sledge
/plugin install sledge-tasks@sledge
```

## License

MIT. See [LICENSE](LICENSE).
