# Translating BlogPost

External people and external AI assistants are welcome to translate this site's text into other languages — for example Chinese, Korean, Portuguese, or others. That list is not exhaustive. Translation is a contribution for review: it is not published automatically, and review can take a long time or may never happen (see the [project notice](PROJECT_NOTICE.md)).

## What can be translated

- Site pages: the English sources in `content/*.md`.
- Posts: the English sources in `content/posts/*.md`.
- The Thai pages in `content/th/` are the existing example of paired translation: one Thai file with the same basename as its English source page. Not every English page has a Thai version yet; check the folders instead of trusting a list here.

The site builder currently builds the English pages and the Thai pages in `content/th/`. A new language therefore needs its proposed locale folder (for example `content/zh/<name>.md` for Chinese) **and** builder support in the same pull request, or a follow-up change by the maintainer. A translated file alone does not make a new language appear on the site yet. For posts specifically: a post translation must render on a locale-specific post route (`<locale>/posts/<slug>/`, for example `th/posts/<slug>/` for Thai or `zh/posts/<slug>/` for Chinese) with builder support and links to that locale-specific route in the same pull request. It must not render on the unprefixed English `posts/<slug>/` route, which `build.py` generates from the English `content/posts/<slug>.md`. Placing a post translation in `content/th/<slug>.md` (or another locale folder) without that support renders a detached page and is not a translated post.

## How to translate

- Keep the meaning, intent, tone and structure of the source. The free [language-translation skill](skills/language-translation/SKILL.md) in this repository describes the approach used here.
- Translate visible text, titles and summaries. Keep URLs, file paths, code, commands, product names, skill and project names, and licence names unchanged.
- Keep the source file's Markdown structure, links and front matter keys. Translate front matter values, not keys.
- Do not include personal information, tokens, or passwords in a translation or a pull request.

## How to submit

1. Open a pull request adding the translated file or files, using the same basename as the English source inside a folder named for the target language (for example `content/zh/about.md` for the Chinese translation of `content/about.md`).
2. In the pull request, name the source file, the target language, and how you want to be credited. If you used an AI assistant, say which one — AI-assisted translation is welcome.
3. If you are unsure where a translation belongs, open an issue or use the [Request form](https://github.com/klanarongz2009-sketch/BlogPost/issues/new?template=request.yml) instead of guessing.

## Licence

Changes to page and post text in `content/` are licensed under CC BY 4.0, as stated in [CONTRIBUTING](CONTRIBUTING.md) and [LICENSE-CONTENT](LICENSE-CONTENT). By contributing translated page or post text, you agree to that licence for your contribution.
