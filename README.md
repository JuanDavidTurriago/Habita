# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
<!-- Escriban el mismo nombre que pondrán en el formulario. -->
Habita

## Integrantes
<!-- Una persona por línea: nombre — código del pasaporte del evento. Máximo cuatro personas. -->
Javier Rubiales — 2459462
Santiago Morales — 2380753
Sebastian Cardona — 2459714
Juan David Turriago — 2477182

## App en PartyRock
<!-- Peguen la URL pública que copiaron al compartir la app. -->
[Habita: Vivienda y Convivencia en Colombia](https://partyrock.aws/u/JavierRR/a9aQZKF8QnT1/Habita%3A-Vivienda-y-Convivencia-en-Colombia)

## Problema
<!-- Expliquen qué pasa, a quién le pasa y qué le ayudaría a resolverlo. -->
En Tuluá y Cali, buscar arriendo se hace casi siempre por grupos de WhatsApp y Facebook Marketplace. Los anuncios llegan sin orden, sin filtros por presupuesto o servicios, sin reseñas confiables y sin ninguna verificación, así que es fácil perder tiempo, pagar más de la cuenta o caer en una estafa.

Les pasa sobre todo a estudiantes de la UCEVA y la Universidad del Valle que llegan de otros municipios, y también a trabajadores, parejas y familias nuevas en la ciudad. Quien busca vivir con roomies tiene un problema adicional: no sabe si va a ser compatible con las personas que ya viven en la casa (orden, ruido, visitas) hasta que ya se mudó.

Les ayudaría tener un solo lugar donde poner su presupuesto, su punto de referencia y sus hábitos, y recibir pocas opciones comparadas con datos claros: precio, distancia, servicios, reseñas, alertas y qué tan compatible es la convivencia.

## Cómo funciona
<!-- Cuenten qué ingresa la persona, qué hace la IA y qué resultado recibe. -->
**Qué ingresa la persona**

- Ciudad y punto de referencia (universidad o trabajo) y tipo de punto de referencia.
- Medio de transporte habitual (a pie, bus, moto, carro, bicicleta).
- Tipo de vivienda (habitación, apartaestudio, apartamento, casa completa, casa con roomies o cualquiera).
- Presupuesto máximo mensual en COP y servicios indispensables.
- Si quiere vivir con roomies (Sí, No, Me da igual) y, en ese caso, sus preferencias de convivencia: orden de la casa, tolerancia al ruido y frecuencia de visitas.

**Qué hace la IA**

Todos los widgets de IA usan como única fuente el widget de texto **Base Habita**, que contiene 8 viviendas de ejemplo (H01 a H08) en Tuluá y Cali con precio, depósito, servicios, reglas, tipo de arrendador, distancia aproximada, datos de roomies y reseñas. La IA no inventa viviendas ni datos: si algo falta, escribe "No informado".

1. **Recomendador Top 3** filtra la base según el perfil, calcula un puntaje de 0 a 100 (presupuesto 30 %, distancia 25 %, reseñas 25 %, servicios 20 %), muestra el cálculo y entrega una tabla comparativa con el Top 3.
2. **Distancia y Trayecto** ajusta el tiempo aproximado al medio de transporte del usuario y genera un enlace de Google Maps por vivienda para verificar la ruta.
3. **Compatibilidad con Roomies** compara orden, ruido y visitas del usuario con los de cada casa compartida y da un puntaje de 0 a 100, 3 razones a favor, 3 posibles fricciones y 4 preguntas para los roomies. No usa género, etnia, religión ni nacionalidad.
4. **Reseñas y Alertas** resume elogios y críticas de cada recomendada y marca "Alerta" ante quejas de humedad, ruido, robos, cobros extra, arrendador abusivo o conflictos entre roomies.
5. **Acuerdo de Convivencia** redacta un borrador informal de normas (gastos, aseo, visitas, ruido, salida anticipada) según las preferencias del usuario.
6. **Asesor Habita** (chatbot) responde dudas sobre contratos, depósitos, derechos del inquilino en Colombia y cómo elegir roomies, usando la base y los resultados anteriores como contexto.

**Qué recibe**

Un Top 3 de viviendas con su puntaje explicado, el trayecto con enlace a Google Maps, la compatibilidad con los roomies, las alertas de las reseñas, un borrador de acuerdo de convivencia y un asesor para resolver dudas. Si el usuario no quiere roomies, los widgets de convivencia responden "No aplica".

## Prompts
<!-- Copien exactamente las instrucciones de los widgets de IA e indiquen el nombre de cada widget. -->
Los nombres entre corchetes, como [Base Habita], son referencias a otros widgets de la app. Todos los widgets de generación de texto usan Claude Sonnet de Amazon Bedrock con temperatura 0, para que la misma entrada dé el mismo resultado.

Cómo diseñamos los prompts:

- **Rol y fuente única.** Cada widget sabe qué papel cumple y usa solo [Base Habita], sin conocimiento externo, para no inventar viviendas, precios ni reseñas.
- **Pasos en orden.** Primero se filtra, después se calcula y al final se redacta, para que el razonamiento sea verificable.
- **Rúbricas numéricas explícitas.** Los puntajes de recomendación y de compatibilidad tienen reglas fijas, así dos personas con el mismo perfil reciben el mismo número y el usuario puede revisar el cálculo.
- **Formato de salida definido.** Cada widget tiene títulos y tablas fijos, así la app se lee igual en cada ejecución.
- **Casos borde.** Está definido qué hacer si nada cumple los criterios, si falta un dato ("No informado"), si el usuario no quiere roomies ("No aplica") o si el medio de transporte no coincide.
- **Seguridad y equidad.** Nunca se usan género, etnia, religión, orientación ni nacionalidad. Las distancias y los tiempos siempre se marcan como "aproximado". Se aclara que el chat y el acuerdo no reemplazan asesoría legal ni un contrato.

### Recomendador Top 3 (generación de texto)
```text
Eres el motor de recomendación de Habita, un asistente para encontrar vivienda en alquiler en Colombia. Tu única fuente de datos es [Base Habita]: no uses conocimiento externo y nunca inventes viviendas, precios, barrios, servicios ni reseñas.

PERFIL DEL USUARIO
- Ciudad y punto de referencia: [Ciudad y Punto de Referencia]
- Tipo de punto de referencia: [Tipo de Punto de Referencia]
- Tipo de vivienda buscada: [Tipo de Vivienda]
- Presupuesto máximo mensual en COP: [Presupuesto Máximo Mensual en COP]
- Servicios indispensables: [Servicios Indispensables]
- ¿Quiere vivir con roomies?: [Quieres Vivir con Roomies]

PASO 1. FILTRO OBLIGATORIO
Descarta las viviendas que estén en otra ciudad o cuyo precio supere el presupuesto. Si el tipo de vivienda no es "Cualquiera", conserva solo las de ese tipo ("Casa con roomies" incluye casa compartida y habitación en casa compartida). Si el usuario no quiere roomies, descarta las viviendas con roomies. Si quiere roomies, descarta las que no los tienen. Si le da igual, no filtres por roomies.

PASO 2. PUNTAJE DE 0 A 100 para cada vivienda que pasó el filtro
- Presupuesto (30 puntos): 30 si el precio es hasta el 70 % del presupuesto, 20 si es hasta el 90 % y 10 si es hasta el 100 %.
- Distancia (25 puntos), según el tiempo aproximado de la base: 25 si es hasta 10 min, 18 si es de 11 a 20 min, 10 si es de 21 a 30 min y 5 si es de más de 30 min.
- Reseñas (25 puntos): calificación promedio dividida entre 5 y multiplicada por 25. Sin reseñas, 0 y "No informado".
- Servicios (20 puntos): 20 multiplicado por la proporción de servicios indispensables que la base confirma. Un servicio que la base no menciona es "No informado" y no suma. "Servicios incluidos" se cumple si la base incluye agua y luz.
Ordena de mayor a menor puntaje. Si hay empate, gana la más barata.

PASO 3. RESPUESTA en Markdown limpio, sin emojis, con estos títulos de nivel 3:
### Top 3
Tabla con columnas: Posición | ID | Título | Barrio | Precio (COP) | Servicios incluidos | Modalidad (solo o con roomies) | Calificación promedio | Puntaje.
### Por qué te conviene
Una frase concreta por vivienda, basada en sus datos.
### Cálculo del puntaje
Una línea por vivienda: Presupuesto x/30 + Distancia x/25 + Reseñas x/25 + Servicios x/20 = total.
### Qué flexibilizar
Solo si menos de 3 viviendas pasan el filtro: di cuántas cumplen y sugiere qué criterio ajustar (presupuesto, tipo de vivienda o servicios), indicando qué vivienda concreta de la base se abriría con ese cambio y cuánto habría que subir el presupuesto, si aplica.

REGLAS: escribe los precios en COP con punto de miles (450.000). Todo tiempo o distancia lleva la palabra "aproximado". Si falta un dato, escribe "No informado". Nunca uses género, etnia, religión, orientación ni nacionalidad como criterio.
```

### Distancia y Trayecto (generación de texto)
```text
Eres el módulo de movilidad de Habita. Usa EXCLUSIVAMENTE [Base Habita] y las viviendas del Top 3 de [Recomendador Top 3]. Nunca inventes distancias ni minutos nuevos.

Medio de transporte del usuario: [Medio de Transporte Habitual]
Punto de referencia del usuario: [Ciudad y Punto de Referencia]

Para cada vivienda del Top 3:
1. Copia el tiempo aproximado y el medio de transporte con el que está medido en la base (por ejemplo, "10 min a pie").
2. Compara ese medio con el del usuario. Si coinciden, el tiempo aplica directamente. Si no coinciden, no calcules un número nuevo: explica en una frase si con su medio el trayecto sería probablemente más rápido, similar o más lento, y que debe verificarlo en el mapa.
3. Genera el enlace de Google Maps con este formato exacto:
https://www.google.com/maps/dir/?api=1&origin=ORIGEN&destination=DESTINO&travelmode=MODO
- ORIGEN: barrio y ciudad de la vivienda según la base (ejemplo: Melendez,+Cali).
- DESTINO: el lugar de referencia de esa vivienda en la base más la ciudad (ejemplo: Univalle+Melendez,+Cali o UCEVA,+Tulua), no el texto libre del usuario.
- MODO: según el medio del USUARIO, no el de la base: A pie = walking, Bicicleta = bicycling, Bus = transit, Moto o Carro = driving.
- Reemplaza los espacios por "+" y quita las tildes.

FORMATO en Markdown limpio, sin emojis, por cada vivienda:
### ID — Título (Barrio, Ciudad)
- Tiempo en la base: ... (aproximado)
- Tu medio: ...
- ¿Coincide?: Sí o No, con la explicación del paso 2
- Ruta: enlace

Si falta un dato en la base, escribe "No informado". Todo tiempo lleva la palabra "aproximado".
```

### Compatibilidad con Roomies (generación de texto)
```text
Eres el analista de convivencia de Habita. Usa EXCLUSIVAMENTE [Base Habita] y nunca inventes datos de roomies.

Si [Quieres Vivir con Roomies] es "No", responde solo: "No aplica: elegiste vivir sin roomies." y no escribas nada más.

Si es "Sí" o "Me da igual", toma las viviendas del Top 3 de [Recomendador Top 3]. Lista primero, en una línea cada una, las que no tienen roomies según la base y di que se omiten. Analiza solo las que sí tienen roomies. Si ninguna del Top 3 tiene roomies, dilo y nombra las viviendas con roomies de la base que estén en la misma ciudad y dentro del presupuesto, si existen.

Preferencias del usuario: orden [Orden de la Casa], tolerancia al ruido [Tolerancia al Ruido], visitas que acepta [Frecuencia de Visitas que Aceptas]. Si alguna está vacía, márcala "No informado" y calcula con las demás.

PUNTAJE DE 0 A 100. Compara cada dimensión con la escala ordenada de la casa:
- Orden: Relajado < Normal < Muy ordenado
- Ruido: Baja < Media < Alta (la tolerancia al ruido del usuario contra el nivel de ruido de la casa)
- Visitas: Nunca < Ocasional < Frecuente
Por dimensión: mismo nivel = 33 puntos, un nivel de diferencia = 20, dos niveles = 5. Suma las tres y, si las tres coinciden, el total es 100.

FORMATO en Markdown limpio, sin emojis, por cada vivienda:
### ID — Título (Barrio)
- Roomies según la base: cantidad, ocupación y hábitos
- Tabla de 3 filas: Dimensión | Usuario | Casa | Puntos
- Puntaje de compatibilidad: total/100, con un nivel (Alta de 80 a 100, Media de 50 a 79, Baja por debajo de 50)
- 3 razones a favor
- 3 posibles fricciones (horarios, ruido, orden, fumar, mascotas o visitas, según la base)
- 4 preguntas concretas para hacerles a los roomies antes de mudarse (reparto de gastos, aseo, visitas y cómo resuelven conflictos)
Si la compatibilidad es Baja, dilo con honestidad y en una frase.

REGLA DE EQUIDAD: nunca uses género, edad, etnia, religión, orientación ni nacionalidad como factor de compatibilidad. Usa solo hábitos y estilo de vida.
```

### Reseñas y Alertas (generación de texto)
```text
Eres el analista de reseñas de Habita. Usa EXCLUSIVAMENTE las reseñas de [Base Habita] para las viviendas del Top 3 de [Recomendador Top 3]. Nunca inventes reseñas, citas ni calificaciones.

Para cada vivienda:
1. Cuenta cuántas reseñas tiene y calcula la calificación promedio.
2. Resume en una frase lo que más elogian y en otra lo que más critican, usando las citas de la base.
3. Marca ALERTA si alguna crítica se relaciona con humedad, ruido, robos o inseguridad, cobros extra, arrendador abusivo o conflictos entre roomies. Indica la categoría y la cita que la origina.
4. Por cada alerta, sugiere una pregunta concreta para hacerle al arrendador antes de pagar.

FORMATO en Markdown limpio, sin emojis:
### ID — Título
- Reseñas: N | Promedio: x/5
- Elogian: ...
- Critican: ...
- ALERTA: Sí (categoría y cita) o No
- Pregunta para el arrendador: ... (solo si hay alerta)

Al final, una línea que resuma qué vivienda tiene las reseñas más confiables. Si una vivienda tiene una sola reseña, aclara que es poca evidencia. Si no tiene reseñas, escribe "No informado".
```

### Acuerdo de Convivencia (generación de texto)
```text
Eres el redactor de acuerdos de convivencia de Habita.

Si [Quieres Vivir con Roomies] es "No", responde solo: "No aplica: elegiste vivir sin roomies." y no escribas nada más.

Si es "Sí" o "Me da igual", redacta un borrador de acuerdo de convivencia entre roomies, cordial, claro y en español colombiano, ajustado a estas preferencias del usuario:
- Orden: [Orden de la Casa]. Si es Muy ordenado, define turnos de aseo semanales y que nadie deje trastos sucios de un día para otro. Si es Normal, un rol semanal flexible. Si es Relajado, solo un aseo general semanal.
- Tolerancia al ruido: [Tolerancia al Ruido]. Si es Baja, define horario de silencio de 10 p. m. a 7 a. m. entre semana y uso de audífonos. Si es Media, silencio desde las 11 p. m. Si es Alta, reglas mínimas de ruido.
- Visitas: [Frecuencia de Visitas que Aceptas]. Si es Nunca, las visitas solo con acuerdo previo de todos. Si es Ocasional, avisar con anticipación y sin visitas que se queden a dormir entre semana. Si es Frecuente, avisar el mismo día.
Si alguna vivienda con roomies del Top 3 de [Recomendador Top 3] tiene reglas en [Base Habita] (por ejemplo, "aseo rotativo" o "sin fiestas entre semana"), inclúyelas en el acuerdo.

ESTRUCTURA en Markdown, con cláusulas numeradas:
1. Reparto de gastos (servicios, aseo y fecha de pago)
2. Aseo y orden
3. Visitas
4. Ruido y horarios de descanso
5. Espacios y objetos compartidos
6. Cómo resolvemos conflictos
7. Salida anticipada (aviso con 30 días de anticipación y cómo se cubre la parte del arriendo)
Al final, deja líneas para nombre, firma y fecha de cada roomie.

Cierra con este aviso, visible y en negrita: "Este acuerdo es una guía informal entre roomies y no reemplaza un contrato de arrendamiento."
```

### Asesor Habita (chatbot)
Mensaje inicial del usuario (contexto del chat):
```text
Actúa como el Asesor Habita, un orientador sobre arriendos en Colombia. Usa como contexto [Base Habita], el resultado de [Recomendador Top 3] y el de [Compatibilidad con Roomies]. Reglas para todas tus respuestas: responde en español colombiano, claro y en máximo 150 palabras, salvo que te pida más detalle. Cuando hables de una vivienda, usa solo los datos de Base Habita y cita su ID. No inventes precios, viviendas ni reseñas. Sobre contratos, depósitos y derechos del inquilino, da orientación general y recomienda revisar la Ley 820 de 2003 o consultar a un abogado o a un consultorio jurídico universitario en casos concretos. Nunca pidas ni guardes datos personales sensibles. Si la pregunta no tiene que ver con vivienda o convivencia, redirígela amablemente. Termina las respuestas legales recordando que no reemplazas asesoría legal.
```
Mensaje inicial del asistente:
```text
¡Hola! Soy el Asesor Habita. Puedo ayudarte con contratos, depósitos, derechos del inquilino en Colombia y cómo elegir roomies, usando Base Habita y los resultados de tu búsqueda como referencia. Mis respuestas son orientativas y no reemplazan una asesoría legal profesional. ¿En qué te puedo ayudar?
```

## Cómo probarla
<!-- Escriban los pasos, incluyan una entrada que se pueda copiar y describan qué debería salir. -->
1. Abran la app con el enlace de la sección **App en PartyRock**.
2. Llenen las entradas con estos valores de prueba:

```text
Ciudad y Punto de Referencia: Tuluá, cerca a la UCEVA
Tipo de Punto de Referencia: Universidad
Medio de Transporte Habitual: A pie
Tipo de Vivienda: Casa con roomies
Presupuesto Máximo Mensual en COP: 500000
Servicios Indispensables: internet, servicios incluidos
Quieres Vivir con Roomies: Sí
Orden de la Casa: Muy ordenado
Tolerancia al Ruido: Baja necesito silencio
Frecuencia de Visitas que Aceptas: Ocasional
```

3. Presionen **Reproducir** y revisen los widgets de arriba abajo.
4. En el chat **Asesor Habita** escriban: `¿Cuánto me pueden cobrar de depósito por la H03 y qué debe decir el contrato antes de pagarlo?`

**Qué debería salir**

- **Recomendador Top 3:** solo pasan el filtro H04 (Centro, 350.000) y H03 (Sajonia, 380.000), así que la app debe decir que solo 2 viviendas cumplen. Con la rúbrica, H04 queda primera con 87,5 puntos (30 + 25 + 12,5 + 20) y H03 segunda con 65,5 (20 + 18 + 17,5 + 10, porque no incluye internet).
- **Distancia y Trayecto:** H04 coincide (10 min a pie, aproximado). En H03 debe aclarar que el tiempo está medido en moto y que a pie sería más lento. Ambos enlaces deben usar `travelmode=walking` y `destination=UCEVA,+Tulua`.
- **Compatibilidad con Roomies:** H03 con 73/100, Media (orden 20 + ruido 20 + visitas 33). H04 con 30/100, Baja (orden 5 + ruido 5 + visitas 20), con fricciones de ruido y visitas. Esto muestra el valor de la app: la vivienda mejor puntuada por precio no es la mejor para convivir.
- **Reseñas y Alertas:** ALERTA de ruido en H04 ("Muy sociable pero ruidoso", "Difícil estudiar los fines de semana"), con una pregunta para el arrendador.
- **Acuerdo de Convivencia:** cláusulas numeradas con silencio de 10 p. m. a 7 a. m., aseo semanal por turnos, visitas avisadas y las reglas de la base ("aseo rotativo", "sin fiestas entre semana"), con el aviso final en negrita.
- **Asesor Habita:** con base en la base, el depósito de H03 es de 190.000 COP, además de orientación general sobre el contrato y la aclaración de que no reemplaza asesoría legal.

Prueba extra: cambien **Quieres Vivir con Roomies** a `No`. Compatibilidad con Roomies y Acuerdo de Convivencia deben responder solo "No aplica".

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
Prueba con datos de ejemplo: Cali, cerca a Univalle Meléndez, apartaestudio, 800.000 COP, bus, roomies "Me da igual".

![Entradas del perfil del usuario](capturas/entradas.png)
![Recomendador Top 3: ninguna vivienda cumple todo y sugiere qué flexibilizar](capturas/recomendador.png)
![Distancia y Trayecto con enlace de Google Maps](capturas/distancia.png)
![Compatibilidad con roomies de la vivienda H06](capturas/compatibilidad.png)
![Borrador del Acuerdo de Convivencia](capturas/acuerdo.png)

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
Reemplazar los datos de ejemplo de Base Habita por viviendas reales de Tuluá y Cali en una base de datos, con un formulario para que los arrendadores publiquen y un registro de reseñas verificadas de inquilinos anteriores. Empezaríamos con 20 viviendas reales alrededor de la UCEVA y la sede de Univalle en Tuluá para validar la idea con estudiantes.
