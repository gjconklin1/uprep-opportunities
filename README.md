# Seattle summer opportunities — deployable site

A plain static site. A handful of files, no build step, no server, no dependencies.
Drop it on any static host and it works.

| File | What it is |
| --- | --- |
| `index.html` | The whole page: 215 programs, filters, search. Self-contained — the data is embedded, so no API, no database, nothing to keep running. |
| `list.md` | A compact one-line-per-program index. **This is the file the Claude button points at**, and its size is deliberate — see below. |
| `list-full.md` | The same 215 programs with full descriptions. What the "Download the list" button gives a human. |
| `list.csv` | The same list for Excel or Google Sheets. |
| `robots.txt` | Allows search engines to index the page. Delete it if you would rather the page stay unlisted. |
| `.nojekyll` | Empty, and load-bearing on GitHub Pages. Without it Pages runs Jekyll, which converts `.md` files to HTML — which would silently break `list.md`, the file the Claude button points at. Harmless everywhere else. |

## Why this version exists

The Claude artifact version of this page has two limits that only show up once
real families use it:

1. **The in-page question box does not work for them.** It needs a Claude
   account entitled to run it. A signed-out parent sees "your account cannot
   run it."
2. **Claude cannot read a claude.ai artifact URL.** Web fetching refuses those
   links, and the artifact-reading tool only reaches artifacts inside the
   owner's organisation. So a chat pointed at the artifact link answers from
   general knowledge while appearing to use the list.

On an ordinary web host both problems disappear. The "Open a Claude chat"
button builds its prompt from `location.href` at run time, so it points at
wherever you deploy this with no URL to edit.

## Why there are two Markdown files

Tested against the live site, and the result shaped the design:

- **`index.html` could not be fetched at all.** At ~360 KB it is too big, so a
  chat pointed at the page itself would fail.
- **A single fetch truncates at about 100,000 characters.** The full list is
  ~290,000, so a chat pointed at it would silently read A through F and miss
  two thirds of the programs — while sounding perfectly confident.

So `list.md` is a compact index of all 215 programs at ~66,000 characters,
which fits whole in one fetch. The prompt points there, and tells Claude where
to find `list-full.md` if it needs depth on a particular program.

**If you add programs, keep an eye on that number.** The build prints the
character count and warns if it crosses 95,000. Past that, the index needs
trimming or splitting, or chats will start silently losing the tail of the
alphabet.

## Deploying

### Netlify or Cloudflare Pages — no account setup, about a minute

1. Go to <https://app.netlify.com/drop> (or Cloudflare Pages → Create → Upload).
2. Drag this whole folder onto the page.
3. You get a live URL immediately. Rename it in Site settings if you want
   something readable.

This is the fastest route and needs no Git.

### GitHub Pages

1. Create a new **public** repository on your personal account, e.g.
   `gjconklin1/uprep-opportunities`.
2. Upload these files to the repository root — the web uploader is fine.
3. Settings → Pages → Source: **Deploy from a branch** → Branch `main`,
   folder `/ (root)` → Save.
4. The site appears at `https://gjconklin1.github.io/uprep-opportunities/`
   within a couple of minutes.

Note that a repo named `gjconklin1.github.io` would serve at the shorter
`https://gjconklin1.github.io/` instead.

### Your own domain

All three hosts above take a custom domain in their settings. If you would
rather it live under a UPrep-adjacent name, that is a DNS CNAME and nothing
more.

## Updating it later

Replace the three files. There is no build step and no state to migrate — a
visitor's saved filters live in their own browser and survive a replacement.

## Before you publish

Two things worth deciding deliberately, because a real domain changes how the
page reads:

**A real URL implies endorsement in a way a Claude artifact does not.** The
artifact carries a "content is user-generated and unverified" banner and reads
as something a parent assembled. A page at a real address reads as the PGA's
published guidance. The disclaimer in the page header says plainly that
confirming a detail is not a recommendation, that nothing has been vetted or
endorsed, and that families should judge for themselves — read it once more
with that shift in mind and decide whether it needs to be stronger.

**Whose name is on it.** The page currently carries neither yours nor the
PGA's. Once it has its own address, that stops being a neutral default and
becomes a choice.

## What the page does not do

No analytics, no cookies, no tracking, no network calls of any kind. The only
thing stored is the visitor's filter selection, in their own browser. Nothing
leaves their machine.
