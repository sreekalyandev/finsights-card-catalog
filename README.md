# Finsights credit card catalog

This is the list of Indian banks and credit cards that the Finsights app shows when you add a card.
The app downloads [`catalog/credit-cards.json`](catalog/credit-cards.json) at most once a day, so an edit here reaches installed apps without a new release.

## Editing

Edit `catalog/credit-cards.json` here on GitHub: open the file, click the pencil, then **Commit changes**.

```json
{
  "id": "hdfc_regalia_gold",
  "bank": "HDFC Bank",
  "name": "Regalia Gold",
  "network": "Visa / Mastercard",
  "tag": "Travel",
  "categories": ["TRAVEL", "SHOPPING", "REWARDS"],
  "annualFee": 2500,
  "feeWaiver": "Waived on ₹4L annual spend",
  "rewards": "4 RPs per ₹150",
  "lounge": "12 domestic + 6 international visits/year",
  "forexMarkup": "2.0%"
}
```

### Rules

- **Never change or reuse an `id`.** Saved cards in people's apps link to it. To retire a card, delete its entry.
- `id` may use only lowercase letters, digits and `_`.
- `bank`, `name` and `annualFee` are required.
- `annualFee` is in rupees. Use `0` for a free card.
- `categories` may only contain:
  `CASHBACK`, `SHOPPING`, `TRAVEL`, `DINING`, `GROCERIES`, `FUEL`, `UTILITIES`, `UPI`, `ENTERTAINMENT`, `REWARDS`.
- Set `"updated"` to the date of your edit.
- Leave `"schemaVersion"` at `1`.

The app checks every download. A broken file is ignored and apps keep the list they already have, so a typo can't break anyone's app.
The check in this repo's **Actions** tab runs on every commit and turns red if the file has a problem.

Card terms change often, so verify them against the bank's official MITC.
