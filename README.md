# Agente Evaluador de Marca

Agente que automatiza la obtención de datos y el análisis de la **percepción de una
marca** en canales digitales: hace web scraping de páginas públicas, procesa los
comentarios obtenidos, genera un reporte de percepción, y permite hacer preguntas
(Q&A) sobre los datos.

> ⚠️ **Datos ficticios:** el dataset de ejemplo incluido (marca "Café Sumak") es
> completamente inventado, solo para fines académicos. No se usan datos reales de
> ninguna marca o cliente.

## Objetivo

1. Obtener comentarios/menciones mediante **web scraping** de páginas públicas
   (reseñas, foros, blogs, comentarios de sitios web).
2. **Procesar** esos datos: limpieza de texto, estructuración en tabla, clasificación
   de sentimiento y tema principal por comentario — todo esto en un formato compacto
   y eficiente para que el modelo lo "lea" (no se le pasa HTML crudo).
3. Generar un **reporte de percepción de marca**: sentimiento general, temas
   recurrentes, elogios/quejas frecuentes y recomendaciones.
4. Sostener una **sesión de preguntas y respuestas** sobre los datos ya procesados.

## Sobre "redes sociales" — decisión de diseño importante

Este proyecto **no** usa APIs oficiales de Twitter/X, Instagram, Facebook, etc.,
porque todas requieren credenciales/API keys — algo que el enunciado pide evitar
explícitamente ("no subas credenciales ni llaves"). En su lugar:

- Se hace web scraping de **páginas públicas** accesibles sin login (reseñas, foros,
  blogs, comentarios de sitios web), respetando `robots.txt`.
- Se incluye un **dataset ficticio** con formato "estilo red social" para completar el
  análisis de forma reproducible y sin depender de scraping en vivo.

## Arquitectura

Ver [`docs/diagrama_agente.md`](docs/diagrama_agente.md) para los diagramas completos.

```
URLs públicas + dataset ficticio
        │
        ▼
  Web scraping (requests + BeautifulSoup, respeta robots.txt)
        │
        ▼
  Limpieza y estructuración (pandas.DataFrame)
        │
        ▼
  Clasificación por comentario (LLM: sentimiento + tema, salida estructurada)
        │
        ├──▶ Resumen estadístico + Top temas
        │         │
        │         ▼
        │   Reporte de percepción de marca (LLM, salida estructurada)
        │
        ▼
  Agente Q&A (LLM + tools sobre el dataset procesado)
        │
        ▼
  Usuario pregunta sobre la percepción de la marca
```

## Listado de tools (agente de Q&A)

| Tool | Entrada | Qué hace |
|---|---|---|
| `obtener_resumen_estadistico` | — | Devuelve total de comentarios, % por sentimiento y conteo por fuente |
| `obtener_top_temas` | — | Devuelve los temas más recurrentes con su frecuencia |
| `buscar_comentarios` | `palabra_clave`, `limite` | Busca comentarios que mencionan una palabra clave, para citar ejemplos reales |

El agente **siempre** fundamenta sus respuestas en estas tools; el `system_prompt` le
prohíbe explícitamente inventar cifras. Detalle completo en
[`notebooks/agente_evaluador_marca.ipynb`](notebooks/agente_evaluador_marca.ipynb).

## Estructura del repositorio

```
agente-evaluador-marca/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
├── notebooks/
│   └── agente_evaluador_marca.ipynb   # Proyecto completo: scraping + procesamiento + reporte + Q&A + Gradio
└── docs/
    ├── diagrama_agente.md              # Diagramas de diseño (Mermaid)
    └── ejemplos_respuestas.md          # Ejemplos de conversaciones y reporte
```

## Instalación y ejecución (Google Colab / Jupyter)

1. Abre `notebooks/agente_evaluador_marca.ipynb` en Google Colab (o en Jupyter local,
   ver nota abajo).
2. Ejecuta las celdas en orden:
   - Instalan las dependencias de Python y el servidor de Ollama.
   - Levantan el servidor de Ollama en segundo plano.
   - Piden autenticarte (`ollama signin`) si usas el modelo cloud
     `gemma4:31b-cloud`.
3. Las celdas de scraping y procesamiento construyen el dataset (por defecto usan el
   dataset ficticio incluido; opcionalmente puedes pasar tus propias URLs públicas).
4. La última celda de código levanta la interfaz gráfica con Gradio
   (`demo.launch(share=True)`): panel para definir la marca/URLs, vista previa de
   datos, botón de reporte y chat de Q&A.

> **Nota — ejecución en Jupyter local (no Colab):** las celdas de instalación
> (`!apt-get`, `!curl ... install.sh`) están pensadas para Colab. En Jupyter local,
> reemplázalas por, en tu terminal: `curl -fsSL https://ollama.com/install.sh | sh`
> (o el instalador de [ollama.com](https://ollama.com/) para tu sistema operativo),
> luego `ollama serve` y `ollama signin`; y en la celda de Python, `pip install -r requirements.txt`
> en vez de los `!pip install` de la celda de Colab. El resto del notebook corre
> igual, sin cambios.

Requisito común a ambos entornos: modelo disponible en Ollama.
- Cloud (recomendado): `ollama signin` una vez, y listo (`gemma4:31b-cloud` no se
  descarga, corre en la nube de Ollama).
- Local: `ollama pull gemma4:e2b` (o el modelo que prefieras) y ajustar `MODELO_LLM`
  en la celda correspondiente del notebook.

## Cómo probar el agente (paso a paso en la interfaz)

1. En el panel "Datos a analizar", deja el nombre de marca por defecto ("Café Sumak")
   o cambia por el tuyo. Opcionalmente pega URLs públicas (una por línea) que
   mencionen esa marca.
2. Pulsa **"Obtener y procesar datos"** — verás una vista previa de los comentarios ya
   clasificados (sentimiento + tema) y un resumen estadístico.
3. Pulsa **"Generar reporte de percepción"** para el reporte completo.
4. En el chat, pregunta cosas como:
   - "¿Cuál es el sentimiento general hacia la marca?"
   - "¿Qué quejas se repiten más? Dame un ejemplo real."
   - "¿Qué se dice sobre el precio?"

Más ejemplos en [`docs/ejemplos_respuestas.md`](docs/ejemplos_respuestas.md).

## Seguridad y límites del agente

- Los porcentajes y estadísticas del reporte **no** los redacta libremente el LLM:
  provienen de cálculos de `pandas` (`calcular_resumen_estadistico`,
  `obtener_top_temas`); el LLM solo redacta el texto explicativo alrededor de esos
  números.
- El `system_prompt` del agente de Q&A instruye a no salirse de su rol (análisis de
  percepción de marca) y a no especular cuando el dataset no tiene información
  suficiente.
- **Limitación conocida:** al igual que en el proyecto hermano de este repositorio
  (agente de negociación de pagos), la regla anti-desvío del `system_prompt` reduce
  pero no elimina el riesgo de que un intento de *prompt injection* saque al modelo de
  su rol. No se presenta esto como un problema resuelto — ver el ejemplo 3 en
  `docs/ejemplos_respuestas.md`.
- **Limitación conocida del scraper:** `extraer_texto_de_url` es un extractor
  genérico (`<p>`/`<li>`) que funciona razonablemente bien en páginas de contenido
  (blogs, artículos, reseñas), pero en sitios con mucho menú/navegación puede capturar
  también texto de interfaz (enlaces de menú, pies de página) mezclado con el
  contenido real. Para un sitio específico en producción, conviene ajustar los
  selectores CSS a su estructura real (ej. `soup.select(".comment-body")`).
- El scraper respeta `robots.txt` antes de scrapear cada URL, usa un `User-Agent`
  identificable y una pausa entre requests (buena práctica de scraping educado).
- **No se usan datos reales de clientes ni de marcas reales** en ningún ejemplo o
  dataset de este repositorio.
- No se incluye ninguna credencial, llave de API, ni sesión de Ollama en el código:
  la autenticación (`ollama signin`) se hace localmente, y `.env` está en
  `.gitignore` (usa `.env.example` como plantilla de referencia).

## Notas de diseño

- El nombre del proyecto y el repositorio son genéricos: no se usa el nombre, marca ni
  logotipo de ninguna empresa proveedora de estos servicios.
- Modelo usado: **Ollama**, exclusivamente (`gemma4:31b-cloud` por defecto,
  configurable a cualquier otro modelo cloud o local de Ollama).
- Las salidas estructuradas (clasificación de comentarios y reporte final) usan
  `with_structured_output(..., method="function_calling")` explícitamente — con
  Ollama, dejar el método por defecto puede hacer que el modelo responda en prosa en
  vez de JSON y falle el parseo.
