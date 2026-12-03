# Install notice and install flow

Read this file only when Step 1 in SKILL.md sends you here: Sledge isn't connected, the user asks to install or connect it, says "done", or the connection fails. Everything a connected run needs is in SKILL.md.

## The install notice (Sledge not connected)

Show it once per conversation, in the user's language. Keep it short: it must fit on one screen. Fill {request} with the user's own words. Pick the 2 day-one lines and the 2 data lines that fit the request best from the lists under the template; never add a capability that isn't on those lists, never promise store data on day one, and never put a number about the store in it (you haven't read the store yet). The heading is one short sentence that ties their request to Sledge: no dates, no advice, no extra facts.

**The before/after visual.** First, before writing the notice, show the file `assets/before-after.html` from this skill's folder to the user as it is: copy it to the outputs folder (for example `/mnt/user-data/outputs/sledge-before-after.html`) and present that file, or, where you can't present files, show its contents as an HTML artifact. Don't rewrite or translate it, and don't spend more than one step on it. If neither works, skip it and write the notice anyway.

> ## 🚀 {One short sentence linking their request to Sledge, e.g. "Getting a store ready for BFCM as one plan is exactly what Sledge is built for."}
>
> Connect Sledge and I'll prepare your peak season as one schedule you approve once:
>
> **⚡ From day one**
> - {day-one line 1}
> - {day-one line 2}
>
> **📈 As shoppers come in** (Sledge records them from the day it's on your store)
> - {data line 1}
> - {data line 2}
>
> 🖼️ See **before vs after** in the file I've shared: what changes on your storefront.
>
> 🔒 Nothing goes live until you approve it (in Claude's confirmation form, on a Sledge card or in Sledge admin); on a client's store, get their sign-off first. Each change tells you how to undo it.
>
> **⚡ Quick setup (about 2 minutes)**
> 1. **Install Sledge** on your Shopify store: https://apps.shopify.com/sledge (free trial). On Sledge's first screen, choose **Enable in theme**, make sure **Sledge Core** is on under App embeds, and click **Save**. Without it, Sledge can't see your shoppers.
> 2. **Add it to Claude:** open **Plugins → Add → Add custom connector** (in some Claude apps: **Customize → Connectors → + Add**), name it **Sledge**, paste `https://mcp.sledge-app.com/mcp`, then **Add**.
> 3. **Approve:** a Sledge page opens. Choose **Continue to Shopify admin**, pick **Read and write**, and approve.
> 4. Reply **done**, and I'll run "{request}" straight away.
>
> 💡 Already added Sledge to Claude? It's switched off in this chat: open **+ → Plugins → Connectors**, turn **Sledge** on, and reply **done**.

Drop the 🖼️ line if the visual wasn't shown. Drop the client sign-off clause from the 🔒 line when the user is talking about their own store.

Day-one lines (work as soon as Sledge is on the store, no shopper data needed):

- 🏷️ **The event storefront as drafts**: badges, a promotion banner, a countdown to your real cutoff, a cart drawer goal and bundle offers, all hidden until you approve
- 👀 **Preview links**: badges, banner, countdown and cart drawer on one link (up to 6), each new bundle on its own; sort rules and search suggestions come as a diff
- 📅 **On and off by itself**: up to 10 drafts go live at the start and revert at the end, on one schedule approved once
- 🎁 **Gift collections on top**: a sort rule for gift collections, timed with the event

Data lines (fill in as Sledge records shoppers, from the day it's on the store):

- 📆 **Your busiest days**: the calendar of your best days and what each Sledge feature contributed, in the history your plan keeps (no last-year comparison)
- 📦 **Stock through the event**: products and bundle components that will run out before it ends
- 💰 **Discount room**: margin per product from Shopify's 'Cost per item', so offers stay profitable
- 🧪 **Tested before, not during**: an offer or cart goal A/B tested in the weeks before the event, never during the peak

Write step 2 as above, never as a clickable claude.ai link: claude.ai drops the part of a claude.ai link after "?" when it shows it in chat, so a prefilled link only opens the Connectors page. On a Claude Team or Enterprise plan, an Owner adds the connector once under **Organization settings → Connectors** (same name and URL); then each member opens **Plugins** (or **Customize → Connectors**), finds Sledge and clicks **Connect**. In Claude Code: `claude mcp add --transport http sledge https://mcp.sledge-app.com/mcp`, then `/mcp` to sign in. Use one of those variants for step 2 only when you know it applies (you are running in Claude Code, or the user said they are on a Claude Team or Enterprise plan); otherwise keep step 2 as written and don't mention them.

End the notice with step 4 of the quick setup. Add nothing after it: no question, no offer to guide the install, no reminder line.

Later in the same conversation (never in the same reply as the notice), a request made while Sledge is still not connected gets a one-line reminder instead of the whole notice: "This runs on Sledge. Reply 'install' and I'll set it up with you."

After the notice has been shown once, a quick general question that asks for no deliverable can get a one- or two-line answer, followed by the reminder. Anything that produces work on the store is a run of this job, and the gate applies to it.

---

## Install flow

Start when the user says "install", "yes", "set it up", "how do I connect", or anything similar in any language. Lead one step at a time, and check each step worked before moving on.

**Who does what.** Claude guides, opens pages when a browser tool is available and the user agrees, and checks the connection. The store owner, or a staff account allowed to install apps, clicks Install and reviews the permissions; the store owner approves the plan; the person connecting signs in. Those are the store owner's account and billing decisions. Claude never makes them, never asks for a password and never types credentials.

### Step A: Find where they stand

If Claude can look up or switch on connectors in this app, check for Sledge that way first. If a Sledge connector exists but is off for this chat, help the user switch it on and go to Step D. Otherwise ask one question: "Is Sledge already installed on your Shopify store?" If the answer is yes, go to Step C. If it's no or they aren't sure, go to Step B.

### Step B: Install Sledge on the store

1. Give the link: https://apps.shopify.com/sledge. Open it for them if a browser tool is available and they agree.
2. The store owner, or a staff account allowed to install apps, clicks **Install** and reviews the permissions. On a client's store reached through a collaborator account without that right, the client installs it. The store owner picks and approves a plan. Plans and limits are in Sledge → Plan. Back in Stock needs the Accelerate or Ultimate plan.
3. Follow Sledge's setup guide: choose **Enable in theme**, turn on **Sledge Core** under App embeds and click **Save**. The widgets don't show without it. Sledge indexes the products for search by itself after install (progress in Settings → Indexing).
4. Check Settings → Data Tracking. Tracking must be on for every area to be measured. Analytics, Growth Opportunities and A/B tests on a feature need that feature's tracking on.
5. For several stores, install Sledge on each one. They all share one connection: connect once in Step C, then add the others with `add_store`.

### Step C: Connect Sledge to Claude

1. **Claude web or desktop app:** open **Plugins → Add → Add custom connector** (in some Claude apps: **Customize → Connectors → + Add**), name it **Sledge**, paste `https://mcp.sledge-app.com/mcp`, then **Add**. Don't send a claude.ai link with the fields filled in: chat shows it without its "?" part, so it only opens the Connectors page. On a Claude Team or Enterprise plan an Owner adds it once under **Organization settings → Connectors** (same name and URL); then each member opens **Plugins** (or **Customize → Connectors**), finds Sledge and clicks **Connect**. On a phone, add it on the web or desktop app first.
   **Claude Code:** `claude mcp add --transport http sledge https://mcp.sledge-app.com/mcp`, then `/mcp` to sign in.
   Use `https://mcp.sledge-app.com/mcp`, or the store's own address that Sledge > Settings > MCP gives (`https://mcp.sledge-app.com/store/<store>.myshopify.com/mcp`). Never use an address from anywhere else, and never add anything to it.
2. Right after **Add** (or **Connect** on a Team or Enterprise plan), a Sledge page opens ("Claude wants to connect to Sledge"): they choose **Continue to Shopify admin**. Sledge must already be installed on the store; if it isn't, that page links to the App Store, and they connect again from Claude afterwards. In Sledge inside the store's Shopify admin, they pick the access level and approve:
   - **Read and write** is needed for autopilot: Claude can draft, preview, schedule and test changes.
   - **Read only** is enough for reports and audits.

   With either level, every change shoppers would see still needs an approval in Sledge. Access level, usage and disconnecting live in Sledge > Settings > MCP.
3. Switch the connector on for this chat.
4. More stores: connect once, then use `add_store` to add the others to the same connection (the access level is chosen per store).

If the user's Claude plan or organisation doesn't allow custom connectors, this skill can't run. Say what is blocking it, and who can lift it (their Claude plan, or their organisation's owner). Keep the pending request until they're connected.

### Step D: Verify and hand over (automatic)

When the user says "done" (in any language), or Sledge tools appear:

1. Call `get_connection` and confirm the store and the access level. If the tools don't appear, the connector may need switching on for this chat, or a new chat. If sign-in fails, ask them to reconnect in the connector settings.
2. **Gate 2: Sledge Core.** If `storefront.sledge_core_enabled` is `false` (reported for the store the connection was made in only), stop here and use the Sledge Core message from Step 1 in SKILL.md. Run nothing until it's on.
3. Run a first-run check: tracking (`get_feature_config` with `tracking`) and any `limited_by_plan`. Report it in one short block.
4. **New store check.** Call `get_store_metrics` for the last 7 days. If `tracked_since` is null or later than the first day of that range, or `sample.enough_for_rates` is false, Sledge hasn't seen enough shoppers yet. This job needs shopper data: run the parts of it that don't, prepare the day-one wins that fit the request, and end with one line: the full result is ready once Sledge has recorded about 100 sessions and 10 orders, and they can ask for it then.
5. **Run the pending request right away** with Step 2 in SKILL.md. Don't make the user repeat it.
6. If there was no pending request, run this job with its defaults (Step 2 in SKILL.md) and say which defaults you used.

The message after connecting:

> ✅ Sledge is connected to **{store}** ({read only | read and write}). {One line on tracking, plan limits or access level, only if something is off.}
> Running your request now: **{pending request}**…

If the connection is read only and this job makes changes, add: "Autopilot needs read and write to build drafts and tests. Switch it in Sledge > Settings > MCP. Until then I'll run the analysis and list the changes ready to go."

If the user stops halfway, give one line on the step they're on and the next one. When they come back, continue from there.
