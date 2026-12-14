# eBook 08 — T11-E08: Servicios transversales

**Código de ruta:** T11 | **Revisión:** R00 | **Fecha:** 2026-12-10 | **Estado:** anteproyecto doctoral; no validado industrialmente.

Fuentes internas: carpeta `tecnología de planta de oro`, TES-AU-MASTER-001_R01.md (capítulo 11), R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS. Las propuestas metodológicas R00 no son datos de planta.

## Índice
1. Fundamento y frontera
2. Base documental de ingeniería
3. Pregunta, hipótesis y metodología
4. Balance y laboratorio
5. Criterios de aceptación y entregables

## 1. Fundamento y frontera
La etapa se estudia dentro de T11 con entradas energía, agua, consumibles, información y servicios y salidas servicios disponibles, datos y residuos auxiliares. Las variables relevantes son disponibilidad, calibración, mantenimiento, seguridad y ciberseguridad. El circuito debe evaluarse por sus interfaces físicas, sin presuponer que todos los servicios están en serie.

## 2. Base documental de ingeniería (R01)
Tecnología: Pilas + CIC. Estado: propuesta conceptual.

##### Función y criterio de selección
Disponibilidad, calibración, mantenimiento, seguridad y ciberseguridad. La etapa debe demostrar su contribución al balance global mediante muestreo representativo y pruebas adecuadas.

##### Interfaces
Entrada: Relaves y agua. Salida principal conceptual: producto o corriente a circuito receptor según PFD. Relaves, retornos y servicios son ramales, no necesariamente pasos en serie.

##### Activos y fichas técnicas requeridas
| TAG propuesto | Activo | Ficha requerida | Estado |
|---|---|---|---|
| T11-E08-01 | Subestación | FT-T11-E08-01 | Solicitar al OEM |
| T11-E08-02 | MCC | FT-T11-E08-02 | Solicitar al OEM |
| T11-E08-03 | PLC/SCADA | FT-T11-E08-03 | Solicitar al OEM |
| T11-E08-04 | laboratorio | FT-T11-E08-04 | Solicitar al OEM |
| T11-E08-05 | taller | FT-T11-E08-05 | Solicitar al OEM |
| T11-E08-06 | sistemas de emergencia | FT-T11-E08-06 | Solicitar al OEM |

##### Especificación y validación
Para cada ficha: fabricante, modelo, servicio, capacidad y rango, dimensiones, materiales, potencia, interfaces, protecciones, mantenimiento, repuestos, garantía, plano GA, manual IOM, FAT/SAT y revisión. No asignar valores sin datos de mineral y oferta técnica.

##### Control, mantenimiento y verificación
Registrar entradas y salidas, disponibilidad, consumo específico aplicable, calidad de producto y desviaciones. Definir instrumentos mediante P&ID y matriz causa-efecto; verificar calibración, inspecciones, aislamiento de energía y competencia del operador. Para operaciones químicas, térmicas o presurizadas exigir ingeniería especializada, procedimientos autorizados y evaluación HAZOP.

##### Fuentes y material técnico
- [ISO](https://www.iso.org/management-system-standards-list.html)
- [IFC](https://www.ifc.org/en/insights-reports/general-environmental-health-and-safety-guidelines/ehs-guidelines-oil-gas-mining)

Manuales IOM específicos y fichas certificadas: pendientes de selección de modelo y solicitud formal.

## 3. Pregunta, hipótesis y metodología (propuesta R00)
Pregunta: ¿cómo incide la variabilidad de disponibilidad, calibración, mantenimiento, seguridad y ciberseguridad sobre el desempeño verificable de esta etapa y del circuito? Hipótesis de trabajo: la caracterización y control de dichas variables reduce la incertidumbre del desempeño frente a una condición de referencia no caracterizada. La hipótesis nula es ausencia de diferencia demostrable.

Evaluar calidad de datos, disponibilidad y consumo específico mediante registros auditables; verificar alarmas, calibraciones y competencias según planes autorizados.

Definir dominios mineralógicos, unidad experimental, réplicas independientes, criterios de inclusión y exclusión, calibración y plan estadístico antes de la campaña. Estimar incertidumbre e intervalos de confianza, considerar dependencia temporal y no confundir correlación con causalidad.

## 4. Balance y laboratorio
Agua y consumos auxiliares cuando apliquen; energía en kWh y disponibilidad; no imputar Au a servicios sin evidencia. Puntos candidatos: Medidores, laboratorio, registros de mantenimiento y corrientes auxiliares. Ensayos: Calibración, control metrológico, consumos, QA/QC y auditoría de datos. La frecuencia se establece con base en variabilidad y representatividad, no por un valor inventado. Conciliar inventarios y datos de laboratorio; aplicar QA/QC y documentar no conformidades.

## 5. Criterios de aceptación y entregables
Entregar datos primarios, protocolo aprobado, análisis reproducible, balance reconciliado con incertidumbre, revisión de interfaces, verificación de activos y evaluación de riesgos. No emitir aprobación constructiva sin datos geotécnicos, hidráulicos y ambientales aplicables ni revisión profesional. Resultados, discusión empírica y conclusiones causales: pendientes de investigación.

## Registros vinculados
- [Listado maestro único de infografías](PIL_INF_R00.md)
- [Listado maestro de planos de ingeniería](PIL_PL_R00.md)
- [Listado maestro de activos físicos](PIL_ACT_R00.md)
- [Listado maestro de balances metalúrgicos](PIL_BAL_R00.md)
- [Listado maestro de muestreos y laboratorio](PIL_LAB_R00.md)

