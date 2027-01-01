# Kharcha — expense tracker

A small phone-first expense tracker. Entries come from two places: `data.json` in this repo (so Instinct can add them from a voice note) and the in-app form (so he can add them himself on his phone). Both are shown in the same list and the same totals.

Live: https://owaish11.github.io/kharcha/

## Files

- `index.html` — the whole app (HTML, CSS, JS in one file). No dependencies, no build.
- `data.json` — entries added from this side. This is the file to touch when adding a kharcha from a voice note.

## Adding an entry from the repo (Instinct)

Append one object to the `entries` array in `data.json`, then push to `main`:

```json
{
  "id": "2027-01-05-1",
  "date": "2027-01-05",
  "title": "Petrol",
  "category": "other",
  "amount": 500,
  "status": "paid",
  "note": "Bike tank full"
}
```

| field | what it is |
| --- | --- |
| `id` | unique, any string. Convention: `YYYY-MM-DD-N`. |
| `date` | `YYYY-MM-DD`. Decides which month the entry shows under. |
| `title` | what the money went on, shown in bold. |
| `category` | `emi`, `bill`, `food` or `other`. Only changes the icon colour. |
| `amount` | rupees, a number. No commas, no currency symbol. |
| `status` | `due` (udhar, not paid yet) or `paid`. |
| `note` | optional second line of detail. |

Totals (month total, due, paid) are computed by the app from the entries, so never write a total into the file.

## Adding and deleting in the app (his phone)

- **"＋ Naya kharcha"** opens a form: amount, naam, date, and Paid / Udhar. Saved entries live in the phone's browser (`localStorage`, key `kharcha.v1`), not in `data.json`, so they stay on that phone and are not visible to anyone else.
- **×** on a row removes it. A locally added entry is deleted outright. An entry that came from `data.json` is hidden on that phone only (its id is kept in the same localStorage key); the repo file is untouched.

Both kinds of entry count towards the same totals. The app fetches `data.json` with a cache-busting query and re-fetches whenever it comes back to the foreground, so a pushed entry shows up on the next open.
