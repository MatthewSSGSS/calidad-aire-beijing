# Calidad del aire en Beijing, 2013–2017

¿Cuándo sube la contaminación y qué tiene que ver el clima? Análisis de 35.064 mediciones por hora de la estación Dongsi, hecho en equipo para la Universidad del Norte.

![PM2,5 por mes y por hora](figuras/mes_y_hora.png)

## Resultados

- Diciembre es el mes con más PM2,5 (113 µg/m³) y agosto el más limpio (59).
- El **92 %** de los días superó la guía de la OMS para 24 horas (15 µg/m³).
- Bajó de 93 a 80 en tres años, pero volvió a subir a 88 en el último.
- Con viento fuerte hay casi cuatro veces menos contaminación:

![PM2,5 según el viento](figuras/viento.png)

Es una sola estación y son relaciones, no causas: en invierno coinciden la calefacción, el frío y la falta de viento.

## Contenido

- [`analisis.ipynb`](analisis.ipynb): el análisis paso a paso.
- `app.py`: tablero para explorar las variables, los faltantes y las correlaciones.

```bash
pip install -r requirements.txt
streamlit run app.py
```

**Datos:** [Beijing Multi-Site Air Quality](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data), UCI Machine Learning Repository.

---

*In English: hourly air quality analysis in Beijing (2013–2017). PM2.5 peaks in December and drops almost four times with strong wind.*
