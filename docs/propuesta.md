# Tour Sevilla

*Agenda cultural*

Jose Ramon Neira Vega  
2º DAW · iLERNA

## ÍNDICE

- [Introducción](#introducción)
- [Objetivo](#objetivo)
- [Público](#público)
- [Funcionalidades](#funcionalidades)
- [Alcance](#alcance)
- [Modelo inicial de datos](#modelo-inicial-de-datos)
- [Bocetos](#bocetos)

## INTRODUCCIÓN

¿Qué es Tour Sevilla? **Tour Sevilla** nace del proyecto de fin de trimestre de mi grado de **Técnico Superior en Desarrollo de Aplicaciones Web**, inspirado en un **guía autónomo** que comienza su andadura en nuestra capital.  
Tour Sevilla desarrolla la propuesta **Event Hub** del enunciado, como agenda cultural de Sevilla centro.

Esta **aplicación** pretende dar visibilidad a este profesional y ayudarle a gestionar sus reservas de manera más ordenada, respetando los aforos que el guía pueda atender. Además, reunirá en un solo lugar la información que más se consulta, como fechas, lugares y precios; y reducirá el coste inicial de darse a conocer, ya que no necesitará una web propia.

En conclusión, esta aplicación está enfocada a un guía autónomo que empieza su proyecto profesional y quiere organizar sus reservas.

## OBJETIVO

Los objetivos de nuestro proyecto se sostienen en  las siguientes necesidades y problemas que tiene un guía a la hora de emprender de manera tradicional este proyecto:

**Falta de visibilidad**: La dificultad de cualquier guía para darse a conocer a día de hoy sin estar en el entorno digital suele repercutir en un crecimiento más lento que el de los que sí están digitalizados.

**Solución**: Las actividades del guía aparecerán en una agenda pública que cualquiera podrá consultar. Además, se trabajará su posicionamiento para que sea más fácil encontrarlas en las búsquedas del entorno digital.

**Desinformación y falta de confianza**: Posibles dudas sobre la acreditación oficial del guía o la calidad real del recorrido, y el profesional sufre además el intrusismo laboral.

**Solución**: Fichas donde muestre el nombre del guía, su acreditación y una descripción del recorrido.

**Gestión ineficiente de reservas y plazas**: Normalmente el guía apunta las reservas a mano, entre llamadas y mensajes crea demasiada información para una sola persona. Cuando un guía empieza, la información depende de él, que tiene que responder una a una las dudas sobre horarios, precios y plazas.

**Solución**: La web reunirá esta información en un solo lugar, para que el turista la consulte por su cuenta, reserve su plaza y llegue a la visita informado.

## PÚBLICO

El usuario al que se dirige la web:

**El Guía Autónomo**

Es un profesional que empieza su andadura emprendedora como guía. No es experto en tecnología, por lo que la gestión debe ser lo más sencilla y eficiente posible. Desde la web publicará y modificará sus actividades y consultará las reservas, lo que le ahorrará tiempo y esfuerzo.

**El Visitante**

Puede ser sevillano, venir de otros lugares de España o ser extranjero. El público principal del guía son los grupos de personas mayores y quienes buscan visitas exclusivas a determinados monumentos. Aun así, las actividades se orientarán a dos grupos, según sus lugares de posible interés:   
**jóvenes (de 18 a 49 años)** y **mayores (a partir de 50 años)**.  
En la Web se podrán ver las actividades, filtrar por categorías y reservar sus correspondientes plazas tanto desde ordenador, móvil o tablet.

## FUNCIONALIDADES

El **visitante** podrá:

- Ver listado de actividades.
- Filtrarlas por categorías.
- Abrir la ficha de cada actividad, con los datos del recorrido y del guía.
- Reservar plaza con formulario.

El **guía** podrá:

- Crear, modificar y borrar las actividades.
- Consultar las reservas de cada una.

La **aplicación**:

- Comprobará los datos de los formularios.
- No dejará reservar si no quedan plazas.
- Mostrará mensajes de confirmación o  error.
- Recordará una preferencia del visitante, como la última categoría elegida.

## ALCANCE

Esta versión del proyecto, con actividades de Sevilla centro y funcionando en local, incluirá:

- **Listado**, **filtro** y **ficha** de actividades.
- Gestión de actividades: **crear**, **modificar** y **borrar**.
- Reservas con **control** de **aforo**.
- Diseño adaptado a **ordenador**, **móvil** y **tableta**.
- Contenido multimedia: **imágenes**, **audio** y **vídeo**.

Mejoras futuras:

- **Registro** de guías y **acceso** con **contraseña**.
- Pagos en **línea**.
- Avisos por **correo**.
- Publicar la web en un servidor con Nginx, preparado para atender más visitas, y seguir su **posicionamiento**.

## MODELO INICIAL DE DATOS

La información de la web se guardará en una base de datos con tres tablas: **Categoría**, **Actividad** y **Reserva**.

**Categoría**: agrupa las actividades por tipo, como monumentos, museos, rutas a pie o flamenco.  
**Actividad**: es la tabla principal y guarda todo lo que se ve en la ficha.  
**Reserva**: guarda quién reserva, para qué actividad y cuántas plazas.

| Tabla | Campos |
| :---- | :---- |
| **Categoría** | id, nombre |
| **Actividad** | id, título, descripción, fecha y hora, lugar, precio, aforo, imagen, público recomendado, nombre del guía, acreditación, categoría |
| **Reserva** | id, actividad, nombre, correo, número de plazas, fecha de la reserva |

**Relaciones**:

- Una categoría agrupa muchas actividades, y cada actividad pertenece a una sola categoría.
- Una actividad recibe muchas reservas, y cada reserva es de una sola actividad.

**Reglas**:

- El público recomendado será jóvenes, mayores o todos, y solo orienta: no impide reservar.
- Las plazas libres no se guardan, se calculan: el aforo menos las plazas ya reservadas.
- Un mismo correo no podrá reservar dos veces la misma actividad.

## BOCETOS

### Listado de actividades

![Boceto del listado de actividades](img/boceto-listado.jpg)

### Ficha de la actividad

![Boceto de la ficha de la actividad](img/boceto-ficha.jpg)

### Reserva de plazas

![Boceto de la reserva de plazas](img/boceto-reserva.jpg)

### Gestión de actividades

![Boceto de la gestión de actividades](img/boceto-gestion.jpg)
