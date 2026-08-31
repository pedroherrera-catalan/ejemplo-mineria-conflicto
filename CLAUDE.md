# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es esto

No es un proyecto de software: es un **proyecto de investigación en ciencias sociales** sobre canon minero y conflictividad social en el Perú. El "código" es instrumental — scripts de descarga, extracción de PDF y codificación de datos. El producto final es un paper.

La pregunta central (ver `estado-del-proyecto.tex`) tiene dos mitades que exigen evidencia distinta:

- **Pregunta de cantidad** — ¿hay menos conflicto donde hay más renta minera? Se contesta contando (producción, empleo, número de conflictos).
- **Pregunta de contenido** — ¿de qué se pelea la gente y cómo cambian las demandas? **No se puede contestar contando; hay que leer los textos narrativos.**

La apuesta del proyecto está en la segunda. Un análisis que solo cuente conflictos por departamento no aporta nada nuevo (ya lo hizo Arellano-Yanguas en 2011). Al proponer trabajo analítico, priorizar lo que explota el contenido narrativo.

## Entorno

Mac Intel de 2012, macOS 12, **sin Homebrew ni sudo**. Todo está instalado en espacio de usuario — no sugerir `brew install` ni nada que requiera root.

```bash
source .venv/bin/activate          # Python 3.9.6, deps en requirements.txt
export PATH="$HOME/.local/bin:$PATH"   # ya está en ~/.zshrc
```

- **Python**: venv del proyecto sobre el Python de sistema 3.9.6. `urllib3` está fijado a `<2` porque el Python de sistema usa LibreSSL — no actualizarlo.
- **pandoc 3.11** y **TinyTeX (TeX Live 2026)** en `~/.local/bin`. Paquetes LaTeX faltantes se instalan con `tlmgr install <paquete>` (sin sudo).
- **Sin GPU utilizable para IA** (NVIDIA GT 650M sin drivers CUDA en macOS 12; no hay Apple Silicon). La CPU **no tiene AVX2**. Cualquier inferencia local es CPU pura y lenta — `faster-whisper` está instalado y funciona, pero descartar torch/transformers pesados.

## Comandos

```bash
# Rehacer la descarga de todas las fuentes (los datos YA vienen en datos/)
bash descargar-datos.sh

# Compilar el documento de estado — OJO: usa fontspec, requiere xelatex, NO pdflatex
latexmk -xelatex estado-del-proyecto.tex

# Conversión de documentos
pandoc x.md -o x.pdf      # funciona con pdflatex, xelatex y lualatex
pandoc x.md -o x.docx
```

No hay tests, linter ni build. No es un repositorio git.

## Trampas de los datos

Estas ya costaron tiempo; no volver a descubrirlas:

- **Los CSV de la PCM** (`mesas-dialogo.csv`, `compromisos-dialogo.csv`) son delimitados por `;` y codificación **latin-1**:
  ```python
  pd.read_csv(f, sep=";", encoding="latin-1")
  ```
  Los nombres de columna traen espacios sobrantes y erratas del origen (p. ej. `'ENTIDENTIDAD QUE PRESIDE EL ESPACIOAD '`). No "corregirlos" en silencio al leer.
- **Los reportes de la Defensoría** son PDF de ~117 páginas cada uno. Se leen bien con `pymupdf` o `pdfplumber`. Los nombres de archivo **no siguen patrón** (`N°`, `n.º`, `VF`, con y sin mes) — hay que sacarlos del portal, no derivarlos. Los reportes 261 y 263 no están publicados.
- **La producción del MINEM** viene en ZIP con tres XLSX dentro (producción minera, extracción carbonífera, extracción no metálica).
- **`proyectos-ley-mineria.json`** lo genera el propio `descargar-datos.sh` desde una API del Congreso **no documentada ni licenciada**; puede romperse sin aviso. Los metadatos (`_fuente`, `_advertencia`, `_endpoint`) forman parte del archivo a propósito — conservarlos.
- Varios portales del Estado devuelven 403/418 sin un User-Agent de navegador. Eso ya está resuelto en el script; si se añade una fuente, replicarlo.

## Criterios de trabajo (no negociables)

Vienen del skill del proyecto (`.github/skills/proyecto-conflicto-minero/SKILL.md`) y de las notas de trabajo. Aplican a cualquier análisis que se proponga:

1. **La proxy se declara, no se esconde.** La variable ideal es el canon transferido por distrito, pero el portal del MEF no permite exportar. Se usa producción y empleo minero como aproximación, con dos límites conocidos: ruido por precios internacionales y rezago de un año o más entre producción y transferencia. Esto va en el cuerpo del texto, **no en una nota al pie**.
2. **Ninguna clasificación vale sin medir su error.** Al codificar demandas (categorías de partida: agua, tierra y territorio, empleo local, renta y compensación, consulta previa, incumplimiento de acuerdos previos), hay que revisar una muestra y contrastar los totales contra las cifras que los propios reportes de la Defensoría publican. Los reportes traen sus tablas oficiales justo para eso.
3. **La bibliografía está sin verificar.** `bibliografia-borrador.md` se armó copiando de Google Scholar y hay al menos una referencia con el año en conflicto con el volumen (sospecha sobre Salas Carreño). **No citar nada de ese archivo como válido sin contrastarlo contra la fuente primaria.** Si una referencia parece sospechosa, decirlo en vez de propagarla.
4. **`datos/` son las fuentes originales sin modificar.** Los derivados van a archivos nuevos con nombre explícito, nunca sobrescribiendo el original.
5. No forzar un diseño cuantitativo cuando la evidencia disponible pide lectura y codificación de texto.

## Estado actual

Hecho: fuentes identificadas, descargadas y verificadas; descarga reproducible; bibliografía preliminar reunida.

Pendiente: convertir los reportes PDF a una base tabular (**nadie tiene esta serie en formato de datos — es el aporte principal del proyecto**), clasificar las demandas, medir el error de esa clasificación, verificar la bibliografía. **El análisis todavía no existe.**
