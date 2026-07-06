# Diagrama de diseño del agente

## 1. Vista general del pipeline

```mermaid
flowchart TD
    A[URLs públicas\n+ dataset ficticio de respaldo] --> B[Web scraping\nrequests + BeautifulSoup\nrespeta robots.txt]
    B --> C[Datos crudos:\ntexto + fuente]
    C --> D[Limpieza y estructuración\npandas.DataFrame]
    D --> E[Clasificación por comentario\nLLM: sentimiento + tema principal\nsalida estructurada Pydantic]
    E --> F[Dataset procesado\nlisto para lectura del modelo]

    F --> G[Resumen estadístico\n% por sentimiento, conteo por fuente]
    F --> H[Top temas recurrentes\nfrecuencia de palabras clave]

    G --> I[Reporte de percepción de marca\nLLM con salida estructurada]
    H --> I

    F --> J[Agente Q&A\nLLM + tools sobre el dataset]
    G --> J
    H --> J

    J --> K[Usuario hace preguntas\nsobre la percepción de la marca]
```

## 2. Arquitectura de componentes

```mermaid
flowchart LR
    subgraph SCRAPING["Obtención de datos"]
        S1[extraer_texto_de_url]
        S2[scrapear_urls]
        S3[DATASET_EJEMPLO\nficticio, 'Café Sumak']
    end

    subgraph PROC["Procesamiento"]
        P1[limpiar_texto]
        P2[construir_dataframe]
        P3[clasificar_comentarios\nsentimiento + tema]
        P4[calcular_resumen_estadistico]
        P5[obtener_top_temas]
    end

    subgraph AGENTE["Agente Q&A"]
        T1[Tool: obtener_resumen_estadistico]
        T2[Tool: obtener_top_temas]
        T3[Tool: buscar_comentarios]
        AG[create_agent\nLLM + tools + memoria]
    end

    subgraph REPORTE["Reporte final"]
        R1[generar_reporte_percepcion\nLLM salida estructurada]
    end

    subgraph OLLAMA["Ollama"]
        LLM[(gemma4:31b-cloud)]
    end

    subgraph GUI["Interfaz gráfica (Gradio)"]
        UI1[Panel: marca + URLs]
        UI2[Vista previa de datos]
        UI3[Botón: reporte]
        UI4[Chat Q&A]
    end

    S1 --> S2 --> P2
    S3 --> P2
    P2 --> P1 --> P3
    P3 --> P4
    P3 --> P5

    P4 --> T1
    P5 --> T2
    P3 --> T3

    T1 --> AG
    T2 --> AG
    T3 --> AG
    AG --> LLM

    P4 --> R1
    P5 --> R1
    P3 --> R1
    R1 --> LLM

    UI1 --> P2
    P3 --> UI2
    R1 --> UI3
    AG --> UI4
```

## 3. Flujo de una pregunta en la sesión de Q&A

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Agente (LLM)
    participant T as Tools (sobre DataFrame)

    U->>A: "¿Qué se dice sobre el precio?"
    A->>T: buscar_comentarios("precio", limite=5)
    T-->>A: comentarios coincidentes + fuente + sentimiento
    A->>T: obtener_resumen_estadistico()
    T-->>A: % positivo/neutral/negativo
    A-->>U: Respuesta fundamentada en los datos reales,\ncon ejemplos citados
```
