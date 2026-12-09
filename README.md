# mightyoaksupply.com

Mighty Oak Supply Co.'s EDC guide site: a blog and recommendation site only, with Amazon affiliate links. Mighty Oak sells nothing.

- GitHub Pages serves this repo on the domain with HTTPS. Every file here is generated: don't edit them by hand.
- Sources, build and checks live on the Mac mini at `~/Documents/Codex/Mighty-Oak/site/` (see `SITE.md` there). Build with `tools/build.py`, check with `tools/check.py`, then commit and push.
- Guides keep their old Shopify URLs: `/blogs/edc-guides/<handle>`. Feed: `/blogs/edc-guides.atom`.

DNS for mightyoaksupply.com is at Namecheap:
- `@` has four A records pointing at GitHub Pages: 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.
- `www` is a CNAME to mightyoaksupply.github.io.
- Email (Namecheap Private Email) and the TXT records are separate. Don't change them.

History: from 2026-11-13 to the relaunch, the domain redirected to https://www.youtube.com/@MightyOakSupply (commit 0259023). Reverting to that commit restores the redirect.
