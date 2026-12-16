# awesome-provider

Category-wise JSON repository for **Provider Store Lite**. Edit `categories.json` or the individual provider JSON files inside each category folder to update the app remotely via GitHub.

## Structure

```text
awesome-provider/
├── categories.json
├── movies/
│   ├── cinestream-4k.json
│   ├── filmbox-direct.json
│   ├── hdhub-vault.json
│   └── primereel-lite.json
├── tv_channels/
│   ├── freeview-streams.json
│   ├── global-live-tv.json
│   └── iptv-channels.json
├── series/
├── sports/
├── anime/
├── music/
├── news/
├── kids/
├── docs/
└── adult/
```

## Adding a Provider

1. Create a `<provider-name>.json` file inside the matching category folder (for example `movies/my-provider.json`).
2. Add `"my-provider.json"` to that category's `"providers"` array in `categories.json`.
3. Push to GitHub — the raw index URL is:

```text
https://raw.githubusercontent.com/<username>/awesome-provider/main/categories.json
```

## Supported `symbol` Values

`MOVIES`, `TV_CHANNELS`, `SERIES`, `SPORTS`, `ANIME`, `MUSIC`, `NEWS`, `KIDS`, `DOCUMENTARY`, `ADULT`
