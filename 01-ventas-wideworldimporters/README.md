# Ventas WideWorldImporters

[![Reporte de ventas](../docs/img/01-ventas-1.png)](https://app.powerbi.com/view?r=eyJrIjoiZTcxNDc0OTctYjY2Zi00M2IzLWJiM2UtMjExOGJiMjk4MzZiIiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)

**[▶ Abrir el tablero en la web](https://app.powerbi.com/view?r=eyJrIjoiZTcxNDc0OTctYjY2Zi00M2IzLWJiM2UtMjExOGJiMjk4MzZiIiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)** · funciona en computador y celular.

**Pregunta de negocio:** ¿cómo evolucionan las ventas de un mayorista, cuántos clientes y transacciones las generan, con qué margen y dónde se concentran?

**Datos:** [WideWorldImporters](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/wide-world-importers), la base de ejemplo de Microsoft (licencia MIT) de un mayorista ficticio en Estados Unidos. Contiene ventas desde enero de 2013 hasta mayo de 2016, servidas desde SQL Server.

## Hallazgos

| Año | Ventas (USD) | Crecimiento vs. año anterior | Clientes |
|---|---|---|---|
| 2013 | 45,7 millones | — | 625 |
| 2014 | 49,9 millones | +9,2 % | 640 |
| 2015 | 54,0 millones | +8,1 % | 657 |
| 2016 (ene–may) | 22,6 millones | −0,2 % frente a ene–may 2015 | 663 |

- **Crecimiento:** el negocio crece cerca de 8–9 % al año, con un margen bruto estable de alrededor del 50 %.
- **Ticket estable:** el ingreso promedio por transacción se mantiene cerca de USD 2.400, así que el crecimiento viene de más transacciones y más clientes, no de vender más caro.
- **2016:** como solo tiene datos hasta mayo, la comparación se hace contra el mismo periodo de 2015. Si se comparara contra el año completo, mostraría una caída falsa de más de 50 %.

## Qué hice

**Versión 1** (curso *Herramientas de big data*, Especialización en Analítica de Datos, CUN, 2025):
- **Base de datos:** restauré WideWorldImporters en SQL Server y la conecté a Power BI.
- **Modelo de ventas:** facturas, líneas de factura, clientes, ciudades, estados y productos.
- **Tablero:** segmentadores de estado y año, tendencia mensual, indicadores y mapas.

**Versión 2:**
- **Mapa corregido:** muchas ciudades aparecían en Europa, África y Asia porque se ubicaban solo por su nombre (por ejemplo, Paris o Lisbon). Ahora se ubican con "ciudad, estado, USA" y todas quedan en Estados Unidos.
- **Medidas DAX nuevas:**
  - Utilidad y margen bruto.
  - Ventas del año anterior y crecimiento, ajustados para el año incompleto.
- **Indicador reemplazado:** "número de ciudades" no ayudaba a la pregunta de negocio, así que lo cambié por crecimiento anual y margen.

```dax
Ubicacion ciudad =
'Application Cities'[CityName] & ", " & RELATED ( 'Application StateProvinces'[StateProvinceName] ) & ", USA"

Ventas anio anterior =
VAR ultima = CALCULATE ( MAX ( 'Sales Invoices'[InvoiceDate] ), ALL ( 'Sales Invoices' ) )
RETURN
    CALCULATE (
        [Ventas Totales],
        SAMEPERIODLASTYEAR ( 'Sales Invoices'[InvoiceDate].[Date] ),
        'Sales Invoices'[InvoiceDate] <= EDATE ( ultima, -12 )
    )

Var % vs anio anterior = DIVIDE ( [Ventas Totales] - [Ventas anio anterior], [Ventas anio anterior] )

Margen bruto % = DIVIDE ( SUM ( 'Sales InvoiceLines'[LineProfit] ), [Ventas Totales] )
```
