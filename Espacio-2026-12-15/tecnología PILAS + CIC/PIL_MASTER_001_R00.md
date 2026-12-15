# Tesis doctoral — Documento maestro de tecnología PILAS + CIC

**Código de ruta:** T11 | **Revisión:** R00 | **Fecha:** 2026-12-10 | **Estado:** anteproyecto doctoral; no validado industrialmente.

Fuentes internas: carpeta `tecnología de planta de oro`, TES-AU-MASTER-001_R01.md (capítulo 11), R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS. Las propuestas metodológicas R00 no son datos de planta.

## Resumen
Programa de investigación de la ruta T11 para recuperación de oro mediante lixiviación en pilas y adsorción en columnas. Integra ocho capítulos, 37 posiciones de activos, 164 títulos gráficos (R03 y R05), 142 registros de planos, 32 balances y 24 registros de laboratorio propuestos. No contiene resultados originales validados.

## Problema y justificación
La heterogeneidad mineralógica, preparación del mineral, permeabilidad, dinámica de extracción y adsorción e inventarios de agua y oro condicionan el desempeño. Se plantea una evaluación integral que preserve trazabilidad y seguridad.

## Objetivo general e hipótesis
Evaluar la relación entre preparación, respuesta de lixiviación y adsorción, balance de agua y recuperación global, mediante ensayos y conciliación de inventarios. Hipótesis: seleccionar condiciones de preparación y adsorción a partir de caracterización y ensayos representativos mejora el desempeño frente a una referencia no optimizada, sin exceder restricciones de contención, ambiente y seguridad. No se afirma que esté demostrada.

## Metodología doctoral
Caracterizar dominios y variabilidad, diseñar ensayos de columna y adsorción replicados, definir plan de muestreo, medir masa/Au/agua e inventarios por intervalos, analizar incertidumbre y comparar escenarios técnicos y económicos. Predefinir hipótesis nula y criterios estadísticos. Evaluar riesgos, permisos, estabilidad y contención por especialistas. Los parámetros de operación, reactivos, costos, resultados y conclusiones experimentales permanecen pendientes.

## Índice de capítulos y eBooks
| Capítulo | Etapa original | Activos | eBook |
|---|---|---:|---|
| 01 | T11-E01 — Recepción y alimentación | 4 | [eBook](ebook_T11-E01.md) |
| 02 | T11-E02 — Trituración y cribado | 5 | [eBook](ebook_T11-E02.md) |
| 03 | T11-E03 — Aglomeración y preparación | 4 | [eBook](ebook_T11-E03.md) |
| 04 | T11-E04 — Lixiviación en pilas | 4 | [eBook](ebook_T11-E04.md) |
| 05 | T11-E05 — Gestión de soluciones | 5 | [eBook](ebook_T11-E05.md) |
| 06 | T11-E06 — Adsorción en columnas | 4 | [eBook](ebook_T11-E06.md) |
| 07 | T11-E07 — Relaves y agua | 5 | [eBook](ebook_T11-E07.md) |
| 08 | T11-E08 — Servicios transversales | 6 | [eBook](ebook_T11-E08.md) |

## Arquitectura del proceso
T11-E01 Recepción y alimentación → T11-E02 Trituración y cribado → T11-E03 Aglomeración y preparación → T11-E04 Lixiviación en pilas → T11-E05 Gestión de soluciones → T11-E06 Adsorción en columnas → T11-E07 Relaves y agua → T11-E08 Servicios transversales

Secuencia documental; E07 y E08 son interfaces y servicios, no necesariamente operaciones en serie. Solución rica de E04 pasa a E05/E06; solución empobrecida puede retornar según PFD aprobado. Carbón cargado se transfiere al circuito receptor.

## Desarrollo por etapa

### T11-E01 — Recepción y alimentación

**Frontera:** Mineral ROM y lotes → Mineral pesado y caracterizado. **Variables:** Humedad, ley de cabeza, distribución de tamaños, variabilidad entre lotes. **Investigación:** Comparar dominios mediante compósitos independientes y duplicados de campo; cuantificar incertidumbre de tonelaje y ley.

**Balance:** Masa húmeda, humedad, masa seca y Au de cada lote; inventario inicial/final de patio. **Laboratorio:** ROM, descarga de alimentador; Humedad, Au por ensayo al fuego, granulometría; considerar oro grueso y tamiz metálico si se justifica.

**Activos:** 4 posiciones. Véase [eBook](ebook_T11-E01.md) y los registros maestros.

### T11-E02 — Trituración y cribado

**Frontera:** Mineral ROM → Producto triturado y retornos de criba. **Variables:** P80, tamaño máximo, abrasividad, energía específica y disponibilidad. **Investigación:** Contrastar distribuciones de tamaño y generación de finos frente a la respuesta de permeabilidad de la etapa siguiente.

**Balance:** Masa seca y Au de alimentación, producto, retorno y pérdidas; separar recirculaciones internas. **Laboratorio:** Alimentación, producto de trituración, sobretamaño y pasante de criba; Granulometría por tamizado, humedad, Au por fracciones, caracterización de abrasividad.

**Activos:** 5 posiciones. Véase [eBook](ebook_T11-E02.md) y los registros maestros.

### T11-E03 — Aglomeración y preparación

**Frontera:** Mineral triturado, agua y adiciones autorizadas → Mineral aglomerado y apilado. **Variables:** Permeabilidad, resistencia de aglomerados, humedad y segregación. **Investigación:** Comparar alternativas de preparación por ensayos de columna y estabilidad física; no fijar dosificaciones sin ensayos y autorización.

**Balance:** Masa seca, agua incorporada, adiciones e inventario apilado; Au asociado al mineral. **Laboratorio:** Alimentación, producto aglomerado, lotes apilados; Humedad, distribución granulométrica, resistencia y permeabilidad; ensayos de columna.

**Activos:** 4 posiciones. Véase [eBook](ebook_T11-E03.md) y los registros maestros.

### T11-E04 — Lixiviación en pilas

**Frontera:** Mineral apilado y solución de proceso → Solución rica, mineral residual e inventario en pila. **Variables:** Extracción acumulada, estabilidad, drenaje, balance hídrico y contención. **Investigación:** Diseño experimental por dominio y tiempo de residencia; contrastar curvas de extracción en columnas replicadas y evaluar incertidumbre y escalamiento. Diseño de contención por especialistas.

**Balance:** Balance dinámico de Au sólido/disuelto, agua, inventario retenido y pérdidas verificadas; no asumir estado estacionario. **Laboratorio:** Mineral antes de apilar, solución de entrada y drenaje, mineral agotado cuando accesible de forma segura; Au en sólidos y solución, química de agua y solución según procedimiento autorizado, permeabilidad y caracterización geoquímica.

**Activos:** 4 posiciones. Véase [eBook](ebook_T11-E04.md) y los registros maestros.

### T11-E05 — Gestión de soluciones

**Frontera:** Solución rica, retornos y aportes externos → Solución a CIC, retornos y almacenamiento. **Variables:** Caudal, nivel, inventario, integridad, capacidad ante eventos meteorológicos. **Investigación:** Reconciliar mediciones de caudal y nivel con cambios de almacenamiento y escenarios meteorológicos; verificar integridad sin establecer parámetros operativos no aprobados.

**Balance:** Volumen inicial/final de pozas, entradas, salidas, precipitación, evaporación y transferencias; Au disuelto por corriente. **Laboratorio:** Pozas, alimentación y retorno de CIC, puntos de monitoreo autorizados; Au disuelto, sólidos suspendidos, química de solución y parámetros ambientales según plan aprobado.

**Activos:** 5 posiciones. Véase [eBook](ebook_T11-E05.md) y los registros maestros.

### T11-E06 — Adsorción en columnas

**Frontera:** Solución rica y carbón → Solución empobrecida y carbón cargado. **Variables:** Curva de ruptura, carga de Au, pérdidas de carbón y desempeño hidráulico. **Investigación:** Evaluar curvas de ruptura y capacidad de adsorción mediante campañas replicadas; identificar incertidumbre de ley e inventario de carbón.

**Balance:** Au de solución entrante/saliente, Au acumulado en carbón y pérdidas; inventario de carbón seco. **Laboratorio:** Solución de entrada y salida de columnas; carbón fresco, cargado y finos cuando proceda; Au disuelto, Au en carbón, humedad, granulometría y actividad del carbón; blancos y estándares de matriz adecuada.

**Activos:** 4 posiciones. Véase [eBook](ebook_T11-E06.md) y los registros maestros.

### T11-E07 — Relaves y agua

**Frontera:** Mineral agotado en pila y corrientes residuales aplicables → Agua recuperada, residuos caracterizados y almacenamiento autorizado. **Variables:** Balance hídrico, geoquímica, integridad y permisos. **Investigación:** Determinar aplicabilidad real de espesador, filtro e instalación de relaves del catálogo; evaluar mineral agotado y corrientes auxiliares sin asumir que la pila genera relaves convencionales.

**Balance:** Agua, sólidos residuales y Au remanente; inventarios y transferencias hacia sistemas autorizados. **Laboratorio:** Agua recuperada, residuos auxiliares, mineral agotado y puntos ambientales autorizados; Au residual, humedad, caracterización geoquímica y calidad de agua conforme a permisos.

**Activos:** 5 posiciones. Véase [eBook](ebook_T11-E07.md) y los registros maestros.

### T11-E08 — Servicios transversales

**Frontera:** Energía, agua, consumibles, información y servicios → Servicios disponibles, datos y residuos auxiliares. **Variables:** Disponibilidad, calibración, mantenimiento, seguridad y ciberseguridad. **Investigación:** Evaluar calidad de datos, disponibilidad y consumo específico mediante registros auditables; verificar alarmas, calibraciones y competencias según planes autorizados.

**Balance:** Agua y consumos auxiliares cuando apliquen; energía en kWh y disponibilidad; no imputar Au a servicios sin evidencia. **Laboratorio:** Medidores, laboratorio, registros de mantenimiento y corrientes auxiliares; Calibración, control metrológico, consumos, QA/QC y auditoría de datos.

**Activos:** 6 posiciones. Véase [eBook](ebook_T11-E08.md) y los registros maestros.

## Documentación controlada
- [Documento técnico](PIL_TECNOLOGIA_R00.md)
- [Listado maestro único de infografías](PIL_INF_R00.md)
- [Listado maestro de planos de ingeniería](PIL_PL_R00.md)
- [Listado maestro de activos físicos](PIL_ACT_R00.md)
- [Listado maestro de balances metalúrgicos](PIL_BAL_R00.md)
- [Listado maestro de muestreos y laboratorio](PIL_LAB_R00.md)

## Alcance y validación
Se preserva T11 y sus ocho etapas; no se añaden etapas de elución o fundición ajenas a la ruta. La etapa E07 conserva los activos fuente, sujetos a aplicabilidad. Capacidad 500 t/d referencial, no diseño aprobado. R03 y R05 se integran en un solo listado de infografías; R04 se conserva como catálogo separado de planos. Los resultados, discusión y conclusiones científicas, ingeniería definitiva y validación académica son pendientes explícitos.

## Referencias internas y bibliografía
R01–R05 de la carpeta matriz, capítulo T11. Referencias candidatas de cada etapa se conservan en los eBooks y fichas; no se verificaron externamente.

