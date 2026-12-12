# The Plunder Reef website

Three things the stores and AdMob need, in one small static site:

| Page | Used for |
| --- | --- |
| `index.html` (the `#support` part) | **Support URL** (App Store Connect), **Website** (Play Console) |
| `privacy.html` | **Privacy Policy URL** in both stores, and in AdMob |
| `app-ads.txt` | AdMob checks it to confirm the ads in the game are yours |

The art in `img/` is copied from `assets/sprites`. There's nothing to build: the files are the site.

## 1. Fill in the blanks

- Done: the contact email and the maker name (Dean Fields) are filled in.
- `app-ads.txt`: once your AdMob account exists, open **AdMob → Apps → View all apps →
  app-ads.txt → How to set up app-ads.txt**, copy the line it shows (it has your `pub-…` ID in it)
  and put it in the file in place of the commented-out example.

Preview locally from the project folder with `python3 -m http.server 5190 --directory site`, then open
http://127.0.0.1:5190.

## 2. Put it online (free): Netlify

AdMob looks for `https://<your site>/app-ads.txt`, at the very top of the site, so the host must
serve the site at its root. Netlify does, with no git needed:

1. Make a free account at https://app.netlify.com/signup (signing in with GitHub or email is fine).
2. Go to https://app.netlify.com/drop and drag the whole `site` folder onto the page.
3. It gets a random address like `jolly-otter-123.netlify.app`. In the project's settings, change
   its name to `plunderreef` (or the nearest free name) to get `https://plunderreef.netlify.app`.
4. Check https://plunderreef.netlify.app/app-ads.txt opens and shows your line.

To update the site later: open the project's **Deploys** page and drag the `site` folder on again.

(GitHub Pages works too, but only as a *user* site: a repository named exactly
`<your-github-name>.github.io`. A normal project repository is served under `/repo-name/`, and
AdMob won't find `app-ads.txt` there.)

### Your own domain (optional, ~$10–15 a year)

A domain like `plunderreef.com` (check it's free first) looks more trustworthy on a store page and
stays put if you ever change host. Buy it from any registrar, then add it in Netlify under
**Domain management** and follow its steps. If you do it, do it before the store listings go live,
since AdMob ties `app-ads.txt` to the website on the listing.

## 3. Put the addresses in the stores

| Where | Field | Address |
| --- | --- | --- |
| App Store Connect → the app → App Information | Privacy Policy URL | `…/privacy.html` |
| App Store Connect → the version page | Support URL | `…/#support` |
| App Store Connect → the version page | Marketing URL | the site's home page |
| Play Console → Store presence → Store settings → Store listing contact details | Website | the site's home page |
| Play Console → Policy → App content → Privacy policy | Privacy policy | `…/privacy.html` |

Fill **both** Apple's Support URL and Marketing URL with this site, and Google's Website, so
AdMob finds `app-ads.txt` from either store. AdMob can take up to 24 hours to check it after the
listing is live; **AdMob → Apps → app-ads.txt** shows the status and has a button to check again.

## 4. Keep it true

The privacy policy describes the game as it is now: no accounts, saves on the phone, purchases
through RevenueCat, rewarded ads through AdMob, no analytics. If any of that changes (an analytics
or crash-reporting tool, accounts, cloud saves, a new ad network), update `privacy.html` and its
date first, and the stores' privacy forms (Apple's App Privacy, Google's Data safety) to match.
It's written in plain terms, not by a lawyer.
