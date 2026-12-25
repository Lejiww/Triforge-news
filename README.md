# Triforge news

What the [Triforge](https://github.com/Lejiww/Triforge) launcher shows on its home page, and the version it
announces. Triforge is a fan-made project with no link to Nintendo. The launcher reads one file, `news.json`, from the `main` branch of this repository:

    https://raw.githubusercontent.com/Lejiww/Triforge-news/main/news.json

A change pushed to `main` is seen by the launchers at their next start (GitHub may take a few minutes). With no internet, the launcher shows the
last copy it read, or the one it was built with.

## news.json

```json
{
  "latest": {
    "version": "1.0.0",
    "date": "2026-12-24",
    "url": "https://github.com/Lejiww/Triforge/releases/latest",
    "notes": "One plain sentence about this version."
  },
  "items": [
    { "date": "2026-12-24", "kind": "Update", "title": "A short title", "text": "One or two plain sentences.", "link": "https://..." }
  ]
}
```

## Publishing a news item

1. Add an object at the top of `items`:
   - `date`: the day, as `2026-12-24`. The launcher shows the five newest (three on a phone); **Older news** opens the whole list, so keep the old items.
   - `kind`: `Release`, `Update`, `Dev log` or `News` (shown above the title).
   - `title`: a few words.
   - `text`: one or two sentences, in plain words. No marketing tone, no technical terms.
   - `link` (optional): an `https` address opened in the player's browser when they click the item.
2. Check that the file is still valid JSON (`python -m json.tool news.json`).
3. Commit and push to `main`.

To correct an item, edit it and push: the launcher takes the online copy when its newest date is the same or newer
than the copy it has.

## Announcing a version

When a new version of Triforge is released, set `latest`:

- `version`: its number (`1.1.0`). Launchers of an older version then show "Triforge 1.1.0 is available" on their
  home page and in Settings > About, with a button that opens `url`.
- `date`: its release day.
- `url`: where the player gets it (`https`), usually the release page.
- `notes`: one sentence, shown in Settings > About.

The launcher never downloads a version by itself: the player goes to the page and decides.

Keep `src/Triforge.Launcher/news.json` of the Triforge repository the same as this file when a version is built: it
is the copy a new launcher shows before it has reached the internet.
