# Deberes del bloque I: familias de producto y su comportamiento (H&M)

En estos deberes vais a juntar lo que hemos visto en las cuatro primeras
clases sobre un caso real: el catálogo de H&M. La pregunta de fondo es la
que se haría un equipo de merchandising: si agrupo los productos por cómo
se describen y, por otro lado, por cómo se venden, ¿salen los mismos
grupos? ¿Y qué decisiones me permite tomar cada agrupación?

Vas a usar, sobre todo:

- de la clase 1, la granularidad, las variables "a fecha de", la calidad
  del dato, las distribuciones asimétricas y la cadena métrica → decisión;
- de la clase 2, el escalado y el logaritmo, K-means, la inercia, el
  silhouette y el perfilado de clusters;
- de la clase 3, el comportamiento en el tiempo (temporada y repetición de
  compra);
- de la clase 4, stopwords, n-gramas, TF-IDF, el idf y la dispersión.

No hay nada supervisado: no tienes que entrenar ningún clasificador.

Calculo que te llevará unas 5 horas. Si ves que pasas de 6, para y entrega
lo que tengas ejecutado: cada parte puntúa por separado, así que lo que esté
hecho cuenta. La entrega es individual.

---

## El caso

Imagina que eres analista en una cadena de moda. La responsable de
merchandising tiene miles de productos y dos formas de ordenarlos:

1. **Por cómo se describen.** Cada producto tiene una ficha en inglés
   (`detail_desc`) de unas 25 palabras. Si agrupas los productos con
   descripciones parecidas, salen familias que no siempre coinciden con
   las categorías oficiales de la tienda.
2. **Por cómo se venden.** Con el historial de compras de cada producto
   (cuánto se vende, cuándo, a quién, por qué canal…) salen perfiles de
   comportamiento: novedades, básicos que se venden todo el año, productos
   que se están dejando de vender…

Te pide que le digas si las dos clasificaciones cuentan lo mismo y qué
decisión puede tomar combinándolas. Como en la vida real las decisiones se
toman sin conocer el futuro, al final comprobarás si la tuya habría
acertado.

---

## Material y cómo empezar

| Fichero | Qué es |
| --- | --- |
| `plantilla_alumno.ipynb` | El notebook que tienes que completar y entregar |
| `productos.parquet` (0,5 MB) | Una fila por producto: nombre, descripción y categorías oficiales |
| `transacciones.parquet` (38 MB) | Una fila por unidad comprada de esos productos |

Pon los tres ficheros en la misma carpeta, sin cambiarles el nombre, y abre
el notebook desde ahí. Usa el mismo entorno de Python que en clase
(`pandas`, `numpy`, `matplotlib`, `scikit-learn` y `pyarrow`); no necesitas
internet. Escribe tu semilla en la primera celda de código (te explico cuál
es más abajo) y ejecuta la Parte 0.

---

## Los datos

Son datos reales y anonimizados que H&M publicó en la competición de Kaggle
*H&M Personalized Fashion Recommendations* (2022), para uso académico y no
comercial. De ahí he sacado una muestra fija de 6 000 productos, todos
comprados por al menos 30 clientes distintos. Tú trabajas con el 80 % de
ellos (4 800 productos), elegidos con tu semilla.

Antes de empezar, ten en cuenta esto:

- Un producto es un `product_code`, que agrupa todas sus variantes de
  color. Todas comparten la misma descripción.
- Cada fila de transacciones es una unidad comprada. Si alguien compra dos
  unidades iguales el mismo día, aparecen dos filas.
- `price` viene normalizado por H&M: no son euros y solo sirve para
  comparar productos entre sí.
- En `sales_channel_id`, el `2` es online y el `1` es tienda física. Fíjate
  en abril de 2020: con las tiendas cerradas, todo se vendió online.
- Las compras van del 2019-08-26 al 2020-09-22, pero tu fecha de
  referencia es el **2020-08-26**: todas las variables se calculan "a fecha
  de" ese día, solo con las compras anteriores. Las cuatro semanas
  siguientes (del 2020-08-26 al 2020-09-22) son el futuro: no se usan para
  construir nada y solo las miras en la Parte 4d.

---

## Reglas

Estas reglas son obligatorias. Casi todas existen para que yo pueda
ejecutar tu notebook y obtener exactamente tus mismas cifras.

1. **Tu semilla** son los 4 últimos dígitos de tu DNI o NIE, sin la letra y
   sin ceros a la izquierda (DNI 12345678Z → `5678`; NIE X1230045T → `45`).
   Si no tienes DNI ni NIE, pregúntame qué número usar. Escríbela en
   `SEMILLA = ...`. Con ella se elige tu muestra y se fijan todos los
   `random_state`, así que tus cifras serán distintas de las de tus
   compañeros y yo podré reproducirlas.
2. **No cambies los nombres de las variables** que ya vienen escritas en las
   celdas de código (`obs`, `tabla`, `familia`, `nombres_familia`, `perfil`,
   `seleccion`…) ni las borres: las corrijo ejecutando tu notebook con tu
   semilla, y la última celda comprueba que estén todas. Puedes añadir todas
   las celdas que quieras.
3. **K-means y silhouette siempre igual:**
   `KMeans(n_clusters=k, n_init=10, random_state=SEMILLA)` en todos los
   K-means (también en el de 2e); en el texto,
   `silhouette_score(..., sample_size=3000, random_state=SEMILLA)`, y en los
   perfiles, `silhouette_score(...)` sin `sample_size`. Para las familias
   elige un K entre 6 y 12, y para los perfiles, entre 3 y 7.
4. **El futuro solo aparece en la Parte 4d.** Ninguna variable de las
   Partes 1 a 3 puede usar compras del 2020-08-26 o posteriores.
5. **Toda cifra que cites tiene que salir de una celda ejecutada** de tu
   notebook. Puedes redondear y escribir con coma decimal. Si citas una
   cifra que has calculado tú (una diferencia, un cociente, "el doble"),
   haz la cuenta en una celda de código para que se vea en una salida. Si
   una cifra no aparece en ninguna salida, el criterio en el que la citas
   no puntúa.
6. **Antes de entregar**, haz *Kernel → Restart & Run All* y comprueba que
   llega hasta la última celda sin errores.
7. **Asistentes de IA:** puedes usarlos para dudas de sintaxis y para
   entender errores, y lo declaras en la celda 5c. Lo que evalúo son tus
   decisiones, cómo lees los productos y cómo razonas con tus cifras. Puedo
   pedirte una defensa oral de 5 minutos sobre una celda o una decisión
   cualquiera.
8. **Entrega** el notebook ejecutado, con el nombre `apellido_nombre.ipynb`
   y sin los ficheros de datos.

---

## Qué tienes que hacer

En el notebook tienes el detalle de cada paso. Aquí va el resumen, con un
tiempo orientativo para cada parte.

**Parte 0 · Preparación (10 min).** Pones tu semilla y ejecutas. El
notebook carga los datos, saca tu muestra e imprime sus tres primeros
`product_code`, que me sirven para comprobar que la semilla es la tuya.

**Parte 1 · Tabla de producto "a fecha de" (70 min).** Pasas de la compra
al producto: una fila por `product_code` con `unidades`, `clientes`,
`recencia_dias`, `antiguedad_dias`, `precio_mediano`, `pct_repite` (% de
clientes que lo compraron en dos o más días distintos) y `pct_online`, más
dos variables que diseñas tú: una de estacionalidad y otra libre. Explicas
la granularidad, compruebas que no usas el futuro y, mirando media frente a
mediana, decides qué variables transformar con logaritmo.

**Parte 2 · Familias por descripción (90 min).** Construyes el TF-IDF de
`detail_desc` decidiendo stopwords, `min_df`, `max_df` y n-gramas, y lees
el idf. Pruebas K-means con varios K entre 6 y 12. El silhouette te va a
salir muy bajo y tendrás que explicar por qué. Después lees los términos y
cinco productos de cada familia y les pones nombre: ¿agrupan por tipo de
prenda o por material, estilo o uso? Por último, las comparas con la
categoría oficial y haces un único cambio de representación, con su antes
y su después.

**Parte 3 · Perfiles por comportamiento (45 min).** Eliges variables,
aplicas el logaritmo y escalas. Pruebas K-means con K de 2 a 10 y eliges un
K entre 3 y 7 combinando la métrica con lo interpretables que salgan los
perfiles. Resumes cada perfil con medianas y le pones un nombre de negocio.

**Parte 4 · Cruzar y comprobar (40 min).** Cruzas familia y perfil: ¿los
productos que se describen parecido se venden parecido? Propones una
decisión de merchandising o de personalización que use las dos
segmentaciones y la escribes como regla en código. Solo después miras las
ventas de las cuatro semanas siguientes y las lees con honestidad, aunque
no te den la razón.

**Parte 5 · Cierre (30 min).** Una tabla métrica técnica → interpretación
→ decisión → limitación → guardrail con tus cifras, y un párrafo final de
150 a 250 palabras, en primera persona, en el que cuentes una decisión que
cambiaste al ver tus resultados, algo que descubriste leyendo productos y
que las métricas no decían, y la parte que más te costó y por qué. Termina
con la declaración de uso de asistentes de IA.

---

## Cómo lo voy a evaluar (10 puntos)

| Parte | Peso |
| --- | --- |
| 1 · Tabla de producto | 2,5 |
| 2 · Familias por descripción | 3,0 |
| 3 · Perfiles por comportamiento | 2,0 |
| 4 · Cruce, decisión y futuro | 1,5 |
| 5 · Cierre y párrafo | 1,0 |

Hay dos tipos de criterios. Unos (3,25 puntos en total) los compruebo
ejecutando tu notebook con tu semilla: que las siete variables fijas de la
Parte 1 estén bien calculadas, que no uses el futuro, que tus barridos de K
se puedan reproducir, que sean correctos tus tablas cruzadas, tu matriz
escalada, tu resumen de perfiles y tus ventas futuras, y que el párrafo
tenga entre 150 y 250 palabras.

Los otros 6,75 puntos los pongo leyendo tus respuestas. Cada celda ✍️ te
dice qué tiene que incluir, y la puntúo así:

- **100 %** si respondes a todo lo que pregunto, con tus cifras;
- **70 %** si respondes a lo esencial pero falta algo;
- **40 %** si la respuesta es genérica, no usa tus cifras o tiene un error
  de concepto;
- **0 %** si no respondes o citas cifras que no salen de tu notebook.

Donde más me voy a fijar es en cómo nombras familias y perfiles (con
productos que hayas leído y con medianas, no a ojo), en cómo explicas el
silhouette bajo del texto, en la comparación con la categoría oficial y el
cambio de 2e, y en la decisión de 4c.

Además, resto puntos en estos casos:

| Situación | Penalización |
| --- | --- |
| El notebook no se ejecuta de principio a fin | −1 |
| La semilla no es la tuya | −1 |
| Falta la declaración de uso de IA | −0,25 |

---

## Errores que veo a menudo

- Usar `<=` en lugar de `<` con `FECHA_REF`: se te cuela el primer día del
  futuro.
- Aplicar el logaritmo a una variable cuya media es menor que la mediana.
  El logaritmo solo ayuda cuando la cola larga está a la derecha.
- Dar el mismo nombre a dos familias o a dos perfiles: en las tablas
  cruzadas se juntan en una sola fila.
- Calcular `pct_repite` contando filas. Comprar varias unidades el mismo
  día no es repetir: lo que hay que contar son días distintos.
- Dejar los porcentajes en escala 0–1 cuando se piden de 0 a 100.
- Olvidar `random_state=SEMILLA` en el silhouette del texto: no podré
  reproducir tus cifras.
- Nombrar las familias solo por sus términos, sin leer los productos. A
  veces un producto que parece fuera de lugar es justo el que te enseña
  qué está agrupando de verdad el cluster.
- Llamar "caro" a un perfil sin comparar su `precio_mediano` con el de los
  demás.
- Cambiar la decisión de 4c después de ver el futuro.
- Copiar una cifra a mano y equivocarte. Cópiala de la salida.
