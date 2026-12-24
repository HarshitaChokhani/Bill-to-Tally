# Tally Bill Entry

Turns a photo or PDF of a printed GST bill into a purchase or sales voucher in TallyPrime. A person checks every bill before it is sent.

## How it works

1. You choose the pages of one bill in a local web page.
2. A vision model (Google Gemini or Claude) copies the bill into structured data.
3. The app matches the party, ledgers and stock items to the names already in Tally.
4. You compare the result with the bill and fix anything marked red.
5. The app sends the voucher to TallyPrime over its local XML interface, as an Optional voucher by default.

## Checks before anything is sent

- Quantity x rate (less any line discount) must equal the amount on every line.
- Items, discount, tax and round off must add up to the total printed on the bill.
- The purchase or sales ledger must belong to the right account group.
- A bill already sent through the app needs a second confirmation.
- An item without a unit triggers a warning, because Tally can't store its quantity.
- When HSN and GST are added to existing items, one item is changed and read back before the rest.

## Requirements

- Windows with TallyPrime open and a company loaded
- Python 3.10 or newer (no extra packages)
- A Gemini or Claude API key

## Setup

1. In TallyPrime, open F1 > Settings > Connectivity. Set it to act as Both, on port 9000.
2. Download this repository and double-click `start.bat`.
3. Open Settings in the page that appears, and paste your API key.

Take a Tally backup first, and try the app on a copy of your company.

## Files

| File | Purpose |
|---|---|
| `app.py` | Local server, bill reading, matching, checks and Tally XML |
| `page.html` | The review page |
| `start.bat` | Starts the app on Windows |

## Privacy

Bill pages are sent to the AI provider you choose. Check its data terms, especially on a free tier. The API key, sent-bill log and saved choices stay in local files, which `.gitignore` keeps out of Git.

## Limits

- One GST rate per bill when creating stock items.
- Party ledgers must already exist in Tally.
- Early version: used on very few real bills, with no accuracy figures yet.

Built with AI assistance.
