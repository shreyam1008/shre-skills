# Website hosting

Cloudflare Pages project `skills` publishes https://skills.shreyam1008.com.np/.
The GitHub integration watches `main`, with build command
`node scripts/validate-repository.mjs && node scripts/build-site.mjs` and output
directory `_site`. Set `SKIP_DEPENDENCY_INSTALL=true`; the build uses Node's
standard library. Changes under `skills/`, `site/` and `scripts/` trigger builds.

Keep the custom-domain canonical URL and generated sitemap. `site/404.html` is
copied into the build so unknown paths return a real HTTP 404.

The builder fingerprints CSS and JavaScript filenames from their normalized
contents. Keep those filenames in the generated HTML: reusing fixed asset URLs
previously let a browser combine new markup with a cached, incompatible stylesheet.
`site/_headers` sets revalidation and content types for HTML and catalog resources.

The same source skills generate the grouped HTML catalog, JSON-LD ItemList,
`skills.json`, `llms.txt`, and `skills/<name>/SKILL.md` files. The full catalog
and links are present without JavaScript. JavaScript enhances category filtering,
search, command copying, and the global bunx/npx choice; bunx is the default.

SEO metadata includes a descriptive title and description, canonical URL,
Open Graph and Twitter text previews, and WebSite/CollectionPage/ItemList
structured data. The sitemap lists the canonical catalog and any focused HTML
usage guides. The Browser DevTools, HTML-in-Canvas and Project Storage guides live at
`/browser-devtools/`, `/html-in-canvas/` and `/project-storage/`, outside the
`/skills/*` Markdown header scope. Each catalog card, JSON-LD entry and machine-readable
record uses its guide URL. The complete skill folder remains under `/skills/`.
Guides have unique titles/descriptions, canonical and social metadata, and
visible breadcrumbs matching their BreadcrumbList structured data. Guide URLs
are generated into the sitemap and agent indexes from the catalog records.
Markdown and JSON are supplementary agent resources.
Every catalog card exposes a readable one-off prompt and a Copy prompt button;
the Browser DevTools guide uses the same prompt. Prompt text is present in static
HTML, `skills.json`, and `llms.txt`. The shared script progressively enables copying
on both catalog and guide pages; reading prompts does not require JavaScript.
These technical measures do not guarantee search indexing or rankings.

Bing Webmaster Tools uses the homepage's `msvalidate.01` meta tag for ownership
verification. Its value comes from the site's Bing verification panel; preserve
it in `site/index.template.html` when editing the homepage. Submit new or updated
canonical pages through Google URL Inspection and Bing URL Submission, and
resubmit the sitemap when its URLs change.
Check each console's result separately from the site's deployment status.

GitHub Pages hosting and its deployment workflow were disabled on 9 September 2026.

For ordinary rollback, restore a previous successful Cloudflare deployment or
revert the faulty commit and rebuild. Returning to GitHub Pages would require
re-enabling and successfully deploying it before restoring its DNS target;
changing DNS alone is not sufficient. Retiring GitHub Pages also retires the old
github.io-hosted URLs and redirects. See [release contract](domain-release.md).
