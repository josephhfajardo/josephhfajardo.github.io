# Dashboard de Vibraciones Mecánicas — HPS8 (HPS-B35K-001)

Tablero web interactivo para el seguimiento de condición vibracional del **Horizontal Pump System 8 (HPS8)** en **Lote 95 – Bretaña**, basado en el reporte de inspección del **21/12/2026** (analizador SKF CMXA80).

## Contenido del tablero
- **Semáforo Operativo:** KPIs generales, filtros por componente, estado o variable, valores recientes, límites de precaución/acción y probabilidades normalizadas.
- **Estadística y Gráficos:** comparativas con **Chart.js** para envolvente de aceleración (`gE`) y velocidad horizontal (`mm/s`), además de tabla estadística (`μ`, `σ`, `μ±2σ`, `μ±3σ`, ISO/SKF y límites efectivos).
- **Calculadora de Probabilidad:** simulador interactivo con función error (`erf`) para evaluar mediciones frente a la distribución histórica.
- **Diagnóstico y Recomendaciones:** ficha técnica (motor SIEMENS 1500 HP, cámara de empuje y bomba multietapas BAKER HUGHES), hallazgos y acciones programadas.

## Uso y actualización
1. Abre `index.html` en cualquier navegador o publícalo mediante **GitHub Pages** desde la rama `main` (`/`).
2. Para actualizar mediciones, edita el arreglo `DATA` dentro de `index.html` y guarda los cambios en el repositorio.

## Nota técnica
Los cálculos probabilísticos y el semáforo son de apoyo al mantenimiento predictivo y no sustituyen el análisis espectral ni los criterios normativos aplicables en campo.
