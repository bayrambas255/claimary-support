# Claimary — Support & Catalog

This repository serves two purposes for the **Claimary** iOS app
(*Claimary: Subscription Tracker* on the App Store):

1. **Support page** at `/` — answers to common questions, contact information, privacy
   policy excerpts. Hosted via GitHub Pages so it's always reachable from inside the app
   ("Help" link in Settings) without needing to ship a release.
2. **Live price catalog** at `/v1/templates.json` — anonymous read-only JSON consumed by
   the app's `RemoteCatalogService`. Updating a price here is the only way Claimary
   notices real-world price changes between App Store releases.

No backend, no analytics, no per-user data. Just static files served by GitHub Pages.

## Updating prices

When a provider raises (or drops) a subscription price:

1. Open `v1/templates.json` and edit the `overrides` map. The key is the
   `SubscriptionTemplates.Template.id` from the iOS project (e.g. `"netflix"`,
   `"spotify"`, `"chatgptplus"`).
2. Bump `version` and refresh `updatedAt`.
3. Commit and push. GitHub Pages propagates within ~30 seconds.

Example — Netflix Turkey raised the Standard tier from ₺229.99 to ₺249.99:

```json
{
  "version": 2,
  "updatedAt": "2026-06-15T09:00:00Z",
  "minAppVersion": "3.2",
  "overrides": {
    "netflix": {
      "TR": { "amount": 249.99, "currency": "TRY" }
    }
  }
}
```

The next time a Claimary client refreshes (weekly cadence, or any user-triggered
refresh), it picks up the new amount and starts surfacing the "price may have changed"
suggestion to users still recorded at the old amount.

## Schema

```json
{
  "version":       <int>,         // bump on every change
  "updatedAt":     <ISO-8601 UTC>,
  "minAppVersion": <semver>,      // hint for clients; not enforced today
  "overrides": {
    "<templateId>": {
      "<ISO country code>": { "amount": <number>, "currency": "<ISO 4217>" }
    }
  }
}
```

Country codes follow the same convention as the in-app catalog (`"TR"`, `"US"`, `"UK"`,
etc.). `currency` is ISO 4217 (`"USD"`, `"TRY"`, `"EUR"`, ...). The amount is the
recurring price for the service's most common single-user tier.
