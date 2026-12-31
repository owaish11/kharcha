# Kharcha — expense tracker

A small phone-first expense tracker. The app reads every entry from `data.json` in this repo, so an entry can be added by editing that file and pushing it — no build step, no database.

Live: https://owaish11.github.io/kharcha/

## Files

- `index.html` — the whole app (HTML, CSS, JS in one file). No dependencies, no build.
- `data.json` — the entries. This is the only file to touch when adding a kharcha.

## How to add an entry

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
| `status` | `due` (not paid yet) or `paid`. |
| `note` | optional second line of detail. |

Totals (month total, due, paid) are computed by the app from the entries, so never write a total into the file.

The app fetches `data.json` with a cache-busting query and re-fetches whenever it comes back to the foreground, so a new entry shows up on the next open.
