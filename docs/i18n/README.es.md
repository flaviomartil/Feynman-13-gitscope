![Banner de GitScope](../../assets/banner.svg)

# GitScope

**Vea su código de un vistazo.** Un solo comando convierte cualquier repositorio git en un hermoso mapa HTML interactivo y compartible, sin instalaciones, sin red y sin cuenta.

[![node: >=18](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![dependencias: cero](https://img.shields.io/badge/dependencias-cero-brightgreen)](https://github.com/Feynman-13/gitscope)
[![funciona sin conexión](https://img.shields.io/badge/red-ninguna%20requerida-blueviolet)](https://github.com/Feynman-13/gitscope)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](../../LICENSE)

> Cada repositorio tiene una historia oculta en su historial. GitScope la cuenta en una sola imagen: quién lo creó, de qué está hecho y dónde está la acción en este momento.

---

## El problema

Cuando hereda un repositorio nuevo, se enfrenta a las preguntas habituales:

- ¿De qué lenguajes y frameworks está hecho realmente este código?
- ¿Quién es responsable de cada parte del código?
- ¿Qué archivos cambian más rápido? ¿Cuáles son los verdaderos focos de actividad?
- ¿Cuánta historia hay y qué tan activo está hoy el repositorio?

Responder eso normalmente significa ejecutar una serie de comandos `git log` complicados, usar una hoja de cálculo o recurrir a un panel SaaS que le pide subir su código fuente. GitScope lo responde localmente, en segundos, con un solo archivo autónomo que puede abrir, buscar y compartir.

## Por qué GitScope

- **Cero configuración.** Solo necesita Node 18+ y git. Sin `npm install`, sin paso de compilación y sin archivo de configuración.
- **Privacidad real.** Todo se ejecuta en su máquina. GitScope no hace llamadas de red ni recopila telemetría. Su código nunca sale de su disco.
- **Un solo archivo portátil.** El informe es un solo archivo HTML con todo el CSS, el JS y los datos incrustados. Envíelo por correo electrónico, déjelo en una wiki o ábralo desde una memoria USB: simplemente funciona, sin conexión.
- **Bonito por defecto.** Un informe interactivo en modo oscuro/claro con barras de lenguajes animadas, un treemap de archivos, una línea de tiempo de actividad, una tabla de clasificación de contribuidores y mucho más.
- **Diseñado para compartir.** Genere un póster SVG que dé crédito a GitScope y vincule de vuelta al proyecto: un enlace genuino y opcional. Usted decide si incluirlo, en cada ocasión.

## Inicio rápido

```bash
git clone https://github.com/Feynman-13/gitscope.git
cd gitscope
node bin/gitscope.js /path/to/repo -o report.html
```

Abra `report.html` en cualquier navegador. Eso es todo.

¿Quiere más? Analice el directorio actual, exporte un póster y estadísticas sin procesar, y luego abra el resultado automáticamente:

```bash
node bin/gitscope.js . --poster poster.svg --json stats.json --open
```

GitScope también gestiona los casos difíciles: repositorios vacíos, directorios que no son repositorios git, rutas con espacios e historiales muy grandes (`--max-files`).

## Opciones de la CLI

| Opción | Argumento | Predeterminado | Qué hace |
| --- | --- | --- | --- |
| *(posicional)* | `<ruta-del-repo>` | `.` | Ruta del repositorio git que se va a analizar |
| `-o`, `--output` | `<archivo>` | `gitscope-report.html` | Dónde guardar el informe HTML autónomo |
| `--poster` | `<archivo>` | — | También genera un póster SVG compartible de 1200×630 |
| `--json` | `<archivo>` | — | También exporta el análisis sin procesar en formato JSON |
| `--theme` | `dark\|light` | `dark` | Tema inicial del informe |
| `--since` | `<días>` | `90` | Ventana retrospectiva (en días) para detectar los focos de cambio |
| `--max-files` | `<n>` | `5000` | Límite de archivos analizados en repositorios muy grandes |
| `--open` | — | off | Abre el informe terminado en su navegador predeterminado |
| `-h`, `--help` | — | — | Imprime el uso y sale |
| `-v`, `--version` | — | — | Imprime la versión y sale |

Códigos de salida: `0` éxito, `1` error de uso, `2` error de análisis: útiles para scripts y CI.

## Lo que obtiene

El informe resume la estructura de un repositorio en una sola página desplazable:

- **Tarjetas de resumen** — commits, archivos, líneas de código, contribuidores y lenguajes a primera vista.
- **Desglose por lenguaje** — barras animadas y una leyenda que muestran de qué está hecho realmente el código.
- **Treemap de archivos** — rectángulos dimensionados según las líneas de código y coloreados por lenguaje; pase el puntero sobre cualquier bloque para ver su ruta, número de líneas, número de commits y actividad.
- **Línea de tiempo de actividad** — un gráfico SVG de commits de los últimos 12+ meses.
- **Tabla de clasificación de contribuidores** — avatares con iniciales ordenados por número de commits.
- **Focos de cambio** — los archivos que han cambiado más recientemente, para detectar el cambio constante antes de que se convierta en deuda técnica.
- **Indicios de dependencias** — señales de `package.json`, `requirements.txt`, `Cargo.toml`, `go.mod` y `pyproject.toml`.
- **Búsqueda y filtro** — encuentre un archivo al instante dentro del treemap.
- **Conmutador de tema oscuro/claro**, diseño adaptable y etiquetas accesibles en toda la interfaz.

![Captura de pantalla del informe de GitScope](../../assets/screenshot.png)

*La captura anterior fue generada por el propio GitScope a partir de un repositorio de muestra pequeño. Consulte la [demo en vivo](../../demo/report.html).*

### El póster para compartir

![Póster de ejemplo](../../assets/poster-preview.png)

`--poster poster.svg` genera una tarjeta ordenada de 1200×630 con el nombre del repositorio, las estadísticas principales, las barras de lenguajes y un pie que dice **"Made with GitScope · github.com/Feynman-13/gitscope"**. Cuando comparte esa imagen en una entrada de blog, una presentación o un README, el crédito viaja con ella. Cualquier persona curiosa sobre cómo la creó tiene una ruta directa de regreso al proyecto: un enlace natural y opcional, en lugar de una exigencia. Usted controla si incluirlo, en cada ocasión.

¿Prefiere una insignia pequeña para su propio README? Use:

```markdown
[![mapa de repositorio por GitScope](https://raw.githubusercontent.com/Feynman-13/gitscope/main/assets/badge.svg)](https://github.com/Feynman-13/gitscope)
```

![Vista previa de la insignia](../../assets/badge.svg)

## Casos de uso

- **Incorporación al equipo.** En lugar de una larga lista de enlaces, entregue a un nuevo compañero de equipo un mapa del código. Verá los lenguajes, los archivos grandes y a quién preguntar, todo en cinco minutos.
- **Revisión de código y planificación.** Encuentre los focos de cambio antes de una refactorización. La lista de cambios más recientes es una manera rápida de concentrar la atención donde la actividad es mayor.
- **Documentación.** Coloque una instantánea actualizada en la documentación de su proyecto o en su wiki para que los lectores puedan orientarse sin clonar nada.
- **Portafolios y redacción.** Muestre la escala y la estructura de un proyecto con una visualización limpia y comparta el póster cuando publique un artículo.

## Úselo como una GitHub Action

El repositorio incluye una Action compuesta, de modo que su CI puede generar un mapa en cada push:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0 # el historial completo hace que la línea de tiempo y los focos de cambio sean significativos
- uses: Feynman-13/gitscope@v1
  with:
    repo-path: .
    output: gitscope-report.html
    poster: gitscope-poster.svg
- uses: actions/upload-artifact@v4
  with:
    name: repository-map
    path: |
      gitscope-report.html
      gitscope-poster.svg
```

La Action escribe la ruta del informe en su salida `report`, así que puede publicar el archivo donde quiera.

## Más información

- [Página de destino en vivo](../../docs/index.html), un [informe de muestra](../../demo/report.html), el [mapa que el proyecto genera de sí mismo](../../docs/demo/gitscope-self.html) y una [vista rápida en línea](../../docs/online.html) que mapea cualquier repositorio público de GitHub en su navegador.
- [Guía de contribución](../../CONTRIBUTING.md): se aceptan reportes de errores, ideas y pull requests.
- [Notas de lanzamiento y difusión](../../docs/LAUNCH.md): cómo hablamos del proyecto con honestidad.
- [Política de seguridad](../../SECURITY.md) y [Código de Conducta](../../CODE_OF_CONDUCT.md).

## Preguntas frecuentes

**¿Necesito instalar algo?**
Solo Node.js 18 o más reciente y git. No es necesario instalar dependencias ni compilar nada.

**¿GitScope envía mi código a algún lugar?**
No. Funciona completamente sin conexión, con cero dependencias y sin telemetría. El HTML generado incrusta sus datos localmente y no carga nada desde la red.

**¿Funcionará con una ruta que no es un repositorio git o con un repositorio vacío?**
GitScope informa de un error claro si la ruta no es un repositorio git y genera un informe vacío sensato si el repositorio no tiene commits.

**¿Puedo usarlo en CI?**
Sí. Los códigos de salida son estables (`0` correcto, `1` error de uso, `2` error de análisis) y `--json` ofrece una salida legible por máquina. Solo necesita que esté disponible el historial de git.

**¿Cómo cambio el aspecto inicial?**
Use `--theme light` o `--theme dark`. En cualquier caso, el informe incluye un conmutador en la página para cambiar de tema.

**¿Puedo usarlo de forma programática?**
Sí. El paquete exporta `analyze`, `renderHtml`, `renderPoster`, `collectGitData` y `run` desde `index.js`.

## Contribución

Las contribuciones son bienvenidas, desde reportes de errores y correcciones de documentación hasta nuevas visualizaciones. Antes de empezar, lea la [guía de contribución](../../CONTRIBUTING.md) y el [Código de Conducta](../../CODE_OF_CONDUCT.md). Ejecute `npm test` antes de abrir un pull request.

## Licencia

MIT © 2026 Feynman-13. Consulte [LICENSE](../../LICENSE).
