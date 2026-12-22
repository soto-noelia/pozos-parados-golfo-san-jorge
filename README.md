<img src="banner-pozos.svg" alt="Pozos que se paran en Golfo San Jorge" width="100%">

![Power BI](https://img.shields.io/badge/Power%20BI-dashboard-2F4F46) ![Python](https://img.shields.io/badge/Python-pandas-2F4F46) ![Orange](https://img.shields.io/badge/Orange-modelo-2F4F46) ![estado](https://img.shields.io/badge/estado-terminado-4B5563) [![portfolio](https://img.shields.io/badge/ver%20en%20el-portfolio-8FA89B)](LINK_DE_TU_PORTFOLIO)

Análisis con datos públicos de la Secretaría de Energía: en qué se diferencian los pozos de petróleo que se paran de los que siguen produciendo en Golfo San Jorge, y cuáles vuelven a producir.

![Dashboard](dashboard.png)
# Pozos que se paran en Golfo San Jorge (2025)

Análisis en Power BI con datos públicos de la Secretaría de Energía de Argentina.


## El problema

Viví muchos años en el sur y siempre me llamó la atención la cantidad de pozos parados. Con los datos de la Secretaría de Energía de 2025 vi que el país terminó el año produciendo más petróleo con menos pozos, pero esa suba está en la Cuenca Neuquina: es la única donde la producción sube. En Golfo San Jorge bajaron la producción y la cantidad de pozos que sacan petróleo. Además, muchos pozos se paran durante el año: algunos vuelven a producir y otros no.

Las empresas que operan en la cuenca tienen que decidir todo el tiempo qué pozos siguen, cuáles reparan y cuáles dejan de operar. Saber en qué se diferencian los pozos que se paran de los que siguen produciendo puede ayudar a detectar a tiempo cuáles muestran señales parecidas y a ordenar a qué pozos conviene mirar primero.

## La pregunta

**En Golfo San Jorge, ¿en qué se diferencian los pozos que se pararon en 2025 de los que siguieron produciendo?**

## Hallazgos

- **Producían menos.** El pozo típico con parada real sacaba 20,7 m³ de petróleo por mes, contra 44,9 m³ del que siguió produciendo.
- **Sacaban más agua.** El pozo típico con parada real sacaba 24,2 m³ de agua por cada m³ de petróleo, contra 11,7 del que siguió produciendo.
- **Cuanto más larga la parada, más marcada la diferencia.** Los pozos con paradas cortas quedan en el medio, tanto en agua (17,5) como en petróleo (38,1).
- **Pesan poco en la producción.** Los pozos con parada real son el 8,3% de los pozos comparados, pero aportaron el 2,3% del petróleo.
- **Muchas paradas no son definitivas.** El 39,5% de los pozos con parada real volvió a producir antes de fin de año, y casi ninguno pasó a abandono dentro de 2025.
- **El tipo de recurso no diferencia nada:** en esta cuenca casi todos los pozos de petróleo son convencionales.

Todo esto son **asociaciones, no causas**: los datos no dicen por qué se para un pozo.

## Datos

- **Fuente:** Secretaría de Energía, *Producción de petróleo y gas por pozo (Capítulo IV)*, archivo 2025. [datos.gob.ar](https://datos.gob.ar/dataset/energia-produccion-petroleo-gas-por-pozo-capitulo-iv). Licencia Creative Commons Atribución.
- 991.936 filas (una por pozo y mes), 83.172 pozos, 12 meses.
- El CSV original pesa unos 290 MB y no está en este repositorio: se descarga desde el enlace.
- Antes de analizar, comparé los totales de Power BI con los calculados por otro camino (Python/pandas): filas, pozos y sumas de petróleo, gas y agua coinciden.

## Cómo lo hice

1. **Control:** carga del CSV en Power Query, tipos de dato puestos a mano y verificación de totales.
2. **Exploración:** producción por mes, estados de los pozos, conteos de pozos y producción por cuenca.
3. **Definiciones:** qué es un pozo de petróleo, qué es "se paró" y cuánto tiene que durar una parada para ser "real".
4. **Análisis:** comparación entre grupos con medidas y columnas en DAX.
5. **Revisión:** busqué el mejor argumento en contra de cada hallazgo y chequeé el más expuesto.

## Decisiones de análisis

- **Solo Golfo San Jorge y solo pozos de petróleo.** El total del país mezcla dos historias opuestas: la Neuquina crece y las otras cuencas bajan. Quedan afuera inyectores, sumideros y pozos de gas.
- **Pozo de petróleo = figuró como "Petrolífero" al menos un mes de 2025.** En diciembre unos 5.000 pozos de la cuenca pasaron a figurar como petrolíferos (un cambio de clasificación, no pozos nuevos). Si filtraba mes por mes, esos pozos "aparecían" en diciembre.
- **Grupos de estados:**
  - Produciendo: Extracción Efectiva.
  - Parado: Parado Transitoriamente, Parado Alta Relación Agua/Petróleo, Parado Alta Relación Gas/Petróleo, En Reparación, En Espera de Reparación.
  - Camino al cierre: A Abandonar, Abandono Temporario.
  - Cerrado: Abandonado.
  - En Estudio, En Reserva y Otras Situaciones quedan afuera del grupo parado porque no se sabe si el pozo está parado por un problema o por una decisión de planificación.
- **Un pozo abandonado no es un pozo parado:** uno parado puede volver a producir, uno abandonado no.
- **"Se paró en 2025":** estaba en extracción efectiva y en algún mes posterior pasó a parado. Los que ya estaban parados en enero no entran.
- **Parada real = 3 meses o más parado.** Elegí el corte mirando cuánto duran las paradas: la mayoría dura 1 o 2 meses y la caída se aplana después de 3 o 4. Elegí 3 y no 4 porque con 4 quedaban afuera todas las paradas que empezaron desde septiembre (el año termina antes).
- **"Siguió produciendo" = sacó petróleo los 12 meses.**
- **Comparo el pozo típico (mediana), no el total del grupo.** El total lo dominan los pozos grandes, y el promedio lo distorsionan los pozos que sacan casi nada de petróleo.
- **Los porcentajes de pozos y producción se calculan sobre los tres grupos comparados**, no sobre todos los pozos de la cuenca.
- **Comparación entre meses:** uso la producción total y verifico cada caída con la producción por día, porque los meses no tienen la misma cantidad de días.
- **Valores negativos:** hay 5 registros con producción de petróleo negativa. Los dejé porque suman menos de 0,2 m³ sobre 46,6 millones.
- **Valores vacíos:** no completé ni borré valores vacíos porque no afectan el análisis: los estados vacíos (22 filas) quedan fuera de los grupos comparados y las columnas con muchos vacíos (subtipo de recurso, clasificación) no las usé. Hay 2 valores negativos de agua que no revisé; con medianas por pozo no cambian el resultado.
- **Chequeo de la definición:** como el grupo "parado" incluye el estado "Parado Alta Relación Agua/Petróleo", revisé si eso explicaba la diferencia de agua. Solo 16 de los 1.056 pozos con parada real pasaron por ese estado, y sin ellos la diferencia se mantiene (24,2 contra 11,7).

## Limitaciones

- Muestra asociaciones, no causas. La base casi nunca dice por qué se paró un pozo.
- Un solo año y una sola cuenca. Con un solo año no se sabe cuánto varía normalmente la producción.
- Las paradas de fin de año no muestran cuánto duran: la barra de 1 mes del gráfico de duración incluye paradas de noviembre y diciembre.
- Cuento los meses parado en total, no seguidos: un pozo con dos paradas de 2 meses cuenta como 4.
- No hay costos ni precios: no se puede decir qué pozos conviene reparar o abandonar.
- No hay datos de la edad del pozo, que probablemente explique parte de las diferencias.
- El agua por m³ de petróleo sube cuando baja el petróleo, así que los hallazgos de agua y producción pueden estar ligados.
- Los estados los declara cada empresa, y no encontré definiciones oficiales de cada uno.
- Si en el tablero se filtra un yacimiento con pocos pozos, las medianas se calculan con pocos datos.
- En julio de 2025 hay unos 620 pozos informados menos en todo el país y en agosto vuelven a aparecer; no revisé si pasa lo mismo en la cuenca ni lo corregí.

## Parte 2: ¿qué pozos parados vuelven a producir?

**Pregunta:** de los pozos con parada real que seguían parados en diciembre de 2025, ¿qué diferencia a los que volvieron a producir en 2026 de los que no?

**Cómo lo hice:** en Python (pandas) repetí los grupos de la parte 1 (los números coinciden con Power BI) y armé una tabla con una fila por pozo y sus características de 2025. Con los datos de 2026 (enero a octubre) marqué si cada pozo volvió a producir. Después comparé modelos en Orange con validación cruzada (10 partes).

**Resultados:**
- **Casi la mitad volvió.** De 559 pozos parados 3 meses o más que seguían parados en diciembre, 243 (43,5%) volvieron a producir en 2026.
- **Un modelo le gana a la regla simple.** "El que está parado sigue parado" acierta el 56,5%. Una regresión logística, sin usar la empresa, acierta el 67,8% (AUC 0,75).
- **La empresa aporta poco.** Con la empresa como variable, el acierto sube a 70,5%. Elegí el modelo sin empresa para que no dependa de la política de cada operadora: si un área cambia de manos, un modelo basado en la empresa deja de servir.
- **Qué pozos vuelven** (árbol de decisión, para explicar):
  - Los que produjeron más de 4 meses en 2025, estaban parados transitoriamente, producían más de unos 40 m³ por mes y sacaban poca agua: volvió el 95% (38 de 40).
  - Los que estaban en espera de reparación, en reparación o parados por alta relación agua/petróleo: no volvió casi ninguno (45 de 46).
- **"En espera de reparación" casi nunca vuelve** (1 de 30). Los datos no dicen por qué.
- **El agua sola casi no predice si un pozo vuelve**, pero combinada con la producción sí importa.

**Limitaciones de esta parte:**
- 559 pozos son pocos: las diferencias chicas entre modelos pueden ser casualidad, y la regla del 95% sale de 40 pozos.
- Es una sola camada de pozos (parados en 2025). No pude probar el modelo con otra camada (por ejemplo, entrenar con 2024 y probar con 2025).
- 2026 llega hasta octubre: un pozo que volvió en noviembre o diciembre cuenta como "no volvió".
- El estado de cada pozo lo declara la empresa.

## Cómo usé IA

Usé Claude como revisor: le pedía que buscara errores, que verificara mis números por otro camino y que me diera el mejor argumento en contra de cada conclusión.

## Herramientas

Power BI (Power Query y DAX), Python (pandas) y Orange.

## Próximos pasos

- Sumar la edad del pozo (padrón con fecha de primera producción).
- Reproducir el modelo en Python con scikit-learn.
