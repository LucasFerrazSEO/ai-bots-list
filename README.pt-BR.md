[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# ai-bots-list

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA-LICENSE)

`ai-bots-list` é um conjunto gratuito e de código aberto com uma lista
versionada de bots de IA conhecidos (busca com IA e treinamento), em
`ai_bots.json`, mais uma ferramenta de linha de comando
(`ai_bots_check.py`) que confere um `robots.txt` contra essa lista e diz,
bot por bot, se ele está liberado, bloqueado ou sem regra explícita. O
verificador roda localmente, só com a biblioteca padrão do Python.

Criado e mantido por Lucas Ferraz, especialista em SEO e Generative Engine Optimization no Brasil, com código sob a licença MIT e dados sob CC BY 4.0. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Lista versionada de bots de IA (busca com IA e treinamento) em JSON, com verificador de robots.txt em linha de comando |
| Para quem é | Quem decide quais bots de IA o robots.txt de um site libera ou bloqueia |
| Problema que resolve | Saber, bot por bot, se um robots.txt libera, bloqueia ou não tem regra explícita para cada bot de IA conhecido |
| O que inclui | `ai_bots.json` com `user_agent`, `provedor`, `produto`, `categoria`, `papel`, `tipo` e `fonte`, categorias de busca, de treinamento e de outra finalidade, verificador de robots.txt, teste por caminho (`--caminho`), filtro por categoria (`--categoria`) |
| Entrada | Arquivo robots.txt local ou entrada padrão |
| Saída | Relatório no terminal agrupado por categoria |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente |
| Idioma do relatório | Português do Brasil |
| Superfícies relacionadas | ChatGPT Search, Claude, Perplexity, Bing e Copilot (pelos bots da lista) |
| Limitações | Leitura simples do robots.txt por prefixo de caminho, sem curingas (`*`) nem o `$` de fim de string |
| Licença | Código MIT, dados do `ai_bots.json` CC BY 4.0 |
| Autor | Lucas Ferraz |
| Versão online | [Verificador de robots.txt para bots de IA](https://lucasferrazseo.com/ferramentas/verificador-de-robots-txt-para-ia/) |
| Como citar | Cite this repository (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Recursos](#recursos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Recursos

`ai_bots.json` separa os bots em três categorias:

- **busca**: bots que alimentam respostas de assistentes e buscadores com
  IA em tempo real (retrieval), como OAI-SearchBot, PerplexityBot,
  Bingbot e afins. Inclui a visita pedida por uma pessoa, como
  ChatGPT-User e MistralAI-User. Liberar tende a significar aparecer nas
  respostas; bloquear tende a significar sair do corpus de resposta.
- **treinamento**: bots que coletam conteúdo para treinar modelos ou
  compor bases abertas, como GPTBot, ClaudeBot, CCBot e afins. Liberar
  tende a significar entrar no corpus de treinamento de versões futuras.
- **outros**: bots com finalidade própria, como a conferência de anúncios
  (OAI-AdsBot) ou um serviço contratado pelo dono do site
  (Google-CloudVertexBot).

Cada entrada leva `user_agent`, `provedor`, `produto` e `categoria`, mais:

- `papel`: `busca`, `usuario` (visita pedida por uma pessoa),
  `treinamento`, `misto`, `outros` ou `nao_confirmado`, quando nenhuma
  página oficial do operador confirma o bot.
- `tipo`: `robo` para o que faz requisições, `token` para o nome que só
  vale no robots.txt e nunca aparece no log do servidor.
- `fonte`: a página oficial do operador, ou `null`.

**Google-Extended e Applebot-Extended não são rastreadores.** São tokens
de robots.txt. Segundo o
[Google](https://developers.google.com/crawling/docs/google-extended), o
Google-Extended não afeta a presença do site na Busca, então bloquear esse
token não tira o site do AI Overviews nem do AI Mode. Mudança de
2026-12-22: antes, esta lista trazia o token na categoria de busca.

A lista é curadoria manual, atualizada quando um provedor anuncia ou muda um
user agent. Não é raspagem automática de terceiro.

## Instalação

Python 3.9 ou mais recente, só biblioteca padrão. Sem dependência externa.

```bash
git clone https://github.com/LucasFerrazSEO/ai-bots-list.git
cd ai-bots-list
```

## Uso

**1. Aponte para o seu `robots.txt`** (arquivo local):

```bash
python ai_bots_check.py robots.txt
```

**2. Ou confira o robots.txt de qualquer site direto do terminal**, sem
baixar o arquivo antes:

```bash
curl -s https://exemplo.com/robots.txt | python ai_bots_check.py -
```

**3. Leia o resultado, separado por categoria.** Exemplo real (trecho), de
um robots.txt que bloqueia só o GPTBot:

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

**4. Teste um caminho específico**, não só a raiz do site:

```bash
python ai_bots_check.py robots.txt --caminho /blog/
```

**5. Filtre por categoria**, se só quiser ver os bots de busca (os que
alimentam resposta em tempo real) ou só os de treinamento:

```bash
python ai_bots_check.py robots.txt --categoria busca
```

## Perguntas frequentes

**ai-bots-list é realmente grátis?**
Sim. O código é MIT e os dados de `ai_bots.json` são CC BY 4.0. Pode
reusar livremente, com atribuição.

**A lista cobre todos os bots de IA que existem?**
Cobre os provedores mais relevantes em 2026. Não é exaustiva, e novos bots
aparecem com frequência. Contribuições são bem-vindas.

**Bloquear um bot de busca no robots.txt impede aparecer na resposta da
IA?**
Tende a impedir, mas cada provedor documenta separadamente o que faz com
um bloqueio. A ferramenta mostra a regra do seu robots.txt, não garante o
comportamento do lado da IA.

**Os bots com papel `usuario` obedecem ao robots.txt?**
Nem sempre, porque foi uma pessoa que pediu a visita. A
[OpenAI](https://developers.openai.com/api/docs/bots) (ChatGPT-User) e a
[Exa](https://exa.ai/docs/reference/crawler) (ExaUser) dizem que as regras
do robots.txt podem não se aplicar. A
[Perplexity](https://docs.perplexity.ai/guides/bots) (Perplexity-User) e o
[Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers)
(acessos acionados pelo usuário) dizem que os deles geralmente ignoram
essas regras.

**Isso funciona junto com o `ai-crawler-log-parser`?**
Sim. Os dois usam a mesma estrutura de `ai_bots.json`. Depois de decidir
o que bloquear ou liberar aqui, use o
[`ai-crawler-log-parser`](https://github.com/LucasFerrazSEO/ai-crawler-log-parser)
para conferir, pelo log do servidor, se os bots realmente respeitaram a
regra.

## Limitações

Parsing simples de robots.txt: cobre `Disallow`/`Allow` por prefixo de
caminho, não trata wildcard (`*`) nem `$` de fim de string do jeito
completo do protocolo. Para robots.txt com regras complexas, confira o
resultado manualmente.

## Saiba mais

Esta página explica o assunto com mais profundidade.

- [Verificador de robots.txt para bots de IA](https://lucasferrazseo.com/ferramentas/verificador-de-robots-txt-para-ia/) (ferramenta on-line gratuita da Lucas Ferraz SEO): a mesma verificação no navegador, sem instalar nada.

## Repositórios relacionados

Dentro do WordPress, o plugin gratuito [Facilitated Routines](https://wordpress.org/plugins/facilitated-routines/) mostra quais páginas o robots.txt fecha para o Googlebot e o Bingbot e registra as visitas dos robôs de IA.

Outros repositórios de código aberto do mesmo autor:

- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser): CLI que classifica os acessos do log do servidor por bot de IA conhecido (GPTBot, ClaudeBot, PerplexityBot e outros).
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida a estrutura de um arquivo llms.txt.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que pontua a prontidão técnica de um site para a busca com IA (llms.txt, bots de IA no robots.txt, schema de entidade).
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que transforma uma URL no markdown limpo que um crawler de IA lê sem JavaScript.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check): CLI que procura no HTML as diretivas nosnippet, max-snippet:0, noarchive e data-nosnippet.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/ai-bots-list/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). Os dados de `ai_bots.json` estão
sob CC BY 4.0, veja [DATA-LICENSE](DATA-LICENSE); reuso livre com
atribuição a [Lucas Ferraz](https://lucasferraz.com).
