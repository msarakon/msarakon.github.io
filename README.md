# msarakon.github.io

## Refresh lunch menus

From the repository root, run:

```sh
python3 skruudaava/fetch_menus.py
```

This fetches the restaurant menus and updates the cached files in `skruudaava/data/`. An internet connection is required. If a restaurant's fetch fails, its existing cached menu is kept; the script exits with an error only if every fetch fails.

The lunch page only displays a menu if its cache was fetched on the current Helsinki date and contains a matching menu for that date. Otherwise, it shows a status message and a link to the restaurant's menu.

Menu requests include a unique query parameter and a no-cache header to avoid stale restaurant-side page caches.