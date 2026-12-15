# ¿Es viable la botella de 5 L? Encuesta de mercado para Agua Primerísima

[![Resumen ejecutivo](../docs/img/03-encuesta-1.png)](https://app.powerbi.com/view?r=eyJrIjoiOWE4N2ViZmItY2NlMS00NDUzLTlkMzktOGVlZmYyYmYyYTc2IiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)

**[▶ Abrir el tablero en la web](https://app.powerbi.com/view?r=eyJrIjoiOWE4N2ViZmItY2NlMS00NDUzLTlkMzktOGVlZmYyYmYyYTc2IiwidCI6IjdhNzVmMGYxLThlNjAtNDEwZS04ZDBiLTI5M2FjMWU2ZDk5MiIsImMiOjR9)** · funciona en computador y celular.

**Pregunta de negocio:** Agua Primerísima, una purificadora de Ibagué, evaluaba lanzar una botella de 5 litros. ¿La quiere la gente, a qué precio y dónde la compraría?

**Datos:** encuesta propia en Google Forms con 99 respuestas válidas en Ibagué (septiembre de 2024). Tiene 15 preguntas sobre perfil, hábitos de compra e intención frente al producto. No se pidió información personal identificable, y este repositorio solo publica resultados agregados, no las respuestas individuales.

## Hallazgos

- **Hay demanda:** al 70,7 % le parece conveniente una botella de 5 litros.
- **Precio:** el 64,6 % pagaría entre $3.500 y $5.000; el 20,2 % pagaría más de $5.000.
- **Canal:** el 65,7 % compra agua embotellada en tiendas de barrio.
- **Ambiente:** al 96 % le preocupa "mucho" o "algo" el impacto ambiental de las botellas plásticas.
- **Marca:** Cristal domina con el 62,6 %. Agua Primerísima es la marca que más compra el 8,1 % de los encuestados.
- **Uso:** la botella se compraría sobre todo para el consumo diario del hogar y para tener reserva en casa.
- **Indecisión por género:** las mujeres muestran más dudas ("No estoy seguro/a") que los hombres.

## Recomendación

1. Lanzar primero en tiendas de barrio.
2. Ubicar el precio entre $3.500 y $5.000.
3. Comunicar un envase reciclable o retornable y el ahorro frente a las botellas pequeñas.
4. Hacer campañas con usos concretos (hogar y reserva) para convencer al segmento indeciso.

## Páginas

| Resumen | Producto 5 L | Motivación por género | Marca e ingreso | Hábitos de compra |
|---|---|---|---|---|
| ![](../docs/img/03-encuesta-1.png) | ![](../docs/img/03-encuesta-2.png) | ![](../docs/img/03-encuesta-3.png) | ![](../docs/img/03-encuesta-4.png) | ![](../docs/img/03-encuesta-5.png) |

## Qué hice

**Versión 1** (curso *Gerencia de mercadeo*, 2024):
- Diseño del cuestionario con consentimiento informado.
- Aplicación en Google Forms.
- Tablero en Power BI conectado a las respuestas.

**Versión 2:**
- **Página de resumen ejecutivo:** seis indicadores clave y las conclusiones, para leer en 30 segundos.
- **Medidas DAX:**
  - Porcentajes sobre el total de encuestados: conveniencia, precio aceptado, canal, preocupación ambiental y marca.
  - La marca Primerísima se detecta con `CONTAINSSTRING`, porque la gente la escribió a mano de varias formas.
- **Visuales más claros:**
  - Las situaciones de compra pasaron de un gráfico de área a barras, porque son categorías y no una tendencia.
  - Títulos en forma de pregunta, en lugar de los automáticos ("%TG Total Personas por…").
  - Etiquetas corregidas en las tarjetas de género.

```dax
% Le parece conveniente =
DIVIDE (
    CALCULATE ( [Encuestados], 'Respuestas de formulario 1'[¿Te parece conveniente una botella de agua de 5 litros?] = "Sí" ),
    [Encuestados]
)

% Compra Primerisima =
DIVIDE (
    CALCULATE ( [Encuestados],
        FILTER ( VALUES ( 'Respuestas de formulario 1'[¿Cuál es la marca de agua embotellada que compras con mayor frecuencia?] ),
                 CONTAINSSTRING ( 'Respuestas de formulario 1'[¿Cuál es la marca de agua embotellada que compras con mayor frecuencia?], "rimer" ) ) ),
    [Encuestados]
)
```
