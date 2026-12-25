# GarbhaCare – Dr. Bhagyashree Yewale

Static website (plain HTML/CSS, no build step) for www.garbhacare24.com.

## Hosting on GitHub Pages
1. Push these files to the repo's `main` branch.
2. Repo → Settings → Pages → Source: "Deploy from a branch", Branch: `main` / root.
3. Custom domain: `www.garbhacare24.com` (already set in `CNAME`), then tick "Enforce HTTPS" once it appears.

## DNS at IONOS (garbhacare24.com)
| Type  | Host | Value                  |
|-------|------|------------------------|
| CNAME | www  | shubhamk-339.github.io |
| A     | @    | 185.199.108.153        |
| A     | @    | 185.199.109.153        |
| A     | @    | 185.199.110.153        |
| A     | @    | 185.199.111.153        |

Remove any existing A/AAAA/CNAME records for `@` and `www` first.

## Editing
- OPD timings: the `SCHEDULE` object near the bottom of `index.html`.
- Photos: `assets/`. Replace gallery "photo coming" boxes with `<figure><img src="assets/…"></figure>`.
