# Project screenshots

Drop your screenshots here using **exactly these filenames** — `index.html`
already points at them, so nothing else needs editing:

| File                            | Project                | Shown as              |
| ------------------------------- | ---------------------- | --------------------- |
| `quartz.png`                    | Quartz                 | Mobile API + admin panel |
| `automobile-federation.png`     | Automobile Federation  | Back-office + public site + API |
| `dropsystem.png`                | DropSystem             | Web API + MVC application |
| `lunchbox.png`                  | LunchBox               | Web API + Angular SPA |
| `gym-management.png`            | Gym Management System  | ASP.NET Core MVC |
| `ecommerce-api.png`             | E-Commerce API         | ASP.NET Core Web API |

Any file that is missing degrades to a hatched "screenshot pending" panel, so
the page never shows a broken image — you can add them one at a time.

## What makes a good shot here

- **Aspect ratio** — the frame is `16:10` and crops from the top. Anything
  wider than that is fine; very tall screenshots get cut off at the bottom.
- **Width** — aim for `1600–2000px` wide. The frame renders at roughly 560px on
  desktop, so that covers retina without wasting bytes.
- **Weight** — keep each file under ~300KB. These are the heaviest thing on the
  page; a 3MB PNG will make the site feel slow on mobile. Run them through
  [squoosh.app](https://squoosh.app) or `pngquant` first.
- **Chrome** — leave your browser's own toolbar and tabs out of the capture. The
  page draws its own window frame around the shot, so a second one looks wrong.
- **Zoom** — capture at 100% browser zoom, full-screen window.

## Before you commit company screenshots

Four of these (Quartz, Automobile Federation, DropSystem, LunchBox) are private
company systems on TFS. Check each shot for anything that should not be public:

- real customer or employee names
- national IDs, licence plates, phone numbers, addresses
- invoice amounts, claim values, internal pricing
- internal hostnames, IP addresses, tenant names, tokens in the URL bar

Prefer a seeded/demo tenant. If you must use real data, blur it *in the image
file itself* before committing — a CSS blur is trivially removed, and once a
screenshot is pushed to a public repo it stays in the git history.

## Adding more than one shot per project

The lightbox reads whatever `<img>` sits inside `.shot-view`. To show a second
angle, duplicate the `<figure class="shot">` block inside the same
`<article class="card">` — the layout and lightbox pick it up automatically.
