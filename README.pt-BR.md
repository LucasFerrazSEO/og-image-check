[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# og-image-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`og-image-check` é uma ferramenta de linha de comando gratuita e de código
aberto que confere se a `og:image` de uma URL existe e mede sua largura e
altura reais. Ela mostra se a imagem cumpre o mínimo recomendado (1200px
de largura) antes de aparecer cortada ou pixelada em um compartilhamento
no WhatsApp, no LinkedIn ou em qualquer outro lugar que renderize um card
de link. Usa só a biblioteca padrão do Python.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Ferramenta de linha de comando que confere a `og:image` |
| Para quem é | Donos de site, desenvolvedores e editores que querem o card do link certo quando a página é compartilhada |
| Problema que resolve | Uma imagem de compartilhamento ausente ou pequena aparece cortada ou pixelada no card do link |
| O que verifica | Presença da `og:image` (com `twitter:image` como alternativa), largura e altura reais pelo cabeçalho do arquivo, largura mínima (1200px por padrão) |
| Entrada | URL da página |
| Saída | Relatório no terminal com a URL da imagem, as dimensões e a conferência da largura |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Na sua máquina, baixa o HTML da página e depois a imagem |
| Idioma do relatório | Português do Brasil |
| Superfícies relacionadas | Cards de link no WhatsApp, no LinkedIn e em outras plataformas que mostram links compartilhados |
| Limitações | Não executa JavaScript e não lê as dimensões de AVIF |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Como funciona](#como-funciona)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Como funciona

1. Busca a URL informada e extrai o valor de `og:image` (usa
   `twitter:image` como alternativa se `og:image` faltar).
2. Baixa a imagem e faz o parsing binário do cabeçalho (PNG, JPEG, GIF e
   WEBP) para extrair a largura e a altura reais, sem depender de nenhuma
   biblioteca de imagem como Pillow.
3. Compara a largura contra o mínimo informado.

## Requisitos

Python 3.9 ou mais recente. Só biblioteca padrão (usa `urllib` e
`struct`), sem dependência externa.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/og-image-check.git
cd og-image-check
```

## Uso

**1. Aponte para a URL da página que você quer testar.**

```bash
python og_image_check.py https://exemplo.com/pagina/
```

**2. Leia o resultado.** Saída de exemplo, com uma imagem que passa no
mínimo recomendado:

```
=== og-image-check: https://exemplo.com/pagina/ ===

Imagem: https://exemplo.com/img/capa.jpg
Dimensões: 1200x630px
ok  largura >= 1200px
```

E de uma imagem abaixo do mínimo:

```
=== og-image-check: https://exemplo.com/outra-pagina/ ===

Imagem: https://exemplo.com/img/pequena.jpg
Dimensões: 600x315px
ATENÇÃO  largura abaixo do mínimo recomendado de 1200px
```

**3. Ajuste o mínimo exigido**, se seu padrão editorial for diferente de
1200px:

```bash
python og_image_check.py https://exemplo.com/pagina/ --minimo 1080
```

**4. Use em lote**, checando várias URLs de uma vez com um laço de shell:

```bash
for u in https://exemplo.com/a/ https://exemplo.com/b/; do
  python og_image_check.py "$u"
done
```

## Perguntas frequentes

**og-image-check é realmente grátis?**
Sim, código aberto sob licença MIT.

**Por que 1200px de largura como padrão?**
É o mínimo mais citado pelas plataformas (Facebook/Meta, LinkedIn) para
evitar corte ou desfoque no card de compartilhamento. Não é um número
universal garantido por todas as plataformas, por isso o mínimo é
ajustável.

**Funciona com imagem em AVIF?**
Não nesta versão. Cobre PNG, JPEG, GIF e WEBP, que são os formatos mais
comuns em `og:image` hoje.

**A ferramenta baixa a página inteira?**
Baixa o HTML da página (para achar a tag) e depois a imagem em si, para
ler as dimensões reais do arquivo.

## Limitações

Sem execução de JavaScript. Se a tag `og:image` é montada via JavaScript
no navegador, este script não vê (o mesmo limite de leitura que a maioria
dos crawlers de compartilhamento também tem). Cobre PNG, JPEG, GIF e WEBP.
AVIF não tem parsing de dimensão implementado aqui.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é meta tags?](https://lucasferrazseo.com/glossario/meta-tags/) (verbete do glossário da Lucas Ferraz SEO): o que são meta tags, quais o Google usa e como conferir.
- [Gerador de meta tags](https://lucasferrazseo.com/ferramentas/gerador-de-meta-tags/) (ferramenta on-line gratuita da Lucas Ferraz SEO): transforma 12 campos em title, description e Open Graph para copiar.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima a largura do title e da meta description em pixels.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que confere a hierarquia de headings: H1 único, sem nível pulado, sem heading vazio.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida um @graph JSON-LD: @id duplicado, referência solta, nó isolado.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara o FAQ visível no HTML com o FAQPage do JSON-LD.
- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista conferida de ferramentas de SEO gratuitas e de código aberto por tarefa, com licença e limites.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/og-image-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
