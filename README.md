# finances-site

The public pages of the Finances iPhone app, served by GitHub Pages from `main`, `/` (root).

| page | what |
|---|---|
| `index.html` | what the app is |
| `support.html`, `privacy.html` | the App Store listing's support and privacy URLs |
| `join/` | a shared group's invite link: `…/join/#<group key>`. Hands the fragment to the app as `expensemanager://join#…`. The fragment never reaches a server |

Later: an `apple-app-site-association` at `.well-known/` so the invite opens the app directly
(universal link). It needs the Associated Domains capability on the App ID first, ticked by hand
at developer.apple.com — the API key cannot add it.
