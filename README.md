**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# ai-bots-list

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA-LICENSE)

`ai-bots-list` is a free, open source, versioned list of known AI bots
(AI search and training) in `ai_bots.json`, plus a command line tool
(`ai_bots_check.py`) that checks a `robots.txt` against that list. For
each bot it tells you whether it is allowed, blocked or has no explicit
rule. The checker runs locally with the Python standard library only.

Created and maintained by Lucas Ferraz, SEO and Generative Engine Optimization specialist in Brazil, with code under the MIT license and data under CC BY 4.0. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Versioned list of AI bots (AI search and training) in JSON, with a command-line robots.txt checker |
| Who it is for | People who decide which AI bots a site's robots.txt allows or blocks |
| Problem it solves | Knowing, bot by bot, whether a robots.txt allows, blocks or has no explicit rule for each known AI bot |
| What it includes | `ai_bots.json` with `user_agent`, `provedor`, `produto`, `categoria`, `papel`, `tipo` and `fonte`, search, training and other-purpose categories, robots.txt checker, path test (`--caminho`), category filter (`--categoria`) |
| Input | Local robots.txt file or standard input |
| Output | Terminal report grouped by category |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally |
| Report language | Brazilian Portuguese |
| Related surfaces | ChatGPT Search, Claude, Perplexity, Bing and Copilot (through the bots in the list) |
| Limitations | Simple robots.txt parsing by path prefix, without wildcards (`*`) or the end-of-string `$` |
| License | Code MIT, data in `ai_bots.json` CC BY 4.0 |
| Author | Lucas Ferraz |
| Online version | [Verificador de robots.txt para bots de IA](https://lucasferrazseo.com/ferramentas/verificador-de-robots-txt-para-ia/) (in Brazilian Portuguese) |
| How to cite | Cite this repository (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Features

`ai_bots.json` splits the bots into three categories:

- **busca** (search): bots that feed real-time answers from AI assistants
  and AI search engines (retrieval), such as OAI-SearchBot, PerplexityBot,
  Bingbot and similar. It includes visits requested by a person, such as
  ChatGPT-User and MistralAI-User. Allowing them tends to mean showing up
  in answers; blocking them tends to mean leaving the answer corpus.
- **treinamento** (training): bots that collect content to train models or
  build open datasets, such as GPTBot, ClaudeBot, CCBot and similar.
  Allowing them tends to mean entering the training corpus of future
  versions.
- **outros** (other): bots with a purpose of their own, such as checking
  ads (OAI-AdsBot) or a service hired by the site owner
  (Google-CloudVertexBot).

Each entry has `user_agent`, `provedor`, `produto` and `categoria`, plus:

- `papel` (role): `busca`, `usuario` (visit requested by a person),
  `treinamento`, `misto` (mixed), `outros` or `nao_confirmado`, when no
  official page from the operator confirms the bot.
- `tipo` (type): `robo` for a bot that makes requests, `token` for a name
  that only works in robots.txt and never shows up in a server log.
- `fonte` (source): the operator's official page, or `null`.

**Google-Extended and Applebot-Extended are not crawlers.** They are
robots.txt tokens. According to
[Google](https://developers.google.com/crawling/docs/google-extended),
Google-Extended does not affect a site's inclusion in Google Search, so
blocking it does not remove a site from AI Overviews or AI Mode. Changed
on 2026-12-22: before that, this list had the token under search.

The list is curated by hand and updated when a provider announces or changes
a user agent. It is not automated scraping of a third-party source.

## Installation

Python 3.9 or newer, standard library only. No external dependencies.

```bash
git clone https://github.com/LucasFerrazSEO/ai-bots-list.git
cd ai-bots-list
```

## Usage

**1. Point it at your `robots.txt`** (local file):

```bash
python ai_bots_check.py robots.txt
```

**2. Or check any site's robots.txt straight from the terminal**, without
downloading the file first:

```bash
curl -s https://exemplo.com/robots.txt | python ai_bots_check.py -
```

**3. Read the result, grouped by category.** Real output (excerpt) from a
robots.txt that blocks only GPTBot. The tool prints its report in
Brazilian Portuguese.

```
=== ai-bots-check: robots.txt (caminho testado: /) ===

-- BUSCA COM IA --
  OAI-SearchBot            ChatGPT Search                   liberado — bloco User-agent: *
  ChatGPT-User             Navegação do ChatGPT             liberado — bloco User-agent: *
  ...

-- TREINAMENTO E COLETA --
  GPTBot                   Coleta para treinamento          BLOQUEADO — bloco próprio (GPTBot)
  ClaudeBot                Coleta para treinamento          liberado — bloco User-agent: *
  anthropic-ai             Crawler geral                    liberado — bloco User-agent: *
  ...
```

**4. Test a specific path**, not just the site root:

```bash
python ai_bots_check.py robots.txt --caminho /blog/
```

**5. Filter by category** if you only want the search bots (the ones that
feed real-time answers) or only the training bots:

```bash
python ai_bots_check.py robots.txt --categoria busca
```

## FAQ

**Is ai-bots-list really free?**
Yes. The code is MIT and the data in `ai_bots.json` is CC BY 4.0. You can
reuse it freely, with attribution.

**Does the list cover every AI bot out there?**
It covers the most relevant providers in 2026. It is not exhaustive, and
new bots show up often. Contributions are welcome.

**Does blocking a search bot in robots.txt keep me out of AI answers?**
It tends to, but each provider documents separately what it does with a
block. The tool shows the rule in your robots.txt, it does not guarantee
how the AI side behaves.

**Do bots with the `usuario` role obey robots.txt?**
Not always, because a person asked for the visit.
[OpenAI](https://developers.openai.com/api/docs/bots) (ChatGPT-User) and
[Exa](https://exa.ai/docs/reference/crawler) (ExaUser) say robots.txt rules
may not apply. [Perplexity](https://docs.perplexity.ai/guides/bots)
(Perplexity-User) and
[Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers)
(user-triggered fetchers) say theirs generally ignore them.

**Does this work together with `ai-crawler-log-parser`?**
Yes. Both use the same `ai_bots.json` structure. Once you decide what to
block or allow here, use
[`ai-crawler-log-parser`](https://github.com/LucasFerrazSEO/ai-crawler-log-parser)
to check in your server log whether the bots actually followed the rule.

## Limitations

Simple robots.txt parsing: it handles `Disallow`/`Allow` by path prefix
and does not handle wildcards (`*`) or the end-of-string `$` the way the
full protocol does. For robots.txt files with complex rules, check the
result by hand.

## Learn more

This page explains the subject in more depth. It is written in Brazilian Portuguese.

- [Verificador de robots.txt para bots de IA](https://lucasferrazseo.com/ferramentas/verificador-de-robots-txt-para-ia/) (free online tool, Lucas Ferraz SEO): the same check in the browser, without installing anything.

## Related repositories

Inside WordPress, the free plugin [Facilitated Routines](https://wordpress.org/plugins/facilitated-routines/) shows which pages robots.txt closes to Googlebot and Bingbot, and logs the visits of AI bots.

Other open source repositories by the same author:

- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser): CLI that classifies server log hits by known AI bot (GPTBot, ClaudeBot, PerplexityBot and others).
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI that validates the structure of an llms.txt file.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI that scores a site's technical readiness for AI search (llms.txt, AI bots in robots.txt, entity schema).
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI that turns a URL into the clean markdown an AI crawler reads without JavaScript.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check): CLI that scans HTML for nosnippet, max-snippet:0, noarchive and data-nosnippet.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/ai-bots-list/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE). The data in `ai_bots.json` is licensed under
CC BY 4.0, see [DATA-LICENSE](DATA-LICENSE); free reuse with attribution
to [Lucas Ferraz](https://lucasferraz.com).
