# presk-website

The site served at `presk-lang.org`: a static page in `site/`, published
by GitHub Pages from `github.com/presk-lang/presk-website` through the
workflow in `.github/workflows/pages.yml`. The canonical repository is on
the GitLab (`origin`, `git.sophia.minesparis.psl.eu:presk/presk-website`);
GitHub (remote `github`) is the mirror Pages builds from, pushed by the
user.

- `site/index.html` — the landing page. No build step, no JavaScript, no
  external fonts or scripts: the page is the file.
- `site/gpt/index.html` — the pipeline view of a small GPT, a document the
  compiler wrote (`presk explain --format html` at 0.17.1, on a copy of the
  program whose header comment is one sentence shorter), copied byte for
  byte on 2026-11-13: one file with its own scripts and fonts, which loads
  nothing else. The landing page's section "A whole network" links to it.
- `site/CNAME` — the custom domain, read by GitHub Pages.
- `site/style.css` — the page's style.
- `docs/dns-ovh.md` — the records to enter in the OVH DNS zone, and the
  Pages settings.
- `CLAUDE.md` — guidance for coding agents.

Prepared 2026-09-26; the content brought to compiler version 0.17.1 on
2026-11-09 (the plan: `presk-project/docs/publication-2026-11-09.md`), then
to 0.17.2 on 2026-11-13, to 0.18.0 on 2026-11-16, to 0.18.2 on 2026-11-19
and to 0.19.0 on 2026-12-01 (the pipeline view stays the one 0.17.1 wrote). To
publish, in this order: the DNS records of `docs/dns-ovh.md`; the compiler's
public repository and its crate (`github.com/presk-lang/presk`, `cargo
install presk`), which the page links to and must exist first; then the
user pushes `main` to `github`, enables Pages on `presk-lang/presk-website`
(source: GitHub Actions) with the custom domain `presk-lang.org`. The
manual at `docs.presk-lang.org` is not built here: it is the `presk`
repository's own Pages site, built from its `presk-manual` crate.

The decisions on what is published, and in what order, are in
`presk-project/docs/publication-2026-09-25.md`, addendum of 2026-09-26, and
`publication-2026-11-09.md` §1.
