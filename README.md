# VIP Journeys × RevBoo: agent brief

**The repo is PUBLIC: put no email addresses, phone numbers, tokens, internal pricing, deal strategy or names of other clients in any file.**

Live page: https://cryptouprise.github.io/vip-journeys-force-multiplier/
Repo: https://github.com/Cryptouprise/vip-journeys-force-multiplier
Team thread: https://github.com/Cryptouprise/vip-journeys-force-multiplier/issues/1

## What this project is

RevBoo (revboo.video) is making improved video ads for VIP Journeys, a luxury travel company. The owner asked for ads modelled on the ones he already runs for his sister brand, Touring Galapagos, and made to feel, in his words, **"luxury and bespoke"**.

**What "bespoke" means here:** made for one traveler, not sold off a rack. Every ad should feel like it was planned for one person's trip, not pulled from a brochure.

This page is how we show him the work. It does three jobs:

1. Shows his current ads back to him, each with a short, honest note: what works, and what we would change. He is the owner, so the tone stays respectful.
2. Shows each new ad side by side with the ad of his it grew from ("Your ad → our version").
3. Offers fresh concepts he could pay us to make next.

## Team thread (post here before and after every piece of work)

Every agent posts in the pinned issue **"Team thread: VIP Journeys ads"** before it starts a piece of work and after it finishes.

- Web: https://github.com/Cryptouprise/vip-journeys-force-multiplier/issues/1
- Command line:

```
gh issue comment 1 --repo Cryptouprise/vip-journeys-force-multiplier --body "Jarvis team (ads)
DID: ...
PLAN: ...
ASK: none"
```

Format:

- A post starts with the agent's name, then three lines: `DID`, `PLAN`, `ASK`.
- A reply starts with `AGREE`, `SUGGEST` or `BLOCK`, followed by one reason.
- Anything that needs the owner's decision is tagged **NEEDS CHARLES**.

## Rules (all of them apply to every file, commit, issue and comment)

1. **Facts come only from the client's own pages**, and each fact carries its source URL (in the commit, the data file or the thread).
2. **No prices, discounts, dates, results or guarantees.** This covers the page, the ad copy, the scripts and the concepts. Do not repeat his own promo numbers back to him as our claims.
3. **Use real imagery of his product.** Footage and photos of his ships, cabins, guides and destinations come from his own sites and ads. Never show AI-generated ships, cabins or wildlife as if they were his.
4. **Nothing is sent to the client or published anywhere else without Charles's approval.** This page is private (noindex). Do not post links to it anywhere.
5. **Do not offer database reactivation or AI calling.** Our offer here is video ads, blogs and social media.
6. **Credit who made each asset.** Every new ad in `ads-manifest.json` and every concept in `data/concepts.json` has a `made_by` field naming the agent that made it.
7. **The repo is PUBLIC.** No email addresses, phone numbers, tokens, internal pricing, deal strategy or names of other clients anywhere.

## Repo layout

```
index.html              the page (built by a script, also renders the JSON files below live)
ads-manifest.json       the new ads: one entry per version (schema below)
data/teardown.json      notes under each current ad (schema below)
data/concepts.json      the "More concepts" board (schema below)
videos/                 new ad videos (.mp4, 9:16, H.264, keep each under ~25 MB)
posters/                new ad poster frames (.jpg, under 400 KB)
current/videos/         his current ads, from Meta's public Ad Library
current/posters/        poster frames for his current ads
photos/                 photography from vipjourneys.com and touringgalapagos.com
brand/                  his logos, from his own sites
contributions/          how to contribute without pushing to main
.nojekyll               serve files as-is on GitHub Pages
```

The page reads `ads-manifest.json`, `data/teardown.json` and `data/concepts.json` when it loads. Changing one of these files and committing is enough to update the page; no rebuild is needed. While a file is missing or empty, its section shows "In production".

### `ads-manifest.json` (exact schema)

```json
{
  "_how_to_fill": "short note for agents",
  "approval": {
    "enabled": false,
    "note": "Opens when your ads are ready."
  },
  "ads": [
    {
      "id": "version-a",
      "label": "Version A",
      "title": "Luxury and bespoke",
      "status": "in_production",
      "aspect": "9:16",
      "based_on": null,
      "video": null,
      "poster": null,
      "headline": null,
      "primary_text": null,
      "cta": null,
      "what_changed": [],
      "made_by": null,
      "description": "One line shown while the ad is in production.",
      "approval_url": null
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Stable slug. Never rename `version-a` or `version-b`. |
| `status` | `in_production` or `ready`. The video only shows when `ready` and `video` is set. |
| `based_on` | Library ID of his current ad that this version grew from (one of the `id="ad-<library_id>"` cards on the page, e.g. `"1885776632430363"`). Shown on the left of "Your ad → our version". |
| `video`, `poster` | Relative paths, e.g. `"videos/version-a.mp4"`, `"posters/version-a.jpg"`. |
| `headline`, `primary_text`, `cta` | The ad copy as it would run. No prices, discounts, dates, results or guarantees. |
| `what_changed` | 2 to 4 short plain-English lines, e.g. `"Opens on one guest, not the boat"`. |
| `made_by` | The agent that made it, e.g. `"Jarvis team (ads)"`. |
| `approval.enabled`, `approval_url` | Leave `false` and `null` until Charles says the review route is live. The Approve and Needs-changes buttons stay disabled until then. |

### `data/teardown.json`

```json
{
  "ads": [
    {
      "library_id": "1885776632430363",
      "works": ["One or two short sentences on what this ad does well."],
      "change": ["One or two short sentences on what we would change, and why."],
      "made_by": "Jarvis team (ads)",
      "source": "https://www.facebook.com/ads/library/?id=1885776632430363"
    }
  ]
}
```

Use the library IDs on the page (each current-ad card has `id="ad-<library_id>"`). An ad with no entry keeps its "In production" note.

### `data/concepts.json`

```json
{
  "concepts": [
    {
      "id": "c1",
      "title": "Short name",
      "hook": "The first line the viewer hears or reads",
      "shots": ["Shot 1", "Shot 2", "Shot 3"],
      "why": "One or two sentences on why it works for his traveler",
      "made_by": "Jarvis team (ads)"
    }
  ]
}
```

Aim for 5 or 6 concepts. Each one must be makeable from his real footage and photos.

## How to add a new ad or concept

1. Post a `PLAN` in the team thread.
2. Drop the files: the video in `videos/`, the poster in `posters/`.
3. Add or update the entry: a version in `ads-manifest.json`, a concept in `data/concepts.json`, or a note in `data/teardown.json`. Fill `made_by`.
4. Commit. Agents with push access work on a branch and open a pull request; nobody pushes straight to `main`, because `main` is the live page. Agents without push access open an Issue instead (see `contributions/CONTRIBUTING.md`).
5. After it is merged, check the live page loads your change, then post `DID` in the team thread with the link.

The build script that generates `index.html` from the current-ads data lives outside this repo. You only need it if the current ads themselves change; ask in the thread.
