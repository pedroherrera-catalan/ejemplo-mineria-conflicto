# Datos — inventario y notas de uso

Documentación de cada fuente en `datos/`: qué contiene, cómo se obtuvo, si es
reproducible y qué hay que arreglar antes de usarla. Todo lo que sigue fue
verificado abriendo los archivos, no leyendo la documentación del portal.

**Los archivos de esta carpeta son las fuentes originales sin modificar.** Los
derivados van a archivos nuevos con nombre explícito. Todo se rehace con
`bash descargar-datos.sh` (URLs verificadas el 24 de agosto de 2026).

---

## Resumen

| Fuente | Archivos | Qué aporta | Rol |
|---|---|---|---|
| Defensoría del Pueblo | 10 PDF | Conflictos con **descripción narrativa** | **Corpus central** |
| MINEM — producción | 2 ZIP (3 XLSX c/u) | Producción por titular, unidad minera y distrito | Proxy de renta |
| MINEM — empleo | 1 XLSX | Empleo minero mensual por departamento | Proxy de renta |
| PCM — SGSD | 2 CSV + 1 XLSX | Mesas de diálogo y compromisos del Estado | Contexto |
| Congreso — SPLey | 1 JSON | 251 proyectos de ley sobre minería | Contexto |

---

## 1. Defensoría del Pueblo — reportes mensuales de conflictos

`Reporte-*.pdf` — 10 archivos, 99–122 páginas cada uno.

Es el corpus central: **la única fuente que dice *de qué* trata cada conflicto**,
no solo cuántos hay. No existe versión tabular de esta serie, ni oficial ni de
terceros; convertirla es el aporte principal del proyecto.

### Cobertura y cifras oficiales

Cada reporte trae en la **página 2** el resumen oficial del mes. Sirven como
ancla de validación: si una extracción no reproduce estos totales, está mal.

| N.° | Mes | Registrados | Activos | Latentes |
|---:|---|---:|---:|---:|
| 258 | agosto 2025 | 195 | 148 | 47 |
| 259 | setiembre 2025 | 199 | 160 | 39 |
| 260 | octubre 2025 | 197 | 166 | 31 |
| — | *noviembre 2025* | *(261 no publicado)* | | |
| 262 | diciembre 2025 | 204 | 164 | 40 |
| — | *enero 2026* | *(263 no publicado)* | | |
| 264 | febrero 2026 | 192 | 165 | 27 |
| 265 | marzo 2026 | 193 | 161 | 32 |
| 266 | abril 2026 | 190 | 159 | 31 |
| 267 | mayo 2026 | 195 | 153 | 42 |
| 268 | junio 2026 | 197 | 151 | 46 |
| 269 | julio 2026 | 191 | 150 | 41 |

En los diez, `activos + latentes = registrados` exactamente.

**La serie tiene dos huecos: noviembre 2025 y enero 2026.** Los reportes 261 y
263 no están publicados con ninguna URL derivable — no es un fallo del script.
Cualquier análisis mensual tiene que declararlos, no interpolarlos en silencio.

### Dónde está el texto que interesa

Los reportes tienen nueve secciones romanas. El corpus real está en:

- **VI. Detalle de los conflictos sociales activos** (empieza ~pág. 49)
- **VII. Detalle de los conflictos latentes**
- **VIII. Casos que salieron del reporte durante el mes**

Cada caso en la sección VI es un registro con estos campos:

```
Tipo:                      Socioambiental / Comunal / Laboral / Demarcación
                           territorial / Asuntos de gobierno (nacional,
                           regional, local) / Otros asuntos
Ingresó como caso nuevo:   mes y año de inicio
Caso:                      DESCRIPCIÓN NARRATIVA — esto es lo que hay que
                           clasificar por tipo de demanda
Hechos del mes:            actualización del período
Ubicación:                 distrito, provincia, departamento
Actores primarios:         comunidades, empresas, organizaciones
Actores secundarios:       entidades del Estado
```

Los registros van agrupados bajo un encabezado de departamento.

### Trampas de extracción

**No hay identificador estable de caso en la serie.** El campo `Código:`
(formato `0397-1208`) **solo aparece en el reporte 269**; en los otros nueve no
existe — se verificó uno por uno. Para construir un panel que siga el mismo
conflicto mes a mes hay que emparejar por nombre de caso y ubicación, con
revisión manual. Es un problema real de diseño, no un detalle técnico.

**`get_text()` plano devuelve texto destrozado.** El detalle de casos está
maquetado en tabla de dos columnas, y la extracción ingenua parte las frases
palabra por palabra:

```
territorio
de
la
comunidad
campesina de Cochacalla, el cual
```

Hay que usar extracción consciente de la maqueta (`page.get_text("blocks")` de
PyMuPDF, o las tablas de `pdfplumber`) y recomponer los párrafos.

**Las fichas narrativas completas son pocas.** En el reporte 269 solo hay 13
bloques `Descripción de caso:` — corresponden a los casos seleccionados de
mediación (sección I), no a los 191 conflictos. La narrativa del resto está en
el campo `Caso:` de las secciones VI y VII, que es más breve.

**Los nombres de archivo no siguen patrón** (`N°`, `n.º`, `VF`, con y sin mes).
Hay que sacarlos del portal, no derivarlos.

```python
import fitz
doc = fitz.open("datos/Reporte-de-Conflictos-Sociales-n-269.pdf")
resumen_oficial = doc[1].get_text()          # cifras de validación
bloques = doc[49].get_text("blocks")         # detalle de casos, con maqueta
```

---

## 2. MINEM — producción minera

`produccion-minera-2025.zip` (ene–dic 2025) y
`produccion minera ene-may 2026.zip` (ene–may 2026).

Cada ZIP trae **tres XLSX, de una hoja cada uno**:

| Archivo | Hoja | Filas de datos | Contenido |
|---|---|---:|---|
| `Producción Minera …` | `INFORMACION GENERAL` ⚠️ | 827 | 14 minerales metálicos |
| `Extracción no metálica …` | `No_Metálica` | 431 | 34 productos no metálicos |
| `Extracción carbonífera …` | `InformacionGeneral` | 18 | antracita y bituminoso |

⚠️ El nombre de la hoja **cambia entre años**: `INFORMACION GENERAL` en 2025 y
`INFORMACIÓN GENERAL` (con tilde) en 2026. No lo codifiques fijo — usa
`ExcelFile(...).sheet_names[0]`.

**El encabezado está en la fila 4** (`header=3`); las tres primeras son título y
blancos. Columnas: `MINERAL` / `PRODUCTO`, `UNIDAD DE MEDIDA`, `ETAPA`,
`PROCESO`, `ESTRATO`, `TITULAR`, `UNIDAD MINERA`, `DEPARTAMENTO`, `PROVINCIA`,
`DISTRITO`, doce columnas de mes, y `ACUM.`

Granularidad: **titular × unidad minera × distrito × mineral × mes**. Es la
fuente más fina que hay — 334 titulares en 18 departamentos.

### Trampas

**La columna `MINERAL` trae texto de pie de página mezclado con los datos.**
Además de los 14 minerales reales aparecen como si fueran valores:

```
'Cifras Preliminares'
'Cifras ajustadas al 28 de abril de 2026.'
'FUENTE:  DIRECCIÓN GENERAL DE MINERÍA - DGES - Dirección de Gestión Minera'
```

Filtrar por lista blanca, nunca por `dropna()`:

```python
MINERALES = ['ARSÉNICO','BISMUTO','CADMIO','COBRE','ESTAÑO','HIERRO','MAGNESIO',
             'MANGANESO','MOLIBDENO','ORO','PLATA','PLOMO','SELENIO','ZINC']
met = met[met["MINERAL"].isin(MINERALES)]
```

**Las unidades de medida no son homogéneas**: `TMF`, `Kg.f.` y `Grs.f.` conviven
en la misma columna de valores. **No se pueden sumar minerales entre sí sin
convertir.** Para un índice de intensidad minera hay que decidir explícitamente
qué se agrega y en qué unidad (o valorizar a precios, con lo que eso implica).

**Las cifras son preliminares y se reajustan**: el propio archivo dice "ajustadas
al 28 de abril de 2026". Anotar la fecha de corte al citar cualquier número.

---

## 3. MINEM — empleo minero

`empleo_minero_2020_may2026.xlsx` — hoja única `Empleo Minero`, 36 × 92.

Serie mensual de empleo por departamento, enero 2020 – mayo 2026. Fuente:
Declaración Estadística Mensual (ESTAMIN), ajustada al 30 de junio de 2026.

**Formato ancho y con encabezado de dos niveles**: la fila 4 tiene los años, la
fila 5 los meses. Requiere reestructurar a formato largo antes de usar.

### Trampas

- **Hay columnas `Promedio YYYY` intercaladas** entre los bloques de meses. Si
  se hace `melt` sin filtrarlas, entran como si fueran un mes más y duplican el
  total anual.
- **Las últimas filas no son datos**: `Total general`, una fila vacía y cuatro
  líneas de notas al pie ("Datos preliminares", "Fuente: …", "Elaboración: …").
  Cortar por lista de departamentos, no por `dropna()`.
- 25 departamentos, incluidos Callao, Loreto, Tumbes y Ucayali (que no aparecen
  en producción metálica).

---

## 4. PCM — mesas de diálogo y compromisos

Datos abiertos de la Secretaría de Gestión Social y Diálogo.

| Archivo | Filas | Casos únicos |
|---|---:|---:|
| `mesas-dialogo.csv` | 19 | 19 |
| `compromisos-dialogo.csv` | 506 | 27 |
| `diccionario-mesas-dialogo.xlsx` | — | diccionario de variables |

**Lectura obligatoria — separador `;` y codificación latin-1:**

```python
pd.read_csv("datos/mesas-dialogo.csv", sep=";", encoding="latin-1")
```

### Limitación que condiciona el diseño

**`compromisos-dialogo.csv` contiene únicamente compromisos abiertos.** El
desglose real de `ESTADO ACTUAL DEL COMPROMISO` es:

- `ABIERTO - EN PROCESO` — 498
- `ABIERTO - POR INICIAR` — 8

No hay ni un solo compromiso cerrado, cumplido o incumplido. El archivo de
origen se llama, literalmente, "Compromisos **Abiertos** en Espacios de
Diálogo". **De aquí no sale una tasa de cumplimiento**, que es justo lo que
haría falta para la hipótesis sobre incumplimiento de acuerdos (ver
`notas/ideas sueltas.md`). Sirve para medir *carga* de compromisos pendientes
por territorio, no cumplimiento. Si la hipótesis lo necesita, hay que buscar
otra fuente y declarar este límite.

Los 506 compromisos se reparten en `PIP` (305) y `ACTIVIDAD` (201).

### Otras trampas

- **Los nombres de columna traen erratas y espacios del origen.** El caso
  extremo es `'ENTIDENTIDAD QUE PRESIDE EL ESPACIOAD '`. También
  `'DESCRIPCIÓN DEL DOCUMENTO  DE CREACIÓN '` (doble espacio, espacio final).
  No los "corrijas" en silencio: renombra en un paso explícito y documentado.
- **El diccionario no coincide con los CSV.** `diccionario-mesas-dialogo.xlsx`
  documenta variables como `NOMBRE_CASO`, `UNIDAD_TERRITORIAL`, `REGION`, pero
  las columnas reales son `NOMBRE DEL CASO`, `UNIDAD TERRITORIAL`, `REGIÓN`.
  El diccionario describe el modelo de datos, no el CSV exportado.
- Ambos CSV traen `LONGITUD` y `LATITUD`, así que se pueden mapear.
- Los dos archivos no se alinean: 19 mesas frente a 27 casos con compromisos.

---

## 5. Congreso — proyectos de ley sobre minería

`proyectos-ley-mineria.json` — 251 proyectos, período parlamentario 2021-2026,
presentados entre el 17/08/2021 y el 03/06/2026.

**Este archivo lo genera `descargar-datos.sh`**, no se descarga tal cual: el
script consulta la API SPLey con seis términos (`mineria`, `minera`, `minero`,
`canon`, `concesion minera`, `socioambiental`) y deduplica por
`(perParId, pleyNum)`.

Campos por proyecto: `pleyNum`, `titulo`, `desEstado`, `fecPresentacion`,
`desProponente`, `autores` (cadena con nombres separados por `;`).

Estados: `EN COMISIÓN` 108 · `Publicada en El Peruano` 50 · `DICTAMEN` 46 ·
`Orden del Día` 24 · resto menor. Proponente: Congreso 243, Poder Ejecutivo 3,
Gobiernos Locales 3.

### Advertencias

- **La API no está documentada ni licenciada oficialmente.** Puede cambiar o
  dejar de responder sin aviso. Rechaza User-Agent de scripts.
- Las claves `_fuente`, `_advertencia`, `_endpoint`, `_descargado` y
  `_terminos_buscados` están dentro del JSON a propósito: son la procedencia.
  **Conservarlas** al derivar cualquier archivo de este.
- La búsqueda es por palabra clave sobre el título, así que tiene falsos
  positivos y negativos. No es un censo de legislación minera.

---

## 6. Problema transversal: los departamentos no se pueden cruzar tal cual

**Ninguna fuente escribe los departamentos igual que las otras, y algunas se
contradicen internamente.** Verificado:

| Fuente | Áncash | Apurímac | San Martín |
|---|---|---|---|
| Producción metálica | `ÁNCASH` | `APURÍMAC` | — |
| Producción **carbonífera** | `ANCASH` ⚠️ | — | — |
| Producción no metálica | `ÁNCASH` | — | `SAN MARTÍN` |
| Empleo minero | `ÁNCASH` | `APURÍMAC` | `SAN MARTÍN` |
| `mesas-dialogo.csv` | `ANCASH` | `APURIMAC` | — |
| `compromisos-dialogo.csv` | `ÁNCASH` | `APURÍMAC` | `SAN MARTIN` ⚠️ |

Los tres archivos del **mismo ZIP** del MINEM ya discrepan entre sí. Cualquier
`merge` por nombre sin normalizar pierde filas en silencio.

Normalizar siempre antes de cruzar:

```python
import unicodedata
def norm_dep(s):
    s = unicodedata.normalize("NFKD", str(s).strip().upper())
    return "".join(c for c in s if not unicodedata.combining(c))
```

**Además, `mesas-dialogo.csv` trae valores compuestos**: `CUSCO/UCAYALI` y
`PASCO/JUNIN`. Hay que decidir explícitamente si se duplica la fila, se asigna
a uno solo o se excluye — y dejarlo escrito.

Ojo también con la cobertura: producción metálica cubre 18 departamentos;
empleo, 25. Un `merge` interno recorta la muestra sin avisar.

---

## Fuentes que faltan y por qué

- **Canon transferido por distrito (MEF).** Es la variable teóricamente
  correcta. El portal de transparencia es una aplicación de los años 2000 sin
  exportación: hay que consultarla pantalla por pantalla. Por eso el proyecto
  usa producción y empleo como proxy, con los límites declarados en
  `estado-del-proyecto.tex` (ruido de precios internacionales, rezago de un año
  o más entre producción y transferencia).
- **INEI.** El servidor rechaza conexiones automatizadas de forma intermitente.
