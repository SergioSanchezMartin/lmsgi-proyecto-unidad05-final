# Proyecto Unidad 05 - Creación de una API con MySQL y Node.JS

**Unidad didáctica 05:** JSON y los SGBD.

**Módulo profesional:** Lenguajes de Marcas y Sistemas de Gestión de la Información.

**RA 6.** Gestiona la información en formatos de intercambio de datos analizando y utilizando tecnologías de almacenamiento y lenguajes de consulta [abcdefghi].

## Entrega final del proyecto

En esta entrega final se evaluará el resultado completo del proyecto desarrollado a lo largo de las tres entregas de control anteriores.

El objetivo es comprobar que la aplicación ha evolucionado desde la idea inicial hasta una **aplicación web fullstack funcional**, integrando correctamente frontend, backend, base de datos y una **API REST propia** desarrollada con Node.js, Express y MySQL.

Antes de realizar ningún cambio, debéis partir del repositorio de la tercera entrega de control. Por tanto, **el primer `commit` en este nuevo repositorio contendrá todo lo que subisteis en la tercera entrega de control, excepto el fichero `.gitignore`**, ya que se encuentra incluido en este nuevo repositorio.

---

### 1. Control de cambios final

En el `README.md` debéis incluir, de nuevo, un apartado llamado **Control de cambios**, donde se documenten de forma clara y ordenada las modificaciones realizadas desde la tercera entrega de control hasta la entrega final.

Para evitar descripciones vagas o poco precisas, **deberéis utilizar obligatoriamente el siguiente formato**. A modo de ejemplo:

```markdown
## Control de cambios

### Añadido
- Tratamiento básico de errores en las operaciones de la API.
- Mejoras visuales en la interfaz final de la aplicación.
- ...

### Modificado
- Endpoint POST /usuarios: se ha ajustado para comprobar que los datos recibidos sean correctos.
- ...

### Eliminado
- Código de prueba utilizado durante el desarrollo.
- Botones, formularios o funciones que ya no se usan.
- Comentarios provisionales que no aportaban información relevante.
- ...

### Justificación de los cambios realizados
- Se ha mejorado la interfaz para que la aplicación sea más clara y fácil de utilizar.
- Se ha depurado el código para entregar una versión final más limpia y coherente.
- ...
```

No se trata solo de indicar que ha habido cambios, sino de **documentarlos correctamente y explicar por qué se han realizado**.

---

### 2. Versión final de la base de datos

Se deberá entregar la versión final de la base de datos en un fichero SQL.

El fichero SQL deberá permitir crear de nuevo la base de datos necesaria para probar la aplicación desde cero, incluyendo:

- Creación de la base de datos.
- Creación de las tablas necesarias.
- Relaciones entre tablas, si procede.
- Datos iniciales suficientes para comprobar el funcionamiento de la aplicación.

La base de datos entregada deberá ser coherente con la aplicación final presentada.

**En el caso de que la base de datos se mantenga respecto a la tercera entrega de control, igualmente ha de subirse el fichero SQL actualizado o confirmado como versión final.**

---

### 3. Versión final funcional del proyecto

Además de lo anterior, se deberá entregar la versión final operativa de la aplicación. Prestad atención al enunciado del proyecto para **seguir obligatoriamente la estructura de carpetas vista en clase**.

En el caso de que el proyecto se esté realizando de forma individual, el fichero `REPARTO.md` no debe existir.

#### Requisitos mínimos para considerar la aplicación final como funcional

En esta fase, el proyecto debe cumplir obligatoriamente los siguientes puntos:

##### Backend (API REST)

- Servidor implementado con **Node.js y Express** en funcionamiento.
- Uso de **Express** para definir la API.
- Uso de **CORS** cuando sea necesario para permitir la comunicación entre frontend y backend.
- Conexión operativa a la base de datos MySQL.
- Código del backend organizado de forma clara y legible dentro de un único fichero `.js`, separando lógicamente las rutas mediante comentarios o bloques diferenciados.
- Implementación de un **CRUD completo** sobre al menos una entidad principal del proyecto.

El CRUD deberá incluir, como mínimo, los siguientes endpoints:

- `GET` para obtener o listar datos desde la base de datos.
- `POST` para insertar nuevos datos en la base de datos.
- `PUT` para modificar datos existentes.
- `DELETE` para eliminar datos existentes.

Los endpoints deberán trabajar con datos reales de la base de datos y devolver respuestas en formato JSON cuando corresponda.

##### Tratamiento básico de errores en el backend

En esta entrega final sí se exige un tratamiento básico de errores.

No se exige una gestión avanzada, pero la API debe responder de forma controlada ante situaciones habituales, por ejemplo:

- Error al conectar con la base de datos.
- Error al ejecutar una consulta.
- Registro no encontrado.
- Datos incompletos o incorrectos en una petición.
- Intento de modificar o eliminar un registro inexistente.

La aplicación no debe fallar sin control ni quedarse bloqueada ante estos errores básicos.

Se valorará que las respuestas de error sean claras y permitan entender qué ha ocurrido.

##### Frontend

- Existencia de una interfaz final en HTML, CSS y JavaScript que permita interactuar con la API.
- Realización de peticiones al backend mediante `fetch`.
- Visualización en pantalla de los datos obtenidos desde la API.
- Inclusión de formularios, botones u otros elementos de interacción que permitan realizar operaciones reales sobre los datos.
- Uso de mensajes o avisos para informar al usuario del resultado de las operaciones realizadas.

El frontend deberá permitir, como mínimo:

- Consultar y mostrar datos.
- Insertar nuevos registros.
- Modificar registros existentes.
- Eliminar registros existentes.

La interfaz debe estar suficientemente terminada para considerarse una versión final del proyecto. No se exige un diseño profesional, pero sí una presentación clara, ordenada, coherente con la temática elegida y funcional para probar correctamente la aplicación.

##### Validaciones básicas en el frontend

La aplicación deberá incluir validaciones básicas antes de enviar datos al backend.

Por ejemplo:

- Comprobar que los campos obligatorios no estén vacíos.
- Comprobar que los datos introducidos tengan un formato adecuado cuando proceda.
- Evitar envíos claramente incorrectos desde los formularios.
- Mostrar algún mensaje cuando falten datos o se produzca un error.

No se exige una validación avanzada, pero sí un control mínimo que mejore el funcionamiento de la aplicación.

##### Integración

- Correcta comunicación entre frontend y backend.
- Correcta conexión entre backend y base de datos.
- Funcionamiento completo del flujo de datos:

```text
frontend → backend → base de datos → backend → frontend
```

Es decir, el frontend debe realizar peticiones, el backend debe procesarlas, la base de datos debe actualizarse o consultarse según corresponda, y el resultado debe reflejarse en la interfaz.

La aplicación final debe poder probarse desde el navegador sin necesidad de modificar el código fuente.

---

### 4. Documentación final del proyecto

La entrega deberá permitir comprobar fácilmente que el proyecto funciona.

Para ello, se deberá incluir en el `README.md` una explicación clara de cómo ejecutar el proyecto, indicando al menos:

- Nombre del proyecto.
- Breve descripción de la aplicación.
- Integrantes del grupo.
- Funcionalidades principales implementadas.
- Tecnologías utilizadas.
- Cómo instalar las dependencias necesarias.
- Cómo iniciar el servidor.
- Qué fichero SQL debe importarse en MySQL.
- Qué URL o archivo debe abrirse para probar el frontend.
- Qué operaciones principales pueden realizarse desde la interfaz.

También se deberán incluir los endpoints principales disponibles, adaptados a la temática real de cada proyecto. Por ejemplo:

```text
GET /usuarios
POST /usuarios
PUT /usuarios/:id
DELETE /usuarios/:id
```

Cada grupo deberá adaptar estos endpoints a las entidades reales de su aplicación.

---

### 5. Limpieza y presentación del proyecto

La entrega final deberá estar revisada y preparada para su corrección.

Se deberá comprobar especialmente:

- Que el servidor arranca correctamente.
- Que la conexión con MySQL funciona.
- Que el fichero SQL permite crear la base de datos necesaria.
- Que el frontend se comunica correctamente con el backend.
- Que las operaciones principales del CRUD funcionan.
- Que no se entrega código de prueba innecesario.
- Que los nombres de carpetas y ficheros son claros.
- Que el `README.md` está actualizado.
- Que la aplicación no depende de rutas absolutas del ordenador de un integrante del grupo.

La entrega debe representar una versión final del trabajo, no una versión provisional o incompleta.

---

### 6. Objetivo de la entrega final

El objetivo de esta entrega final es comprobar que el proyecto ha evolucionado correctamente desde la planificación inicial hasta una aplicación web fullstack funcional.

En esta entrega, la aplicación debe contar con:

- Un frontend desarrollado con HTML, CSS y JavaScript.
- Un backend desarrollado con Node.js y Express.
- Una API REST propia.
- Conexión real con una base de datos MySQL.
- Un CRUD completo funcional sobre al menos una entidad principal.
- Integración completa entre frontend, backend y base de datos.
- Tratamiento básico de errores.
- Validaciones básicas.
- Documentación suficiente para ejecutar y probar el proyecto.

Una entrega incompleta, sin CRUD operativo, sin conexión real con la base de datos, sin integración con el frontend, sin documentación suficiente o con errores que impidan probar la aplicación, dificultará la evaluación final del proyecto.
