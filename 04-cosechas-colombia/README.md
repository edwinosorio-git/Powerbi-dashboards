# Cosechas de Colombia 2019–2023

[![Municipios](../docs/img/04-cosechas-1.png)](https://app.powerbi.com/view?r=eyJrIjoiZGJiYjg3OTktNTE2OC00NGY1LTgwYzUtMjg3OGMyODgyNTE3IiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)

**[▶ Abrir el tablero en la web](https://app.powerbi.com/view?r=eyJrIjoiZGJiYjg3OTktNTE2OC00NGY1LTgwYzUtMjg3OGMyODgyNTE3IiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)** · funciona en computador y celular.

**Pregunta de negocio:** ¿qué produce el campo colombiano, dónde y con qué rendimiento? ¿Cómo le va a un departamento frente al promedio del país?

**Datos:** Evaluaciones Agropecuarias Municipales (EVA) de 2019 a 2023, publicadas por la UPRA y el Ministerio de Agricultura. Son 105.575 registros con 162 cultivos, 1.099 municipios y 32 departamentos, que incluyen área sembrada, área cosechada, producción y rendimiento.

## Páginas

| Municipios | Análisis por año |
|---|---|
| ![](../docs/img/04-cosechas-1.png) | ![](../docs/img/04-cosechas-2.png) |

- **Municipios:** se elige un cultivo y se ve, por municipio, la producción, el área cosechada, el rendimiento (t/ha) y su participación en el total del país, con el mapa y el medidor.
- **Análisis por año:** producción por año y rendimiento del departamento elegido frente al promedio nacional. La captura muestra el arroz en el Tolima, que rinde por encima del país todos los años.

## Hallazgos (calculados sobre los datos)

- **Producción:** pasó de 71,4 a 77,4 millones de toneladas entre 2019 y 2023, y el área cosechada de 4,76 a 5,06 millones de hectáreas.
- **La caña pesa mucho:** es el 59 % del total de 2023, con 45,7 millones de toneladas. Por eso el tablero analiza por cultivo y no con el total nacional.
- **Tolima:** aporta el 3,3 % de la producción del país. En arroz rinde **7,3 t/ha**, frente a 5,6 t/ha del promedio nacional (2023).

## Qué hice

**Versión 1 (curso de Power BI, Uniminuto, 2024):**
- Modelo con la base SIPRA.
- Segmentadores de cultivo y municipio, tabla, mapa y medidor.

**Versión 2:**
- **Medidas DAX nuevas:**
  - Rendimiento (t/ha).
  - Producción del año anterior y variación anual.
  - Participación en el total nacional.
  - Rendimiento nacional, calculado ignorando el filtro de departamento y municipio para comparar contra el país.
- **Tabla de municipios:** ahora muestra rendimiento y % del país.
- **Mapa corregido:** algunos municipios aparecían en Europa, porque se buscaban solo por su nombre (por ejemplo, Granada). Ahora se ubican con "municipio, departamento, Colombia".
- **Tarjeta corregida:** mostraba siempre "Antioquia" (el primer departamento en orden alfabético). Ahora muestra el departamento elegido, o cuántos departamentos producen el cultivo.
- **Página nueva "Análisis por año":** conserva el diseño original.

```dax
Rendimiento (t/ha) = DIVIDE(SUM(BaseSIPRA[produccio]), SUM(BaseSIPRA[AreaCosechada]))

Participacion nacional % =
DIVIDE([Produccion (t)],
    CALCULATE([Produccion (t)], REMOVEFILTERS(BaseSIPRA[departamento], BaseSIPRA[municipio],
        BaseSIPRA[codigoDepartamento], BaseSIPRA[codigoMunicipio])))

Produccion anio anterior =
VAR a = MAX(BaseSIPRA[anho])
RETURN CALCULATE([Produccion (t)], REMOVEFILTERS(BaseSIPRA[anho], BaseSIPRA[Periodo]), BaseSIPRA[anho] = a - 1)
```
