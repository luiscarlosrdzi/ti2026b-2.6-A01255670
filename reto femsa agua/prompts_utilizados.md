# Prompts usado durante el Reto FEMSA Agua

Selección representativa de los prompts usados para generar, depurar y documentar el trabajo de este reto con asistencia de IA generativa. No es un log textual completo de la conversación; son los prompts que reflejan las decisiones y correcciones más importantes de cada etapa.

## Elaboración de este anexo

> "ayudame a armar el anexo de prompts, lee toda la conversacion y saca los prompts que use durante el reto"

## Etapa 2 — Exploración y limpieza de datos

> "ayudame a escribir un script en python que lea los dos excel, la bitacora y el export de reporting factory, y los cargue tal cual a tablas crudas en SQL, sin transformar nada todavia"

> "ya con las tablas crudas ayudame a escribir las consultas de exploracion antes de limpiar nada"

> "en los resultados de la consulta hay plantas que no cuadran para nada contra reporting factory, puede ser un tema de unidades?"

> "las reglas de limpieza quiero que queden numeradas y comentadas, la rubrica pide documentar que hace cada una"

> "que pasa cuando falta una lectura, como le hacemos para no inventar el dato" 

## Etapa 3 — Modelo dimensional

> "quiero pasar esto a un modelo en estrella para power bi, ayudame usando la metodologia kimball"

> "las banderas de calidad las quiero meter en una sola tabla en vez de repetirlas en cada fila"

## Etapa 4 — Dashboard en Power BI

> "la tarjeta de desviacion me esta dando un numero que no tiene sentido, revisa la medida"

> "tengo una medida que se queda en loop, ayudame a revisarla"

> "en la grafica hay un pico raro en febrero, de donde puede salir eso"

> "si cargo un mes nuevo tengo que recalcular todo a mano o hay manera de actualizarlo solo"

> "necesito justificar el umbral del semaforo con algo mas, no solo con una opinion"
