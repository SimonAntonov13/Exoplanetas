# Disposición de objetos de interés Kepler

**Ejercicio:** distinguir `CANDIDATE` de `FALSE POSITIVE`. El CSV entregado
contiene **7.651 filas**, incluidas **1.884 `CONFIRMED`** que el alumnado debe
decidir cómo tratar. Para la tarea binaria quedan **5.767 filas**. La
separación externa mantiene juntas las observaciones de una misma estrella
(`kepid`) y conserva aproximadamente la proporción de las tres etiquetas.
`CANDIDATE` ha superado las pruebas de falsos positivos realizadas, pero no
es un planeta confirmado; `FALSE POSITIVE` ha fallado al menos una. Las
definiciones y unidades proceden de la [documentación del NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/docs/API_kepcandidate_columns.html).


## Columnas del CSV

| Columna | Descripción |
| --- | --- |
| `kepid` | Identificador de la estrella en el Kepler Input Catalog. |
| `kepoi_name` | Identificador del objeto de interés Kepler (KOI). |
| `koi_disposition` | Etiqueta del archivo: `CANDIDATE`, `FALSE POSITIVE` o `CONFIRMED`. |
| `koi_period` | Periodo orbital estimado, en días. |
| `koi_period_err1` | Incertidumbre superior del periodo, en días. |
| `koi_period_err2` | Incertidumbre inferior del periodo, en días. |
| `koi_time0bk` | Época de referencia del tránsito, en días julianos Kepler (BKJD). |
| `koi_time0bk_err1` | Incertidumbre superior de la época del tránsito, en días. |
| `koi_time0bk_err2` | Incertidumbre inferior de la época del tránsito, en días. |
| `koi_impact` | Parámetro de impacto del tránsito: distancia proyectada al centro estelar en radios estelares. |
| `koi_impact_err1` | Incertidumbre superior del parámetro de impacto. |
| `koi_impact_err2` | Incertidumbre inferior del parámetro de impacto. |
| `koi_duration` | Duración estimada del tránsito, en horas. |
| `koi_duration_err1` | Incertidumbre superior de la duración, en horas. |
| `koi_duration_err2` | Incertidumbre inferior de la duración, en horas. |
| `koi_depth` | Profundidad del tránsito: pérdida relativa de brillo, en partes por millón. |
| `koi_depth_err1` | Incertidumbre superior de la profundidad, en partes por millón. |
| `koi_depth_err2` | Incertidumbre inferior de la profundidad, en partes por millón. |
| `koi_prad` | Radio planetario estimado por el modelo, en radios terrestres. |
| `koi_prad_err1` | Incertidumbre superior del radio estimado, en radios terrestres. |
| `koi_prad_err2` | Incertidumbre inferior del radio estimado, en radios terrestres. |
| `koi_teq` | Temperatura de equilibrio estimada bajo supuestos físicos, en kelvin. |
| `koi_teq_err1` | Campo de incertidumbre superior de la temperatura de equilibrio, en kelvin. |
| `koi_teq_err2` | Campo de incertidumbre inferior de la temperatura de equilibrio, en kelvin. |
| `koi_insol` | Flujo de radiación recibido, relativo al que recibe la Tierra. |
| `koi_insol_err1` | Incertidumbre superior del flujo de radiación, en unidades terrestres. |
| `koi_insol_err2` | Incertidumbre inferior del flujo de radiación, en unidades terrestres. |
| `koi_model_snr` | Relación señal/ruido del tránsito ajustado. |
| `koi_tce_plnt_num` | Número de la señal TCE asociada al objeto en el procesamiento. |
| `koi_tce_delivname` | Nombre de la entrega de datos TCE asociada al objeto. |
| `koi_steff` | Temperatura efectiva de la estrella, en kelvin. |
| `koi_steff_err1` | Incertidumbre superior de la temperatura estelar, en kelvin. |
| `koi_steff_err2` | Incertidumbre inferior de la temperatura estelar, en kelvin. |
| `koi_slogg` | Gravedad superficial estelar en escala logarítmica. |
| `koi_slogg_err1` | Incertidumbre superior de la gravedad superficial logarítmica. |
| `koi_slogg_err2` | Incertidumbre inferior de la gravedad superficial logarítmica. |
| `koi_srad` | Radio de la estrella, en radios solares. |
| `koi_srad_err1` | Incertidumbre superior del radio estelar, en radios solares. |
| `koi_srad_err2` | Incertidumbre inferior del radio estelar, en radios solares. |
| `ra` | Ascensión recta de la estrella, en grados. |
| `dec` | Declinación de la estrella, en grados. |
| `koi_kepmag` | Brillo aparente de la estrella en la banda Kepler, en magnitudes. |

