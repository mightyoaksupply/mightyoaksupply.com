# mightyoaksupply.com redirect

mightyoaksupply.com was retired on 2026-11-13. GitHub Pages serves this repo on the domain with HTTPS, and every page sends visitors to https://www.youtube.com/@MightyOakSupply:
- `index.html` handles the home page.
- `404.html` catches every other path, so old article links land on the channel too.

DNS for mightyoaksupply.com is at Namecheap:
- `@` has four A records pointing at GitHub Pages: 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.
- `www` is a CNAME to mightyoaksupply.github.io.
- Email (Namecheap Private Email) and the TXT records are separate. Don't change them.

Background and undo steps are in `../mightyoak-site-phase2/retirement/README.md`.
