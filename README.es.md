[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# ai-bots-list

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA-LICENSE)

`ai-bots-list` es una lista gratuita, de código abierto y versionada de bots
de IA conocidos (búsqueda con IA y entrenamiento) en `ai_bots.json`, junto con
una herramienta de línea de comandos (`ai_bots_check.py`) que verifica un
`robots.txt` contra esa lista. Para cada bot indica si está permitido,
bloqueado o sin regla explícita. El verificador se ejecuta localmente y usa
solo la biblioteca estándar de Python.

Creado y mantenido por Lucas Ferraz, especialista en SEO y Generative Engine Optimization en Brasil, con código bajo la licencia MIT y datos bajo CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Lista versionada de bots de IA (búsqueda con IA y entrenamiento) en JSON, con un verificador de robots.txt en línea de comandos |
| Para quién es | Quien decide qué bots de IA permite o bloquea el robots.txt de un sitio |
| Problema que resuelve | Saber, bot por bot, si un robots.txt permite, bloquea o no tiene regla explícita para cada bot de IA conocido |
| Qué incluye | `ai_bots.json` con `user_agent`, `provedor`, `produto`, `categoria`, `papel`, `tipo` y `fonte`, categorías de búsqueda, de entrenamiento y de otra finalidad, verificador de robots.txt, prueba por ruta (`--caminho`), filtro por categoría (`--categoria`) |
| Entrada | Archivo robots.txt local o entrada estándar |
| Salida | Informe en la terminal agrupado por categoría |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | ChatGPT Search, Claude, Perplexity, Bing y Copilot (a través de los bots de la lista) |
| Limitaciones | Lectura simple del robots.txt por prefijo de ruta, sin comodines (`*`) ni el `$` de fin de cadena |
| Licencia | Código MIT, datos de `ai_bots.json` CC BY 4.0 |
| Autor | Lucas Ferraz |
| Versión en línea | [Verificador de robots.txt para bots de IA](https://lucasferrazseo.com/ferramentas/verificador-de-robots-txt-para-ia/) (en portugués de Brasil) |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Características](#características)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Características

`ai_bots.json` divide los bots en tres categorías:

- **busca** (búsqueda): bots que alimentan las respuestas en tiempo real de
  asistentes de IA y motores de búsqueda con IA (recuperación), como
  OAI-SearchBot, PerplexityBot, Bingbot y similares. Incluye la visita que
  pide una persona, como ChatGPT-User y MistralAI-User.
  Permitirlos suele significar aparecer en las respuestas; bloquearlos suele
  significar quedar fuera del corpus de respuestas.
- **treinamento** (entrenamiento): bots que recopilan contenido para entrenar
  modelos o construir conjuntos de datos abiertos, como GPTBot, ClaudeBot,
  CCBot y similares. Permitirlos suele significar entrar en el corpus de
  entrenamiento de versiones futuras.
- **outros** (otros): bots con una finalidad propia, como la verificación de
  anuncios (OAI-AdsBot) o un servicio contratado por el dueño del sitio
  (Google-CloudVertexBot).

Cada entrada tiene `user_agent`, `provedor`, `produto` y `categoria`, más:

- `papel` (función): `busca`, `usuario` (visita pedida por una persona),
  `treinamento`, `misto` (mixto), `outros` o `nao_confirmado`, cuando
  ninguna página oficial del operador confirma el bot.
- `tipo`: `robo` para el que hace solicitudes, `token` para el nombre que
  solo vale en robots.txt y nunca aparece en el log del servidor.
- `fonte` (fuente): la página oficial del operador, o `null`.

**Google-Extended y Applebot-Extended no son rastreadores.** Son tokens de
robots.txt. Según
[Google](https://developers.google.com/crawling/docs/google-extended),
Google-Extended no afecta la presencia del sitio en la Búsqueda, así que
bloquear ese token no saca el sitio de AI Overviews ni de AI Mode. Cambio
del 2026-12-22: antes, esta lista tenía el token en la categoría de búsqueda.

La lista se mantiene a mano y se actualiza cuando un proveedor anuncia o cambia
un user agent. No es una extracción automatizada de una fuente de terceros.

## Instalación

Python 3.9 o superior, solo biblioteca estándar. Sin dependencias externas.

```bash
git clone https://github.com/LucasFerrazSEO/ai-bots-list.git
cd ai-bots-list
```

## Uso

**1. Apúntala a tu `robots.txt`** (archivo local):

```bash
python ai_bots_check.py robots.txt
```

**2. O verifica el robots.txt de cualquier sitio directamente desde la
terminal**, sin descargar antes el archivo:

```bash
curl -s https://exemplo.com/robots.txt | python ai_bots_check.py -
```

**3. Lee el resultado, agrupado por categoría.** Salida real (fragmento) de un
robots.txt que bloquea solo a GPTBot. La herramienta imprime su informe en
portugués de Brasil.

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

**4. Prueba una ruta específica**, no solo la raíz del sitio:

```bash
python ai_bots_check.py robots.txt --caminho /blog/
```

**5. Filtra por categoría** si solo quieres los bots de búsqueda (los que
alimentan respuestas en tiempo real) o solo los de entrenamiento:

```bash
python ai_bots_check.py robots.txt --categoria busca
```

## Preguntas frecuentes

**¿ai-bots-list es realmente gratuito?**
Sí. El código es MIT y los datos de `ai_bots.json` son CC BY 4.0. Puedes
reutilizarlos libremente, con atribución.

**¿La lista cubre todos los bots de IA que existen?**
Cubre los proveedores más relevantes en 2026. No es exhaustiva, y aparecen
bots nuevos con frecuencia. Las contribuciones son bienvenidas.

**¿Bloquear un bot de búsqueda en robots.txt me deja fuera de las respuestas de IA?**
Suele ser así, pero cada proveedor documenta por separado qué hace con un
bloqueo. La herramienta muestra la regla de tu robots.txt; no garantiza cómo
se comporta el lado de la IA.

**¿Los bots con papel `usuario` obedecen robots.txt?**
No siempre, porque fue una persona quien pidió la visita.
[OpenAI](https://developers.openai.com/api/docs/bots) (ChatGPT-User) y
[Exa](https://exa.ai/docs/reference/crawler) (ExaUser) dicen que las reglas
de robots.txt pueden no aplicarse.
[Perplexity](https://docs.perplexity.ai/guides/bots) (Perplexity-User) y
[Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers)
(accesos activados por el usuario) dicen que los suyos generalmente ignoran
esas reglas.

**¿Funciona junto con `ai-crawler-log-parser`?**
Sí. Ambos usan la misma estructura de `ai_bots.json`. Una vez que decidas aquí
qué bloquear o permitir, usa
[`ai-crawler-log-parser`](https://github.com/LucasFerrazSEO/ai-crawler-log-parser)
para comprobar en el log de tu servidor si los bots realmente siguieron la regla.

## Limitaciones

Análisis simple de robots.txt: maneja `Disallow`/`Allow` por prefijo de ruta
y no maneja comodines (`*`) ni el `$` de fin de cadena como lo hace el
protocolo completo. Para archivos robots.txt con reglas complejas, revisa el
resultado a mano.

## Más información

Esta página explica el tema con más detalle. Está escrita en portugués de Brasil.

- [Verificador de robots.txt para bots de IA](https://lucasferrazseo.com/ferramentas/verificador-de-robots-txt-para-ia/) (herramienta en línea gratuita de Lucas Ferraz SEO): la misma verificación en el navegador, sin instalar nada.

## Repositorios relacionados

Dentro de WordPress, el plugin gratuito [Facilitated Routines](https://wordpress.org/plugins/facilitated-routines/) muestra qué páginas cierra robots.txt a Googlebot y Bingbot y registra las visitas de los bots de IA.

Otros repositorios de código abierto del mismo autor:

- [ai-crawler-log-parser](https://github.com/LucasFerrazSEO/ai-crawler-log-parser): CLI que clasifica los accesos del log del servidor por bot de IA conocido (GPTBot, ClaudeBot, PerplexityBot y otros).
- [llms-txt-lint](https://github.com/LucasFerrazSEO/llms-txt-lint): CLI que valida la estructura de un archivo llms.txt.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check): CLI que busca en el HTML las directivas nosnippet, max-snippet:0, noarchive y data-nosnippet.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/ai-bots-list/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE). Los datos de `ai_bots.json` tienen licencia
CC BY 4.0, consulta [DATA-LICENSE](DATA-LICENSE); reutilización libre con
atribución a [Lucas Ferraz](https://lucasferraz.com).
