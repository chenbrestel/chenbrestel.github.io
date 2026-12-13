---
name: geo-seo-page
description: Optimize a static HTML page of this site for search engines and LLM answer engines (GEO/SEO) — head meta, canonical, JSON-LD, Open Graph, TL;DR lead, topical TOC, Sefaria/source links, semantic markup, a11y/print/dark CSS, sitemap, robots.txt and llms.txt. Use when the user asks for GEO, SEO, "optimize page for search or LLMs", or to add meta/JSON-LD/sitemap entries to a page. Argument: path to the HTML file.
model: sonnet
---

# geo-seo-page

Apply the GEO/SEO treatment that was first worked out on `torah/talmud/bekhorot_38a-61a_summary.html`. Repo root: `/home/chen/work/chenbrestel.github.io` (base URL `https://chenbrestel.github.io/`, GitHub Pages, static, no build step).

## Procedure

1. **Read the target page.** Don't read `sitemap.xml` or the parent index whole: `grep` them for the page's path and for one sibling entry to copy the format. Open the reference implementation only if the target page has nothing similar to copy.
2. **Infer** language/direction (`lang`, `dir`), topic, title, and canonical URL (`BASE + relative path`).
3. **Head**: 
   - `<title>` = specific topic + scope + site-level keyword(s), in the page's language; add an English alternate in the title if the audience is bilingual.
   - `<meta name="description">` ≈150 chars, naming the topics and format.
   - `<link rel="canonical">`, `theme-color`, Open Graph (`og:type`, `og:title`, `og:description`, `og:url`, `og:locale`), `twitter:card`.
   - JSON-LD: `LearningResource` or `Article` (`name`, `description`, `inLanguage`, `about`, `isBasedOn` for a primary source, `url`, `dateModified`, `isPartOf`) and `BreadcrumbList`. Do not add `author` unless the user gives the name to use; do not add FAQPage.
4. **Body (GEO)**:
   - A self-contained lead paragraph right after the `<h1>`: what the page covers, scope, and source.
   - An English abstract with transliterated keywords when the content is non-English.
   - A topical table of contents that groups sections into chapters with anchor links, not only raw labels.
   - Stable, readable anchors and a visible link to each primary source (e.g. Sefaria per folio for Talmud pages).
5. **Semantics & a11y**: skip link to `#main`, labelled `<nav aria-label>`, `:focus-visible` outline, print stylesheet, dark mode under `prefers-color-scheme`, `break-inside: avoid` on sections. Check colour contrast for small text.
6. **Site files**: add the canonical URL with `<lastmod>` to `sitemap.xml`; add one line for the page to `llms.txt`; link the page from its parent index. (`robots.txt` already exists; don't touch it.)
7. **Verify locally, no browser**: check that every `ld+json` block parses — `python3 -c 'import json,re,sys; [json.loads(b) for b in re.findall(r"<script type=\"application/ld\+json\">(.*?)</script>", open(sys.argv[1]).read(), re.S)]; print("ok")' PAGE.html` — and that `sitemap.xml` is well-formed (`xmllint --noout sitemap.xml`). Don't run Lighthouse, online validators or browser screenshots unless the user asks.

## Rules

- **Never invent content.** Restructure, label, and link only. Do not add halakhic rulings, dates, author names, or claims that are not already in the source. If summaries are cryptic, flag the specific items to the user rather than rewriting them from memory.
- Keep existing element ids and links working; prefer adding anchors to renaming them.
- Do not commit unless the user asks.
- Keep the page's existing design tokens and layout; the additions should feel native.

## Hebrew / RTL notes

- Keep `lang="he"` and `dir="rtl"`. Wrap English blocks in `dir="ltr"` with `lang="en"`.
- Hebrew daf/amud labels: ע״א = side a, ע״ב = side b. Map a section index `n` to a daf with `daf = start + n // 2`, side `a` if `n` is even, else `b` (for Bekhorot, `n=0` → 38a).
- Use `ld+json` with `json.dumps(..., ensure_ascii=False)` so Hebrew stays readable.

## Reference implementation

`torah/talmud/bekhorot_38a-61a_summary.html` (head, lead, TOC, per-amud Sefaria links, print/dark CSS), plus `sitemap.xml`, `robots.txt`, `llms.txt`, and `torah/Torah.html` index link.
