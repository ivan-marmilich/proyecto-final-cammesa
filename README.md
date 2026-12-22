# Análisis de la Generación Renovable y Cumplimiento de la Ley 27.191 (Argentina)

Proyecto final de **Data Analysis con Python** (**Comunidad IT**) orientado a evaluar la evolución de las energías renovables en el Mercado Eléctrico Mayorista (MEM) argentino, su peso dentro de la matriz eléctrica y el grado de cumplimiento de la **Ley 27.191** en 2025.

**Rol del equipo:** Consultores externos presentando resultados y conclusiones a gerencia y tomadores de decisión del sector energético.

## Ejes de análisis

1. **Evolución (2011–2025):** cuánto creció la generación de energía renovable desde 2011 y qué fuentes lideraron ese crecimiento.
2. **Comparación de la matriz:** cómo se distribuye la generación eléctrica entre fuentes renovables y no renovables.
3. **Cumplimiento de la Ley 27.191 (2025):** qué porcentaje de la demanda eléctrica total fue cubierto con renovables en 2025 frente a la meta legal del **20 %**.

## Criterio metodológico clave

Para evaluar correctamente el desempeño del sistema eléctrico se distinguen dos indicadores:

- **Generación renovable (GWh):** volumen absoluto producido por fuentes renovables; permite medir su crecimiento histórico y la participación por tecnología.
- **Cobertura de la demanda (%):** proporción de la demanda eléctrica total del MEM abastecida con energía renovable (`Generación renovable / Demanda total × 100`). Es el indicador que define el cumplimiento del **20 %** fijado por la Ley 27.191.

## Principales hallazgos (2011–2025)

- **Crecimiento renovable:** **+1.800 %** desde 2011 (de 1.403 GWh a 26.658 GWh en 2025), con un punto de inflexión a partir de 2019 impulsado por la energía eólica y solar.
- **Cumplimiento legal en 2025:** las renovables cubrieron el **18,9 %** de la demanda del MEM (26.658 GWh sobre 141.251 GWh), quedando a **1,1 puntos porcentuales (~1.593 GWh)** del objetivo del 20 %.
- **Composición de la matriz:** la eólica explica el **64,4 %** del acumulado renovable (2011–2025); del lado no renovable, gas y vapor sostienen el **86,2 %** en 2025.
- **Brecha territorial:** Gran Buenos Aires concentra el **37,1 %** de la demanda nacional, mientras solo dos provincias (Santa Cruz y Chubut) presentan excedente renovable propio. El principal cuello de botella hoy es la **capacidad de transporte** hacia los grandes centros de consumo.

## Fuente de información

Estadísticas públicas e informes oficiales de la **Compañía Administradora del Mercado Mayorista Eléctrico S.A. ([CAMMESA](https://cammesaweb.cammesa.com/))**.

## Estructura del repositorio

```text
proyecto-final-cammesa/
├── data/            # Bases de datos del proyecto
├── notebook.ipynb   # Análisis exploratorio, métricas y visualizaciones
├── README.md        # Documentación general
└── .gitignore       # Archivos excluidos del control de versiones
```

## Ejecución del notebook

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/ivan-marmilich/proyecto-final-cammesa.git
   cd proyecto-final-cammesa
   ```
2. Instalar las librerías necesarias (`pandas`, `numpy`, `matplotlib`, `seaborn`).
3. Abrir `notebook.ipynb` en Jupyter Notebook, VS Code o Google Colab y ejecutar las celdas en orden, de arriba hacia abajo, para reproducir todos los cálculos y gráficos.

## Equipo

- **Iván Marmilich**
- **Santiago**

> Repositorio colaborativo basado en el original: [santisabb/proyecto-final-cammesa](https://github.com/santisabb/proyecto-final-cammesa).
