[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# og-image-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`og-image-check` es una herramienta de línea de comandos gratuita y de
código abierto que verifica si el `og:image` de una URL existe y mide su
ancho y alto reales. Indica si la imagen cumple el mínimo recomendado
(1200px de ancho) antes de que aparezca recortada o pixelada al compartirla
en WhatsApp, LinkedIn o cualquier otro lugar que muestre una tarjeta de
enlace. Usa solo la biblioteca estándar de Python.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que verifica la `og:image` |
| Para quién es | Propietarios de sitios, desarrolladores y editores que quieren una tarjeta de enlace correcta cuando se comparte la página |
| Problema que resuelve | Una imagen para compartir ausente o pequeña aparece recortada o pixelada en la tarjeta del enlace |
| Qué verifica | Presencia de la `og:image` (con `twitter:image` como alternativa), ancho y alto reales a partir de la cabecera del archivo, ancho mínimo (1200px por defecto) |
| Entrada | URL de la página |
| Salida | Informe en la terminal con la URL de la imagen, las dimensiones y la verificación del ancho |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | En tu equipo, descarga el HTML de la página y después la imagen |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Tarjetas de enlace en WhatsApp, LinkedIn y otras plataformas que muestran enlaces compartidos |
| Limitaciones | No ejecuta JavaScript y no lee las dimensiones de AVIF |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Cómo funciona](#cómo-funciona)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Cómo funciona

1. Descarga la URL indicada y extrae el valor de `og:image` (recurre a
   `twitter:image` si falta `og:image`).
2. Descarga la imagen y analiza el encabezado binario (PNG, JPEG, GIF y
   WEBP) para obtener el ancho y el alto reales, sin ninguna biblioteca de
   imágenes como Pillow.
3. Compara el ancho con el mínimo indicado.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar (usa `urllib` y `struct`),
sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/og-image-check.git
cd og-image-check
```

## Uso

La herramienta imprime el informe en portugués de Brasil.

**1. Apúntela a la URL de la página que quiere probar.**

```bash
python og_image_check.py https://exemplo.com/pagina/
```

**2. Lea el resultado.** Ejemplo de salida para una imagen que cumple el
mínimo recomendado:

```
=== og-image-check: https://exemplo.com/pagina/ ===

Imagem: https://exemplo.com/img/capa.jpg
Dimensões: 1200x630px
ok  largura >= 1200px
```

Y para una imagen por debajo del mínimo:

```
=== og-image-check: https://exemplo.com/outra-pagina/ ===

Imagem: https://exemplo.com/img/pequena.jpg
Dimensões: 600x315px
ATENÇÃO  largura abaixo do mínimo recomendado de 1200px
```

**3. Cambie el mínimo exigido** si su estándar editorial es distinto de
1200px:

```bash
python og_image_check.py https://exemplo.com/pagina/ --minimo 1080
```

**4. Ejecútela en lote**, verificando varias URL a la vez con un bucle de
shell:

```bash
for u in https://exemplo.com/a/ https://exemplo.com/b/; do
  python og_image_check.py "$u"
done
```

## Preguntas frecuentes

**¿og-image-check es realmente gratuito?**
Sí. Es de código abierto bajo la licencia MIT.

**¿Por qué 1200px de ancho por defecto?**
Es el mínimo más citado por las plataformas (Facebook/Meta, LinkedIn) para
evitar recortes o desenfoque en la tarjeta compartida. No es un número
universal garantizado por todas las plataformas, por eso el mínimo es
ajustable.

**¿Funciona con imágenes AVIF?**
No en esta versión. Cubre PNG, JPEG, GIF y WEBP, los formatos más comunes
en `og:image` hoy.

**¿La herramienta descarga la página completa?**
Descarga el HTML de la página (para encontrar la etiqueta) y luego la propia
imagen, para leer las dimensiones reales del archivo.

## Limitaciones

No ejecuta JavaScript. Si la etiqueta `og:image` se genera con JavaScript en
el navegador, este script no la ve (el mismo límite de lectura que tiene la
mayoría de los rastreadores de enlaces compartidos). Cubre PNG, JPEG, GIF y
WEBP. El análisis de dimensiones de AVIF no está implementado aquí.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é meta tags?](https://lucasferrazseo.com/glossario/meta-tags/) (entrada del glosario de Lucas Ferraz SEO): qué son las meta tags, cuáles usa Google y cómo comprobarlas.
- [Gerador de meta tags](https://lucasferrazseo.com/ferramentas/gerador-de-meta-tags/) (herramienta en línea gratuita de Lucas Ferraz SEO): convierte 12 campos en title, description y Open Graph listos para copiar.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima el ancho del title y de la meta description en píxeles.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida un @graph JSON-LD: @id duplicado, referencias sueltas, nodos aislados.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara las preguntas frecuentes visibles en el HTML con el FAQPage del JSON-LD.
- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista verificada de herramientas de SEO gratuitas y de código abierto por tarea, con licencia y límites.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/og-image-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).
