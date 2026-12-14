# Listado maestro de balances metalúrgicos — PILAS + CIC

**Código de ruta:** T11 | **Revisión:** R00 | **Fecha:** 2026-12-10 | **Estado:** anteproyecto doctoral; no validado industrialmente.

Fuentes internas: carpeta `tecnología de planta de oro`, TES-AU-MASTER-001_R01.md (capítulo 11), R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS. Las propuestas metodológicas R00 no son datos de planta.

Propuesta R00: 32 registros (4 por etapa). Sin datos operativos. Base de referencia 500 t/d de mineral seco únicamente para escenarios, no capacidad aprobada ni alimentación medida.

## Índice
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

## Convenciones y ecuaciones
Masa seca = masa húmeda × (1 − fracción de humedad en base húmeda). Au en sólidos [g] = masa seca [t] × ley [g/t]. Au en solución [g] = volumen [m³] × concentración [mg/L]. Para cada intervalo, residual = entradas − salidas − cambio de inventario; informar incertidumbre y criterio de aceptación previamente aprobado. No sumar retornos internos al balance externo. Recuperación global exige contabilizar inventarios, no confundir extracción de pila con recuperación en CIC.

## T11-E01 — Recepción y alimentación

Límite: Mineral ROM y lotes → Mineral pesado y caracterizado.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E01-01 | Masa seca y húmeda | Masa húmeda, humedad, masa seca y Au de cada lote; inventario inicial/final de patio. |
| BAL-T11-E01-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E01-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E01-04 | Indicadores y cierre | Humedad, ley de cabeza, distribución de tamaños, variabilidad entre lotes; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E02 — Trituración y cribado

Límite: Mineral ROM → Producto triturado y retornos de criba.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E02-01 | Masa seca y húmeda | Masa seca y Au de alimentación, producto, retorno y pérdidas; separar recirculaciones internas. |
| BAL-T11-E02-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E02-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E02-04 | Indicadores y cierre | P80, tamaño máximo, abrasividad, energía específica y disponibilidad; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E03 — Aglomeración y preparación

Límite: Mineral triturado, agua y adiciones autorizadas → Mineral aglomerado y apilado.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E03-01 | Masa seca y húmeda | Masa seca, agua incorporada, adiciones e inventario apilado; Au asociado al mineral. |
| BAL-T11-E03-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E03-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E03-04 | Indicadores y cierre | Permeabilidad, resistencia de aglomerados, humedad y segregación; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E04 — Lixiviación en pilas

Límite: Mineral apilado y solución de proceso → Solución rica, mineral residual e inventario en pila.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E04-01 | Masa seca y húmeda | Balance dinámico de Au sólido/disuelto, agua, inventario retenido y pérdidas verificadas; no asumir estado estacionario. |
| BAL-T11-E04-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E04-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E04-04 | Indicadores y cierre | Extracción acumulada, estabilidad, drenaje, balance hídrico y contención; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E05 — Gestión de soluciones

Límite: Solución rica, retornos y aportes externos → Solución a CIC, retornos y almacenamiento.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E05-01 | Masa seca y húmeda | Volumen inicial/final de pozas, entradas, salidas, precipitación, evaporación y transferencias; Au disuelto por corriente. |
| BAL-T11-E05-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E05-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E05-04 | Indicadores y cierre | Caudal, nivel, inventario, integridad, capacidad ante eventos meteorológicos; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E06 — Adsorción en columnas

Límite: Solución rica y carbón → Solución empobrecida y carbón cargado.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E06-01 | Masa seca y húmeda | Au de solución entrante/saliente, Au acumulado en carbón y pérdidas; inventario de carbón seco. |
| BAL-T11-E06-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E06-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E06-04 | Indicadores y cierre | Curva de ruptura, carga de Au, pérdidas de carbón y desempeño hidráulico; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E07 — Relaves y agua

Límite: Mineral agotado en pila y corrientes residuales aplicables → Agua recuperada, residuos caracterizados y almacenamiento autorizado.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E07-01 | Masa seca y húmeda | Agua, sólidos residuales y Au remanente; inventarios y transferencias hacia sistemas autorizados. |
| BAL-T11-E07-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E07-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E07-04 | Indicadores y cierre | Balance hídrico, geoquímica, integridad y permisos; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.

## T11-E08 — Servicios transversales

Límite: Energía, agua, consumibles, información y servicios → Servicios disponibles, datos y residuos auxiliares.

| Registro | Objeto | Datos requeridos / criterio |
|---|---|---|
| BAL-T11-E08-01 | Masa seca y húmeda | Agua y consumos auxiliares cuando apliquen; energía en kWh y disponibilidad; no imputar Au a servicios sin evidencia. |
| BAL-T11-E08-02 | Au e inventario | Leyes, concentraciones, masas y volúmenes asociados; contabilizar inventario si aplica |
| BAL-T11-E08-03 | Agua y sólidos | Entradas, salidas, almacenamiento, humedad y retornos aplicables; m³ por intervalo y t secas |
| BAL-T11-E08-04 | Indicadores y cierre | Disponibilidad, calibración, mantenimiento, seguridad y ciberseguridad; residual e incertidumbre; no aplicable cuando no exista corriente medible |

Registro de datos: intervalo, corriente, masa/volumen, ley/concentración, incertidumbre, muestra asociada, instrumento, responsable y estado. Valores: pendientes.


