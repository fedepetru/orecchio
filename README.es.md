[English](README.md) · **Español**

# Orecchio: análisis de reseñas de Google Maps para comercios

Orecchio es un servicio de consultoría para comercios (restaurantes, hoteles, bares, etc.) que convierte **miles de reseñas de Google Maps** en información útil. Detecta automáticamente los temas de los que habla la gente y mide el **sentimiento por tema**, para que el dueño sepa qué conservar y qué mejorar sin tener que leer todas las reseñas.

> Un comercio como la parrilla **Don Julio** (Palermo, Buenos Aires) tiene ~19.000 reseñas: imposible leerlas todas. Orecchio las procesa y las resume en un tablero.

![Tablero: filtros, números principales y nube de temas](docs/capturas/tablero-resumen.png)

*El tablero, de arriba hacia abajo: filtros por período y estrellas, números principales y temas más mencionados. El tamaño indica cuánto se menciona cada tema; el color va del rojo (negativo) al verde (positivo).*

## Lo más destacado

- **Del link al reporte:** se pega un link de Google Maps en la app web y se obtiene un tablero interactivo y un PDF.
- **Los temas se descubren, no están predefinidos:** un LLM lee una muestra de reseñas, propone los 10 temas principales y después clasifica cada reseña según esos temas.
- **Multilingüe:** detecta el idioma de cada reseña y la traduce al español. En el ejemplo, más de la mitad de las reseñas están en otros idiomas.
- **Tablero interactivo en un solo archivo HTML:** sin librerías externas; el navegador recalcula todo al cambiar los filtros.
- **Control de costos incorporado:** contraseña, tope de reseñas por análisis y límites de uso por sesión y para toda la demo.

## Cómo funciona (pipeline de 3 pasos)

```mermaid
flowchart LR
    G[Google Maps] --> C[collect_reviews.py<br/>Outscraper]
    C --> A[analyze_reviews.py<br/>Claude]
    A --> B[build_dashboard.py<br/>Tablero HTML]
    A --> P[pdf_report.py<br/>Reporte en PDF]
```

1. **`collect_reviews.py`** baja las reseñas de un comercio con la API de [Outscraper](https://outscraper.com): fecha, usuario, estrellas, cantidad de reseñas del usuario y texto. Guarda una versión cruda y otra normalizada en `data/`.
2. **`analyze_reviews.py`** usa la API de **Claude** (modelo Haiku) para:
   - descubrir los 10 temas principales a partir de una muestra de hasta 250 reseñas;
   - clasificar cada reseña, en tandas de 20: qué temas menciona y con qué sentimiento (positivo, negativo, neutro o mixto);
   - traducir al español las reseñas escritas en otros idiomas;
   - escribir el resumen general, el resumen de las reseñas de 4 estrellas y las quejas más frecuentes.
3. **`build_dashboard.py`** arma un tablero HTML autocontenido con:
   - filtros por período y estrellas que recalculan los números, los temas y los comentarios;
   - nube de temas, distribución por estrellas y sentimiento por tema;
   - comentarios reales: al hacer clic en un tema se ven hasta 5, ya clasificados;
   - puntos a mejorar: las quejas que más se repiten.

**Cómo se calcula el score.** Cada mención vale 1 si es positiva, 0,5 si es mixta o neutra y 0 si es negativa. El score es el promedio, de 0 (peor) a 100 (mejor). El análisis también guarda una versión ponderada, en la que pesan más los usuarios con más reseñas escritas, en escala logarítmica para que ninguno domine.

## Caso de ejemplo: Don Julio

El tablero generado está en **`dashboard_don-julio.html`** (descargarlo y abrirlo en un navegador). Analiza 721 reseñas con texto, de diciembre de 2025 a junio de 2026:

| Tema | Menciones | Score (0–100) |
|---|---|---|
| Experiencia general y detalles especiales | 296 | 91 |
| Postres y bebidas | 175 | 85 |
| Acompañamientos y entrada | 203 | 83 |
| Calidad de la carne | 526 | 81 |
| Atención y servicio | 487 | 76 |
| Ambiente y comodidad | 202 | 64 |
| Reservas y acceso | 119 | 41 |
| Hype y expectativas vs realidad | 141 | **27** |
| Precios y relación precio-calidad | 180 | **27** ← principal dolor |

La comida y la atención son fortalezas. El punto débil es el precio, y si la experiencia está a la altura de la fama del restaurante. La queja puntual que más se repite es "precios muy altos".

Hay un décimo tema, las quejas específicas, que no se muestra porque el tablero oculta los temas mencionados en menos del 10% de las reseñas.

![Sentimiento por tema](docs/capturas/tablero-temas.png)

*Sentimiento por tema: positivo en verde, mixto en amarillo, neutro en gris y negativo en rojo.*

## App web (Streamlit)

Además del pipeline por línea de comandos, hay una **app web** (`app.py`): se pega el link de Google Maps de un negocio, o su nombre, y genera el reporte, que se puede descargar en PDF o HTML.

```bash
pip install -r requirements.txt
streamlit run app.py     # lee las claves del .env
```

**Deploy en Streamlit Community Cloud:** conectar este repo en https://share.streamlit.io, elegir `app.py` como archivo principal y cargar en *Secrets* las variables de más abajo.

## Cómo correr el pipeline por línea de comandos

```bash
pip install -r requirements.txt
# crear un archivo .env con las claves (ver abajo)
python collect_reviews.py            # configurar el comercio dentro del script
python analyze_reviews.py don-julio
python build_dashboard.py don-julio
```

### Variables de entorno (`.env`)

El archivo `.env` **no se versiona** (está en `.gitignore`).

| Variable | ¿Obligatoria? | Para qué sirve |
|---|---|---|
| `OUTSCRAPER_API_KEY` | Sí | Bajar las reseñas |
| `ANTHROPIC_API_KEY` | Sí | Analizarlas con Claude |
| `APP_PASSWORD` | Solo para la app web, recomendada | Contraseña de acceso. Sin ella, el acceso es libre |
| `REVIEW_CAP` | No (por defecto: 100) | Máximo de reseñas por análisis en la app web |
| `MAX_TRIES` | No (por defecto: 3) | Análisis por sesión en la demo |
| `GLOBAL_CAP` | No (por defecto: 200) | Total de análisis de la demo, hasta que se reinicia la app |

## Guía del repositorio

Este README está en español y en inglés. Los comentarios del código, los prompts, la app y el tablero están en español.

| Ruta | Contenido |
|---|---|
| [`collect_reviews.py`](collect_reviews.py) | Paso 1: baja y normaliza las reseñas |
| [`analyze_reviews.py`](analyze_reviews.py) | Paso 2: temas, sentimiento, traducción y resúmenes |
| [`build_dashboard.py`](build_dashboard.py) | Paso 3: genera el tablero HTML |
| [`pdf_report.py`](pdf_report.py) | Genera el reporte en PDF |
| [`pipeline.py`](pipeline.py) | Los tres pasos como funciones, para la app web |
| [`app.py`](app.py) | App web en Streamlit |
| [`data/don-julio_analysis.json`](data/don-julio_analysis.json) | Resultados del análisis de ejemplo |

**Sobre los datos:** los archivos crudos descargados (`data/don-julio_reviews.json`, `data/raw/`) no se incluyen en el repo. El análisis y el tablero de ejemplo sí incluyen el texto y el nombre de usuario de las reseñas públicas analizadas.

## Estado

Prueba de concepto funcionando de punta a punta. Próximos pasos: escalar a la totalidad de las reseñas y agregar login multicliente, para que cada comercio acceda a su propio tablero.
