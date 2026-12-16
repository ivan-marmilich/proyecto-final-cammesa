# Análisis de la Generación Renovable y Cumplimiento de la Ley 27.191 (Argentina)

Proyecto final de **Análisis de Datos con Python** orientado a evaluar la evolución de las energías renovables en el Mercado Eléctrico Mayorista (MEM) argentino, su peso dentro de la matriz de generación y el nivel de cumplimiento del objetivo legal vigente.

**Rol del equipo:** Consultores externos presentando resultados y conclusiones a gerencia / tomadores de decisión del sector energético.

---

## Ejes de análisis y preguntas de investigación

El proyecto se organiza en tres ejes principales:

1. **Evolución (desde 2011):** ¿Cuánto creció la generación de energía renovable desde 2011 y qué fuentes tuvieron mayor participación en ese crecimiento?
2. **Comparación de matriz:** ¿Cómo se distribuye la generación eléctrica total entre las distintas fuentes de energía (renovable, térmica, hidráulica y nuclear)?
3. **Cumplimiento de la Ley 27.191 (2025):** ¿Qué porcentaje de la demanda eléctrica total fue cubierto por energías renovables en 2025 y cómo se ubica frente al objetivo del **20 %** establecido por la ley?

---

## Criterio metodológico clave

Para evaluar correctamente el desempeño del sistema eléctrico es fundamental distinguir dos indicadores que responden preguntas distintas:

* **Generación renovable (GWh):** mide el volumen absoluto de energía producida por fuentes renovables y sirve para analizar su crecimiento histórico y la participación por tecnología.
* **Cobertura de la demanda (%):** mide qué proporción de la demanda eléctrica total del MEM fue abastecida con energía renovable (`Generación Renovable / Demanda Total × 100`). Este es el indicador específico requerido para evaluar el cumplimiento del **20 %** fijado por la **Ley 27.191**.

---

## KPIs definidos

* **Crecimiento acumulado e interanual de la generación renovable (`%`):** mide la expansión del volumen generado desde 2011.
* **Participación por fuente y tecnología (`%`):** mide el peso relativo de cada fuente dentro de la matriz total y dentro del bloque renovable (eólica, solar, hidráulica renovable, bioenergías).
* **Porcentaje de cobertura renovable de la demanda en 2025 (`%` vs. meta 20 %):** evalúa la brecha o cumplimiento respecto del objetivo de la Ley 27.191.

---

## Fuente de información

Los datos utilizados provienen de las estadísticas públicas e informes oficiales de la **Compañía Administradora del Mercado Mayorista Eléctrico S.A. ([CAMMESA](https://cammesaweb.cammesa.com/))**.

---

## Estructura del repositorio

```text
proyecto-final-cammesa/
├── README.md
├── notebook.ipynb
└── data/

```
## Ejecucion del notebook
- Las primeras dos celdas corresponden a la carga de archivos y librerias, ejecutar estas primero
- Cada archivo se analiza, limpia, explora y visualiza por orden, asi estan ordenadas las celdas