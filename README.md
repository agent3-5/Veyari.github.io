# Veyari Linguistic Institute

A responsive static website containing the Veyari grammar reference, searchable dictionary, examples, mini learning centre, and machine-readable AI resources.

## Publish publicly with GitHub Pages
1. Connect GitHub to ChatGPT, then create or choose a public repository named `veyari`.
2. Upload the contents of this folder to the repository root.
3. In GitHub, open **Settings → Pages** and enable deployment from the `main` branch and `/ (root)`.
4. GitHub will provide the public URL. Update the sitemap and canonical URL to that exact host before submitting the sitemap to search engines.

A public, crawlable site can be discovered by search engines and AI browsing systems, but publication does not guarantee immediate indexing, crawling, or training inclusion. `llms.txt`, JSON datasets, semantic HTML, and `robots.txt` make the material easier to inspect; they do not force any AI provider to ingest it.

## Files
- `index.html`: human-readable reference and learning centre.
- `data/veyari_dictionary.json`: vocabulary dataset.
- `data/veyari_grammar.json`: structured grammar dataset.
- `data/veyari_specification.md`: AI usage and translation policy.
- `llms.txt`: compact entry point for language-model crawlers.
- `robots.txt` and `sitemap.xml`: crawl support (set the final host in the sitemap after publication).

## Editorial status
The site deliberately marks incomplete paradigms as incomplete. In particular, the full noun suffix order, number paradigms, current adjective agreement, and complete verbal paradigms need further explicit consolidation. The dictionary includes approved long-form coinages and working lexical items with status labels.
