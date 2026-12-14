# eBook 05 — T11-E05: Gestión de soluciones

**Código de ruta:** T11 | **Revisión:** R00 | **Fecha:** 2026-12-10 | **Estado:** anteproyecto doctoral; no validado industrialmente.

Fuentes internas: carpeta `tecnología de planta de oro`, TES-AU-MASTER-001_R01.md (capítulo 11), R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS. Las propuestas metodológicas R00 no son datos de planta.

## Índice
1. Fundamento y frontera
2. Base documental de ingeniería
3. Pregunta, hipótesis y metodología
4. Balance y laboratorio
5. Criterios de aceptación y entregables

## 1. Fundamento y frontera
La etapa se estudia dentro de T11 con entradas solución rica, retornos y aportes externos y salidas solución a cic, retornos y almacenamiento. Las variables relevantes son caudal, nivel, inventario, integridad, capacidad ante eventos meteorológicos. El circuito debe evaluarse por sus interfaces físicas, sin presuponer que todos los servicios están en serie.

## 2. Base documental de ingeniería (R01)
Tecnología: Pilas + CIC. Estado: propuesta conceptual.

##### Función y criterio de selección
Capacidad frente a eventos meteorológicos, integridad y balance hídrico. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Lixiviación en pilas. Salida principal conceptual: Adsorción en columnas. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Activos y fichas técnicas requeridas
| TAG propuesto | Activo | Ficha requerida | Estado |
|---|---|---|---|
| T11-E05-01 | Pozas | FT-T11-E05-01 | Solicitar al OEM |
| T11-E05-02 | bombas | FT-T11-E05-02 | Solicitar al OEM |
| T11-E05-03 | tuberías | FT-T11-E05-03 | Solicitar al OEM |
| T11-E05-04 | detección de fugas | FT-T11-E05-04 | Solicitar al OEM |
| T11-E05-05 | instrumentación | FT-T11-E05-05 | Solicitar al OEM |

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [ICMI](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/)
- [IFC](https://www.ifc.org/en/insights-reports/general-environmental-health-and-safety-guidelines/ehs-guidelines-oil-gas-mining)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.

## 3. Pregunta, hipótesis y metodología (propuesta R00)
Pregunta: ¿cómo incide la variabilidad de caudal, nivel, inventario, integridad, capacidad ante eventos meteorológicos sobre el desempeño verificable de esta etapa y del circuito? Hipótesis de trabajo: la caracterización y control de dichas variables reduce la incertidumbre del desempeño frente a una condición de referencia no caracterizada. La hipótesis nula es ausencia de diferencia demostrable.

Reconciliar mediciones de caudal y nivel con cambios de almacenamiento y escenarios meteorológicos; verificar integridad sin establecer parámetros operativos no aprobados.

Definir dominios mineralógicos, unidad experimental, réplicas independientes, criterios de inclusión y exclusión, calibración y plan estadístico antes de la campaña. Estimar incertidumbre e intervalos de confianza, considerar dependencia temporal y no confundir correlación con causalidad.

## 4. Balance y laboratorio
Volumen inicial/final de pozas, entradas, salidas, precipitación, evaporación y transferencias; Au disuelto por corriente. Puntos candidatos: Pozas, alimentación y retorno de CIC, puntos de monitoreo autorizados. Ensayos: Au disuelto, sólidos suspendidos, química de solución y parámetros ambientales según plan aprobado. La frecuencia se establece con base en variabilidad y representatividad, no por un valor inventado. Conciliar inventarios y datos de laboratorio; aplicar QA/QC y documentar no conformidades.

## 5. Criterios de aceptación y entregables
Entregar datos primarios, protocolo aprobado, análisis reproducible, balance reconciliado con incertidumbre, revisión de interfaces, verificación de activos y evaluación de riesgos. No emitir aprobación constructiva sin datos geotécnicos, hidráulicos y ambientales aplicables ni revisión profesional. Resultados, discusión empírica y conclusiones causales: pendientes de investigación.

## Registros vinculados
- [Listado maestro único de infografías](PIL_INF_R00.md)
- [Listado maestro de planos de ingeniería](PIL_PL_R00.md)
- [Listado maestro de activos físicos](PIL_ACT_R00.md)
- [Listado maestro de balances metalúrgicos](PIL_BAL_R00.md)
- [Listado maestro de muestreos y laboratorio](PIL_LAB_R00.md)

