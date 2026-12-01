# 📣 Google Merchandise Store · Análisis de marketing digital · GA4 + Looker Studio

🇬🇧 [Read in English](README.md)

![Google Analytics 4](https://img.shields.io/badge/Google%20Analytics%204-E37400?logo=googleanalytics&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![Campos calculados](https://img.shields.io/badge/Campos%20calculados-CASE-5F6368)
![Git](https://img.shields.io/badge/Git%20%2B%20GitHub%20CLI-181717?logo=github&logoColor=white)

Un caso de negocio simulado con la cuenta de demostración pública de GA4 de la Google Merchandise Store (1 al 30 de septiembre de 2026): **137.067 sesiones, 1.921 compras e ingresos de USD 340.182**. Definí tres preguntas de negocio, analicé los datos en Google Analytics 4, construí un dashboard de tres páginas en Looker Studio (en español y en inglés) y escribí un resumen ejecutivo con recomendaciones para una directora de marketing.

---

## 🎯 Mensaje principal

> **El 94% de las compras proviene de Estados Unidos, a pesar de que hay países con muchas sesiones y casi ninguna compra. Conviene verificar a qué países envía la tienda antes de decidir las acciones de marketing. Además, solo 24% de los usuarios que inician el pago en mobile finaliza la compra, frente a 53% en desktop; se recomienda probar el pago en mobile y compararlo con desktop para identificar la causa.**

Resumen ejecutivo completo: [Español](docs/resumen_ejecutivo_ES.md) · [English](docs/executive_summary_EN.md)

## 🔗 Dashboards en vivo

| Idioma | Enlace |
|---|---|
| Español | [Abrir el dashboard](https://datastudio.google.com/s/nOQR1zB3rPA) |
| English | [Open the dashboard](https://datastudio.google.com/s/nDGLvODaLdo) |

## 📊 Dashboard

**Página 1 · Canales**
![Página de canales](images/es_1_canales.png)

**Página 2 · Embudo de compra**
![Página del embudo](images/es_2_embudo.png)

**Página 3 · Dispositivo y país**
![Página de dispositivo y país](images/es_3_dispositivo_pais.png)

> El informe existe en dos copias, una en español y una en inglés, de 3 páginas cada una. Las copias estáticas en PDF están en la carpeta [`dashboards/`](dashboards/).

## ❓ Preguntas de negocio

1. ¿Qué canales generan más compras e ingresos, y cuáles traen muchas sesiones con pocas compras?
2. ¿En qué paso del recorrido de compra (ver producto → agregar al carrito → iniciar el pago → comprar) abandonan más las personas?
3. ¿Qué dispositivos y países generan más compras, en total y en proporción a sus sesiones?

## 💡 Hallazgos principales

| Área | Hallazgo |
|---|---|
| 📣 **Canales** | Direct y Organic Search traen **87% de las sesiones y 87% de los ingresos**. Paid Search y Unassigned traen 11% de las sesiones, pero solo **3% de las compras**. |
| 🛒 **Embudo de compra** | De quienes ven un producto, **70%** no lo agrega al carrito; de quienes inician el pago, **52%** no compra. |
| 📱 **Dispositivos** | De quienes inician el pago, compra **24% en mobile y 53% en desktop**, y la brecha se mantiene dentro de un mismo canal. Desktop convierte 2,8% de sus sesiones en compra y mobile 0,5%. |
| 🌎 **Países** | **Estados Unidos concentra 94% de las compras** con 39% de las sesiones. Ningún otro país con 1.000 sesiones o más llega al promedio del sitio de 1,4% de compras por sesión. |
| ⚠️ **Hallazgo inesperado** | **32% de las sesiones no tiene país identificado** ("not set"), no generó compras y casi todas son de Direct + mobile. Inflan las sesiones, no las compras ni los ingresos; por eso el dashboard las excluye al comparar dispositivos y países. |

## ✅ Recomendaciones

| # | Recomendación | Por qué (dato) | Qué no sabemos |
|---|---|---|---|
| 1a | **Paid Search:** comparar el costo de los anuncios con los ingresos que generó el canal; si el costo es parecido o mayor, evaluar reducir o rediseñar la inversión. | Paid Search + Unassigned: 11% de las sesiones, 3% de las compras. | El costo de los anuncios. Ingresos no es ganancia. |
| 1b | **Unassigned:** pedir al equipo de marketing que revise el etiquetado de los enlaces. | GA4 no pudo asignar un canal a 7.296 sesiones. | Por qué no tienen canal; el etiquetado es una hipótesis. |
| 2 | **Pago en mobile:** probar el proceso desde un celular, comparar los medios de pago con desktop y ubicar en qué parte del pago se pierde la compra. | Compra 24% en mobile vs. 53% en desktop tras iniciar el pago. | La razón del abandono; las hipótesis son un proceso poco claro o pocos medios de pago. |
| 3 | **Países:** verificar a qué países envía la tienda antes de decidir dónde enfocar el marketing. | Estados Unidos: 94% de las compras. | A qué países envía la tienda. |
| 4 | **Sesiones sin país:** revisar su origen y, mientras tanto, reportarlas por separado y excluirlas del cálculo de conversión. | 32% de las sesiones, 0 compras. | Si es tráfico automático, sesiones sin ubicación por privacidad o mal etiquetado. |

*No se incluyen metas numéricas ni estimaciones de impacto porque la cuenta demo no tiene costos de publicidad ni de productos. Las cifras base (24% vs. 53%, 3% vs. 11%, 2,8% vs. 0,5%) sirven como punto de partida para medir cualquier mejora.*

## 🔧 Proceso

| Paso | Herramienta | Qué hice |
|---|---|---|
| 1. Definir las preguntas | — | Definí un caso simulado (una directora de marketing que decide dónde enfocar el próximo trimestre), tres preguntas de negocio y mis hipótesis antes de ver los datos. |
| 2. Explorar | Google Analytics 4 | Revisé canales de adquisición, recorrido de compra y eventos en la cuenta demo; fijé el periodo (1 al 30 de septiembre de 2026). |
| 3. Conectar y validar | Looker Studio | Conecté la fuente de datos de GA4 y comprobé cada cifra contra un número conocido de GA4 (p. ej. 137.067 sesiones; tabla de canales idéntica en 10 de 10 filas). |
| 4. Preparar campos | Looker Studio | Creé campos calculados: compras por sesión y un campo `CASE` para nombrar los pasos del embudo. |
| 5. Analizar | GA4 + Looker Studio | Comparé canales, embudo, dispositivo × canal y países; comparé los resultados con y sin el grupo dudoso "not set". |
| 6. Construir el dashboard | Looker Studio | Tres páginas con títulos-hallazgo, notas, filtro desplegable, tabla dinámica y gráficos de barras con línea de referencia; copia del informe en inglés. |
| 7. Documentar calidad de datos | Markdown | Registré 16 hallazgos de calidad de datos con la decisión tomada en cada uno. |
| 8. Recomendar | Markdown | Redacté cuatro recomendaciones, cada una con lo que vimos, lo que recomendamos y lo que no sabemos; resumen ejecutivo en español e inglés. |
| 9. Publicar | Git + GitHub CLI | Publiqué el repositorio con README bilingüe, PDF y capturas. |

Documentación técnica: [registro de calidad de datos](docs/data_quality_log.md)

## 🛠️ Habilidades demostradas

`Google Analytics 4` · `Canales de adquisición` · `Embudo de compra (abierto vs. cerrado)` · `Looker Studio` · `Campos calculados (CASE)` · `Filtros por gráfico` · `Tablas dinámicas` · `Validación de datos contra la fuente` · `Regla de muestra pequeña` · `Comparación dentro de niveles de otra variable` · `Hipótesis vs. conclusiones` · `Documentación de calidad de datos` · `Resumen ejecutivo y recomendaciones` · `Reportes bilingües (EN/ES)`

## 📁 Estructura del repositorio

```
├── README.md                  ← Versión en inglés
├── README.es.md               ← Estás aquí (español)
├── images/                    ← Capturas del dashboard (EN y ES)
├── dashboards/
│   ├── dashboard_EN.pdf       ← Exportación PDF, informe en inglés
│   └── dashboard_ES.pdf       ← Exportación PDF, informe en español
└── docs/
    ├── executive_summary_EN.md
    ├── resumen_ejecutivo_ES.md
    └── data_quality_log.md    ← 16 hallazgos y decisiones (EN + ES)
```

## ▶️ Cómo reproducirlo

1. Abre la cuenta demo de GA4 (Google Merchandise Store) con cualquier cuenta de Google; es de solo lectura.
2. Fija el rango de fechas del **1 al 30 de septiembre de 2026**.
3. Compara las cifras con los dashboards en vivo de arriba (sesiones 137.067; compras 1.921; ingresos USD 340.182). La cuenta demo redondea algunos valores.
4. Para rehacer el dashboard, crea un informe en Looker Studio con el conector de Google Analytics → Demo Account → "GA4 - Google Merch Shop" y usa la dimensión "Grupo de canales predeterminado de la sesión" (el [registro de calidad de datos](docs/data_quality_log.md) explica por qué).

## ⚠️ Supuestos y limitaciones

- **Cuenta demo:** datos de solo lectura, con cifras redondeadas; las filas de canales y de dispositivos suman un poco más que el total de sesiones (140.051 y 137.980 frente a 137.067) y no se pudo confirmar la causa.
- **Sin datos de costos:** no hay costo de anuncios ni de productos, así que **ingresos no es ganancia** y no se evalúa rentabilidad.
- **Direct** significa origen desconocido, no necesariamente alguien que escribió la dirección. Parte del tráfico podría ser interno de Google.
- **Muestras pequeñas:** canales, países y dispositivos con menos de 1.000 sesiones no se usan para recomendar (umbral de juicio, no una regla exacta).
- **Un solo mes:** no se puede confirmar estacionalidad ni tendencias.
- **Correlación no es causalidad:** GA4 muestra **dónde** ocurre una diferencia, no **por qué**; las causas mencionadas son hipótesis.
- El selector de canal de la página 2 del informe en inglés muestra su nombre de campo en español, porque Looker Studio conserva el nombre guardado en la fuente de datos.

## 🚀 Próximos pasos

Conseguir el costo de los anuncios; confirmar a qué países envía la tienda; revisar en GA4 los pasos dentro del pago; analizar varios meses para confirmar tendencias; revisar qué sitios generan el tráfico de Referral; repetir el análisis con los datos de GA4 en BigQuery (SQL).

## 👩‍💻 Autora

**Dámaris Cubos Rosas** · Analista de Datos Junior · [GitHub](https://github.com/damaris-cubos-rosas)

*Datos: cuenta de demostración pública de GA4 de la Google Merchandise Store, proporcionada por Google.*
