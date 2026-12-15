# Exportaciones de Colombia · enero–marzo 2025

[![Tablero de exportaciones](../docs/img/02-exportaciones-1.png)](https://app.powerbi.com/view?r=eyJrIjoiNzU1NjgzODItM2IyYS00OTQ0LTlmYWEtZjczZDI3MjRhN2FhIiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)

**[▶ Abrir el tablero en la web](https://app.powerbi.com/view?r=eyJrIjoiNzU1NjgzODItM2IyYS00OTQ0LTlmYWEtZjczZDI3MjRhN2FhIiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)** · funciona en computador y celular.

**Pregunta de negocio:** ¿cuánto exporta Colombia, a dónde y qué tan dependiente es de pocos mercados? ¿Cómo es el país destino que elijo?

**Datos:**
- Registros de exportación del DANE de enero, febrero y marzo de 2025: 116 mil filas con valor FOB en dólares, cantidad, país destino y lugar de salida.
- Tablas de los países destino: divisa, coordenadas y otros indicadores (población, desempleo y PIB, que se revisaron y se descartaron por calidad).

## Cómo se usa

Se elige un país en la lista y el tablero muestra:
- **Cuánto le vendió Colombia:** el valor exportado de enero a marzo, en USD.
- **Su puesto entre los destinos:** por ejemplo, Alemania es el #15 de 162.
- **Su peso para Colombia:** qué porcentaje de las exportaciones colombianas recibe.
- **Su moneda.**
- **Evolución:** las exportaciones de Colombia hacia ese país en cada mes.

La lista solo incluye los países que recibieron exportaciones colombianas en el periodo.

Las cifras se muestran completas, sin abreviaturas ambiguas: por ejemplo "USD 108.657" para Camboya o "USD 207,1 millones" para Alemania. Cuando la participación de un país es mínima, el tablero muestra "< 0,01 %" en lugar de un engañoso 0,00 %.

El gráfico **Top 10 destinos** no cambia con el país elegido, para mostrar siempre el panorama general.

## Hallazgos (calculados sobre los datos)

- **Total del trimestre:** USD 11.895 millones. Por mes:
  - Enero: 3.777 millones.
  - Febrero: 3.780 millones. Coincide con la cifra oficial del DANE.
  - Marzo: 4.338 millones, un 14,8 % más que febrero.
- **Concentración:** Estados Unidos recibe el 30,1 %. Los 5 primeros destinos suman el 50,6 % y los 10 primeros el 65,2 %.

## Qué hice

**Versión 1** (curso *Aplicación de inteligencia de negocios*, CUN, 2025):
- Modelo con 9 tablas en Power BI.
- Un gráfico por mes, mapa e indicadores del país destino.
- Minería de datos en Weka y Orange.

**Versión 2:**
- **Trimestre completo:** cargué marzo, que estaba en el archivo pero no en el tablero. En esa hoja la columna de valor venía mal escrita (`foobdol`).
- **Una sola tabla de hechos:** `Exportaciones` une los tres meses con `UNION`, relacionada con la dimensión de países.
- **Medidas DAX nuevas:**
  - FOB USD y FOB del mes anterior.
  - Variación mensual.
  - Participación por país.
  - Concentración de los 5 primeros destinos.
  - Top 10 de destinos, calculado con `RANKX`.
- **Correcciones de errores del original:**
  - La tarjeta "PIB" mostraba **240**, que era cuántos países tenían dato, no su PIB.
  - El desempleo aparecía como 0,07 en lugar de 7 %.
  - Los meses salían ordenados por valor y no por calendario.
  - La lista de países mostraba 250 países, incluidos 88 sin exportaciones. Ahora solo aparecen los 162 destinos reales.
- **Indicadores más útiles:** el desempleo y la población del país destino no ayudaban a la pregunta de negocio y faltaban para muchos países, por diferencias en los nombres. Los reemplacé por el valor exportado y el puesto del país como destino, calculado con `RANKX`.
- **Calidad de datos:** la columna de PIB de la fuente perdió el separador decimal en muchos países. Por ejemplo, Canadá aparece con 214 billones de dólares, cuando su PIB real ronda 2,1. Como no se puede corregir de forma confiable, la tarjeta ahora muestra la **participación del país en las exportaciones colombianas**, que sí es un dato confiable.

```dax
Exportaciones =
UNION (
    SELECTCOLUMNS ( 'Enero 2025',   "pais_destino", [pais_destino], "fobdol", [fobdol],  "Mes", "Enero",   "Mes numero", 1 ),
    SELECTCOLUMNS ( 'Febrero 2025', "pais_destino", [pais_destino], "fobdol", [fobdol],  "Mes", "Febrero", "Mes numero", 2 ),
    SELECTCOLUMNS ( 'Marzo 2025',   "pais_destino", [pais_destino], "fobdol", [foobdol], "Mes", "Marzo",   "Mes numero", 3 )
)

FOB top 10 paises =
IF ( NOT ISBLANK ( [FOB USD] ) && RANKX ( ALL ( 'codigo pais'[pais] ), [FOB USD] ) <= 10, [FOB USD] )
```

(La tabla real también incluye las columnas `origen` y `cantidad`.)
