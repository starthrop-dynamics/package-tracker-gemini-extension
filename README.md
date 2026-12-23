# Package Tracker · Starthrop

Ask Gemini CLI about your parcels. This extension connects [Package Tracker](https://starthrop.com/en/package-tracker/) by Starthrop Dynamics — more than 1,270 carriers and national postal services in one tracking engine, in 39 languages, on [iPhone, iPad and Apple Watch](https://apps.apple.com/app/id6826937786), [Android](https://play.google.com/store/apps/details?id=com.starthrop.packagetracker), the web and the Chrome and Firefox extensions (the Edge extension once it leaves review, Apple TV and Apple Vision Pro coming soon) — to Gemini CLI through its remote MCP server.

## What you can do

The same tools as in Package Tracker for Claude and ChatGPT:

- **My deliveries** (`list_shipments`): your parcels with carrier, status and latest event, plus the purchases still waiting for a tracking code.
- **Track my parcel** (`track_shipment`): status and full history of one delivery, newest first, at the carrier's local time.
- **Add tracking codes** (`add_shipments`): paste a shipping email or a list of codes; Gemini shows the codes found and adds them only after you agree.
- **Bought, no code yet** (`add_purchase`, `list_purchases`, `add_tracking_to_purchase`, `delete_purchase`): save an order before the shop sends the tracking code, and add the code when it arrives. The purchase becomes a tracked delivery.
- **Organise** (`rename_shipment`, `archive_shipment`, `unarchive_shipment`, `delete_shipment`): the same as in the app; deleting asks first.
- **Check now and carrier** (`refresh_shipment`, `confirm_carrier`, `reject_carrier`): check a delivery with its carrier now, or choose the right carrier.
- **Postcode on the label** (`get_shipment_postcode_status`, `set_shipment_postcode`): when a carrier needs the recipient's postcode and it differs from yours, give the one on the label.
- **My account** (`get_account`, `update_profile`, `get_address`, `update_address`, `update_preferences`, `get_plan`): see your details, fix your name or phone, change your address and your notification settings, and see your plan. The email address is changed in the app; `change_email` tells you where.
- **Connections** (`list_connections`, `start_connection`, `disconnect_connection`): connect Amazon, eBay, Mercado Livre, AliExpress, Outlook, Telegram and more — you approve on your phone or browser — or disconnect one (it asks first, and nothing you already have is deleted).

Try:

- "Which of my packages are still on the way?"
- "What is the latest update on my AliExpress order?"
- "Add the tracking numbers from this email: …"
- "I bought an air fryer at El Corte Inglés; save it until the tracking code arrives."
- "Connect my Amazon account." / "Update my address to …"

## Install

```bash
gemini extensions install https://github.com/starthrop-dynamics/package-tracker-gemini-extension
```

Restart Gemini CLI. The first time a tool is used, Package Tracker's sign-in opens in your browser (it must run on the same computer). If it does not open, run `/mcp auth package-tracker` inside Gemini CLI.

When you connect, Package Tracker asks you to choose:

- **Read** (required): your parcels, purchases and account details (profile, address, connections and preferences).
- **Changes** (optional): adding and organising parcels and updating your account (address, profile, preferences and connections) when you ask; actions such as disconnecting a connection always ask first.

Requires a Package Tracker account — [create one for free](https://package-tracker.starthrop.com/).

After an update, run `gemini extensions update package-tracker` and restart Gemini CLI to see the new tools (with the direct connection below, remove it and add it again).

### Without the extension

```bash
gemini mcp add --transport http package-tracker https://package-tracker.starthrop.com/mcp
```

## Privacy

The assistant only sees your own account when you ask: your deliveries, purchases, profile, address, connections and settings. It never sees passwords, tokens of connected accounts or documents. Deleting your account is only possible in the app. Your conversations with the assistant are handled by Google under its own terms. See the [Package Tracker privacy policy](https://starthrop.com/en/package-tracker/privacy/) and [terms of use](https://starthrop.com/en/package-tracker/terms/).

To disconnect, open **Profile › Connections** in Package Tracker and choose **Disconnect**, or uninstall the extension with `gemini extensions uninstall package-tracker`.

## Support

- Documentation: https://starthrop.com/en/package-tracker/assistants/
- Email: support@starthrop.com (Portuguese and English). We will never ask for your password.

© Starthrop Dynamics
