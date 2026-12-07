# Documentación de Casos de Uso
## Agenda de Contactos PHP + MySQL

---

# PORTADA

| Dato | Información |
| :--- | :--- |
| **Institución** | _________________________________________ |
| **Asignatura** | Programación Web |
| **Unidad** | Unidad 4 — Programación del lado del servidor con PHP |
| **Proyecto** | Agenda de Contactos con PHP 8 y MySQL/MariaDB (CRUD) |
| **Entregable** | Diagramas y documentación de casos de uso |
| **Modalidad** | En equipo |
| **Fecha de entrega** | Martes 8 de diciembre de 2026 |

### Integrantes

1. David Raúl Vázquez Yáñez
2. Rebeca Jiménez Díaz
3. Elías Raziel Gómez Carrión

### Enlaces del proyecto

- **Repositorio GitHub:** `https://github.com/Daraul5/agenda-contactos-php`
- **Aplicación publicada:** `https://agenda-contactos-pw.infinityfreeapp.com`

> Los enlaces pueden actualizarse al momento de la entrega definitiva.

---

# ÍNDICE

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Alcance del documento](#3-alcance-del-documento)
4. [Actores del sistema](#4-actores-del-sistema)
5. [Requerimientos funcionales](#5-requerimientos-funcionales)
6. [Requerimientos no funcionales](#6-requerimientos-no-funcionales)
7. [Diagramas de casos de uso](#7-diagramas-de-casos-de-uso)
8. [Reglas de jerarquización y convenciones](#8-reglas-de-jerarquización-y-convenciones)
9. [Catálogo de casos de uso](#9-catálogo-de-casos-de-uso)
10. [Especificación detallada de casos de uso](#10-especificación-detallada-de-casos-de-uso)
11. [Casos de uso de la interfaz](#11-casos-de-uso-de-la-interfaz)
12. [Matriz de trazabilidad](#12-matriz-de-trazabilidad)
13. [Conclusión](#13-conclusión)
14. [Anexos](#14-anexos)

---

# 1. INTRODUCCIÓN

La **Agenda de Contactos** es una aplicación web desarrollada en PHP 8 y MySQL/MariaDB que permite administrar contactos personales y profesionales mediante un ciclo CRUD completo: crear, consultar, actualizar y eliminar. Cada contacto almacena nombre, apellido, teléfono, fotografía, correo electrónico, dirección, notas y fecha de registro.

Este documento presenta exclusivamente el **modelado de casos de uso** del sistema. Su propósito es identificar quién utiliza la aplicación, qué objetivos persigue, qué acciones puede realizar y cómo se relacionan esas acciones entre sí. El modelado se apoya en los **requerimientos funcionales (RF)**, que se transforman en casos de uso, y en los **requerimientos no funcionales (RNF)**, que se documentan como restricciones de calidad y seguridad dentro de cada caso de uso.

El entregable incluye:

- Los diagramas de casos de uso generales y de interfaz, escritos en **PlantUML (`.puml`)**.
- El catálogo codificado de casos de uso.
- La especificación detallada de los flujos principales, alternativos y excepcionales.
- La relación entre los requerimientos y los casos de uso.
- La correspondencia entre los casos de uso y las pantallas de la interfaz.

> **Criterio aplicado:** los requerimientos no funcionales no se representan como óvalos en el diagrama. Se registran como restricciones y reglas de calidad en la especificación escrita de cada caso de uso.

---

# 2. OBJETIVOS

## 2.1 Objetivo general

Documentar los casos de uso de la Agenda de Contactos mediante diagramas UML y especificaciones detalladas, de forma que el alcance funcional del sistema pueda comprenderse, validarse y relacionarse con sus requerimientos.

## 2.2 Objetivos específicos

1. Identificar a los actores que interactúan con el sistema.
2. Transformar los requerimientos funcionales en casos de uso codificados.
3. Representar gráficamente las relaciones de asociación, generalización, `<<include>>` y `<<extend>>`.
4. Jerarquizar los casos de uso principales y sus variantes por pantalla.
5. Especificar precondiciones, flujos, excepciones, postcondiciones y reglas de negocio.
6. Vincular los requerimientos no funcionales con los casos de uso correspondientes.
7. Relacionar cada caso de uso con la interfaz y con los archivos PHP que lo implementan.

---

# 3. ALCANCE DEL DOCUMENTO

## 3.1 Incluido

- Casos de uso del sistema completo.
- Casos de uso de la interfaz por pantalla.
- Actores y objetivos.
- Requerimientos funcionales y no funcionales relacionados.
- Especificación de flujos.
- Trazabilidad entre requerimientos, casos de uso, interfaz y código.
- Diagramas fuente en PlantUML.

## 3.2 Excluido de esta entrega

- Diagrama BPMN del negocio.
- Modelo entidad-relación.
- Diagramas de secuencia, actividades, estados, componentes y despliegue.
- Manual de usuario.
- Código fuente completo del sistema.

> El **diagrama de clases** es un entregable independiente y se documenta en
> [`docs/diagramas-clase/`](../diagramas-clase/DOCUMENTACION_CLASES.md). Este documento se limita a los casos de uso.

---

# 4. ACTORES DEL SISTEMA

## 4.1 Actor principal

| Actor | Descripción | Objetivo |
| :--- | :--- | :--- |
| **Usuario** | Persona que utiliza la agenda desde un navegador web. Puede consultar, registrar, editar y eliminar contactos. No existe autenticación ni roles en la versión actual. | Administrar su directorio personal de contactos de forma segura y sencilla. |

## 4.2 Actores secundarios

No se identifican actores secundarios humanos. La base de datos MySQL, el sistema de archivos y el servidor web son **componentes internos de la arquitectura**, no actores del diagrama de casos de uso, porque el usuario no interactúa directamente con ellos.

## 4.3 Justificación

El sistema tiene un único punto de interacción: la interfaz web. Por ello, todos los casos de uso se asocian al actor **Usuario**. Las tareas automáticas del servidor —validar, guardar archivos, ejecutar SQL— se representan como pasos incluidos o como comportamiento interno descrito en la especificación, no como actores separados.

---

# 5. REQUERIMIENTOS FUNCIONALES

Los requerimientos funcionales describen **qué debe hacer** el sistema. Cada uno se relaciona con uno o más casos de uso.

| Código | Requerimiento funcional | Caso(s) de uso | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-01** | El sistema debe permitir registrar un contacto con nombre, apellido, teléfono y fotografía obligatoria. | CU-01 | Alta |
| **RF-02** | El sistema debe listar todos los contactos ordenados alfabéticamente por nombre y apellido. | CU-02 | Alta |
| **RF-03** | El sistema debe permitir buscar contactos por nombre, apellido, teléfono, correo o nombre completo. | CU-03 | Alta |
| **RF-04** | El sistema debe mostrar la ficha completa de un contacto seleccionado. | CU-04 | Alta |
| **RF-05** | El sistema debe permitir actualizar los datos de un contacto existente. | CU-05 | Alta |
| **RF-06** | El sistema debe permitir reemplazar o conservar la fotografía durante la actualización. | CU-05, CU-07 | Alta |
| **RF-07** | El sistema debe solicitar confirmación antes de eliminar un contacto. | CU-06, CU-09 | Alta |
| **RF-08** | El sistema debe eliminar el registro de la base de datos y su fotografía del servidor. | CU-06 | Alta |
| **RF-09** | El sistema debe validar los campos obligatorios, longitudes y formatos de teléfono y correo. | CU-01, CU-05, CU-08 | Alta |
| **RF-10** | El sistema debe validar la extensión, el tipo MIME real y el tamaño máximo de la fotografía. | CU-01, CU-05, CU-08 | Alta |
| **RF-11** | El sistema debe proteger los formularios de creación, actualización y eliminación con token CSRF. | CU-01, CU-05, CU-06 | Alta |
| **RF-12** | El sistema debe escapar los datos de salida para evitar XSS. | Todos | Alta |
| **RF-13** | El sistema debe mostrar mensajes flash de éxito, advertencia o error. | Todos | Media |
| **RF-14** | El sistema debe mostrar un estado vacío cuando no existan contactos o coincidencias. | CU-02, CU-03 | Media |
| **RF-15** | El sistema debe validar los identificadores numéricos y manejar contactos inexistentes. | CU-04, CU-05, CU-06 | Alta |
| **RF-16** | El sistema debe ofrecer enlaces `tel:` y `mailto:` para contactar al registro. | CU-04, CU-11, CU-12 | Media |
| **RF-17** | El sistema debe usar una fotografía por defecto cuando el archivo no exista. | CU-02, CU-04, CU-05 | Media |
| **RF-18** | El sistema debe permitir limpiar el filtro de búsqueda y regresar al listado completo. | CU-03, CU-10 | Media |
| **RF-19** | El sistema debe conservar los datos ingresados cuando ocurra un error de validación. | CU-01, CU-05 | Media |
| **RF-20** | El sistema debe proteger las imágenes de ejemplo contra el borrado físico. | CU-06 | Media |

---

# 6. REQUERIMIENTOS NO FUNCIONALES

Los requerimientos no funcionales describen **cómo debe comportarse** el sistema. No se dibujan como casos de uso; se aplican como restricciones en la especificación.

| Código | Categoría | Requerimiento no funcional | Aplicación / verificación |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Seguridad | Todas las consultas SQL deben usar sentencias preparadas con PDO y `ATTR_EMULATE_PREPARES = false`. | CU-01 a CU-06. Verificar en `config/db.php` y controladores. |
| **RNF-02** | Seguridad | Los formularios de escritura deben validar un token CSRF antes de ejecutar cambios. | CU-01, CU-05, CU-06. Uso de `getCsrfToken()` y `validateCsrfToken()`. |
| **RNF-03** | Seguridad | Toda salida de datos debe escaparse con `htmlspecialchars()` mediante la función `e()`. | Todos los casos de uso con datos de usuario. |
| **RNF-04** | Seguridad | La fotografía debe validarse por extensión, tipo MIME real con `finfo` y tamaño máximo de 3 MB. | CU-01, CU-05, CU-08. |
| **RNF-05** | Seguridad | Los errores internos de SQL deben registrarse en `error_log` y no mostrarse al usuario. | Todos los casos de uso con acceso a base de datos. |
| **RNF-06** | Usabilidad | La interfaz debe ser responsiva y utilizable en navegadores de escritorio y móviles. | CU-02, CU-03, CU-04, CU-05, CU-07. Uso de Bootstrap 5.3. |
| **RNF-07** | Compatibilidad | La aplicación debe ejecutarse con PHP 8.0 o superior y MySQL/MariaDB con `utf8mb4`. | Todos los casos de uso. |
| **RNF-08** | Integridad | La carpeta `archivos/` debe tener permisos de escritura para almacenar y eliminar fotografías. | CU-01, CU-05, CU-06. |
| **RNF-09** | Integridad | Las fotografías deben guardarse con un nombre único para evitar sobreescrituras y path traversal. | CU-01, CU-05. |
| **RNF-10** | Mantenibilidad | Las vistas y la lógica de control deben estar separadas en archivos distintos. | Todos los casos de uso. |
| **RNF-11** | Portabilidad | La configuración de base de datos debe poder definirse mediante variables de entorno. | Todos los casos de uso. |
| **RNF-12** | Rendimiento | El listado y la búsqueda deben responder en un tiempo adecuado para una agenda de uso personal, sin consultas N+1. | CU-02, CU-03. |
| **RNF-13** | Disponibilidad | La aplicación debe mostrar un mensaje controlado si la conexión a la base de datos falla. | Todos los casos de uso. |
| **RNF-14** | Seguridad | Las imágenes de ejemplo del sistema no deben eliminarse desde la interfaz. | CU-06. |

---

# 7. DIAGRAMAS DE CASOS DE USO

Los diagramas están escritos en PlantUML y se encuentran en la carpeta `docs/casos-de-uso/`.

## 7.1 Diagrama general del sistema

**Archivo fuente:** [`01-casos-uso-general.puml`](01-casos-uso-general.puml)  
**Imagen renderizada:** [`01-casos-uso-general.png`](01-casos-uso-general.png)

![Diagrama general de casos de uso](01-casos-uso-general.png)

Este diagrama representa el alcance general de la Agenda de Contactos. El actor **Usuario** se ubica a la izquierda y se asocia con los casos principales. Las relaciones de generalización agrupan las operaciones CRUD, los tipos de búsqueda y las acciones sobre la fotografía.

**Elementos principales:**

- `Gestionar contactos` como caso general de las operaciones CRUD.
- `Registrar contacto`, `Consultar directorio`, `Ver detalle`, `Actualizar contacto` y `Eliminar contacto` como especializaciones.
- `Buscar contacto` con sus variantes por nombre, teléfono, correo y nombre completo.
- `Gestionar fotografía` con selección, previsualización, reemplazo y conservación.
- `Validar formulario` y `Confirmar eliminación` como casos incluidos.
- `Limpiar filtro`, `Contactar por teléfono` y `Enviar correo` como extensiones.

## 7.2 Diagrama general de la interfaz

**Archivo fuente:** [`02-casos-uso-interfaz.puml`](02-casos-uso-interfaz.puml)  
**Imagen renderizada:** [`02-casos-uso-interfaz.png`](02-casos-uso-interfaz.png)

![Diagrama general de la interfaz](02-casos-uso-interfaz.png)

Representa el mapa de pantallas y la navegación principal. Cada pantalla se modela como un caso de uso y sus acciones se relacionan mediante `<<include>>` y `<<extend>>`.

**Pantallas modeladas:**

1. Directorio de contactos.
2. Nuevo contacto.
3. Detalle del contacto.
4. Edición del contacto.
5. Confirmación de eliminación.

## 7.3 Diagramas por pantalla

| Pantalla | Archivo fuente | Imagen renderizada | Contenido |
| :--- | :--- | :--- | :--- |
| Directorio | [`03-casos-uso-interfaz-directorio.puml`](03-casos-uso-interfaz-directorio.puml) | [`03-casos-uso-interfaz-directorio.png`](03-casos-uso-interfaz-directorio.png) | Listado, búsqueda, filtro, apertura de ficha, edición y eliminación. |
| Nuevo contacto | [`04-casos-uso-interfaz-registro.puml`](04-casos-uso-interfaz-registro.puml) | [`04-casos-uso-interfaz-registro.png`](04-casos-uso-interfaz-registro.png) | Datos, fotografía, validaciones, guardado y cancelación. |
| Detalle | [`05-casos-uso-interfaz-detalle.puml`](05-casos-uso-interfaz-detalle.puml) | [`05-casos-uso-interfaz-detalle.png`](05-casos-uso-interfaz-detalle.png) | Perfil, teléfono, correo, dirección, notas, edición y borrado. |
| Edición y eliminación | [`06-casos-uso-interfaz-editar-eliminar.puml`](06-casos-uso-interfaz-editar-eliminar.puml) | [`06-casos-uso-interfaz-editar-eliminar.png`](06-casos-uso-interfaz-editar-eliminar.png) | Actualización, reemplazo de foto y confirmación de borrado. |

### 7.3.1 Pantalla Directorio

![Casos de uso de la pantalla Directorio](03-casos-uso-interfaz-directorio.png)

### 7.3.2 Pantalla Nuevo Contacto

![Casos de uso de la pantalla Nuevo Contacto](04-casos-uso-interfaz-registro.png)

### 7.3.3 Pantalla Detalle

![Casos de uso de la pantalla Detalle](05-casos-uso-interfaz-detalle.png)

### 7.3.4 Pantallas Edición y Eliminación

![Casos de uso de las pantallas Edición y Eliminación](06-casos-uso-interfaz-editar-eliminar.png)

## 7.4 Cómo leer las relaciones

| Relación | Símbolo PlantUML | Interpretación |
| :--- | :--- | :--- |
| **Asociación** | `Usuario -- CU` | El actor participa en el caso de uso. |
| **Generalización** | `Padre <|-- Hijo` | El hijo es una variante o especialización del padre. |
| **Include** | `Base ..> Incluido : <<include>>` | El caso incluido es obligatorio dentro del flujo base. |
| **Extend** | `Extendido <.. Extensor : <<extend>>` | El extensor ocurre solo bajo una condición u opción. |

Ejemplo de lectura:

```text
Registrar contacto ..> Validar formulario : <<include>>
```

Se lee: *para registrar un contacto siempre se ejecuta la validación del formulario*.

```text
Consultar directorio <.. Buscar contacto : <<extend>>
```

Se lee: *la búsqueda es una extensión opcional del directorio*.

---

# 8. REGLAS DE JERARQUIZACIÓN Y CONVENCIONES

Se aplicó el mismo criterio de jerarquización del ejemplo de la lavadora automática:

1. **Dirección de lectura:** `left to right direction`.
2. **Actor a la izquierda:** el Usuario inicia la interacción.
3. **Rectángulo contenedor:** delimita el sistema o la pantalla.
4. **Casos principales a la izquierda:** acciones de primer nivel.
5. **Subcasos a la derecha:** variantes, tipos o acciones subordinadas.
6. **Generalizaciones con `Padre <|-- Hijo`:** el hijo hereda el comportamiento del padre.
7. **Include con `..>`:** dependencia obligatoria.
8. **Extend con `<..`:** dependencia opcional o condicional.
9. **Asociaciones sin flecha:** `Usuario -- CU`.
10. **Enlaces ocultos `-[hidden]->`:** solo para conservar el orden visual, no representan relaciones de negocio.
11. **RNF fuera de los óvalos:** se anotan como restricciones en la documentación.
12. **Nombres en infinitivo:** registrar, consultar, buscar, ver, actualizar, eliminar.

### Convención de identificadores

- En los diagramas PlantUML se usan alias como `UC1`, `UC2`, `UC3`.
- En esta documentación se usa el formato `UC-01`, `UC-02`, etc., para facilitar la lectura y la trazabilidad.
- Los requerimientos se codifican como `RF-01` y los no funcionales como `RNF-01`.

---

# 9. CATÁLOGO DE CASOS DE USO

| ID | Caso de uso | Actor | RF relacionados | Prioridad | Diagrama |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CU-01** | Registrar contacto | Usuario | RF-01, RF-09, RF-10, RF-11, RF-13, RF-17, RF-19 | Alta | 01, 02, 04 |
| **CU-02** | Consultar directorio | Usuario | RF-02, RF-12, RF-13, RF-14, RF-17 | Alta | 01, 02, 03 |
| **CU-03** | Buscar contacto | Usuario | RF-03, RF-12, RF-14, RF-18 | Alta | 01, 02, 03 |
| **CU-04** | Ver detalle del contacto | Usuario | RF-04, RF-12, RF-13, RF-15, RF-16, RF-17 | Alta | 01, 02, 05 |
| **CU-05** | Actualizar contacto | Usuario | RF-05, RF-06, RF-09, RF-10, RF-11, RF-13, RF-19 | Alta | 01, 02, 06 |
| **CU-06** | Eliminar contacto | Usuario | RF-07, RF-08, RF-11, RF-12, RF-13, RF-15, RF-20 | Alta | 01, 02, 06 |
| **CU-07** | Gestionar fotografía | Usuario | RF-01, RF-06, RF-10, RF-17 | Alta | 01, 04, 06 |
| **CU-08** | Validar formulario | Sistema / Usuario | RF-09, RF-10, RF-19 | Alta | 01, 04, 06 |
| **CU-09** | Confirmar eliminación | Usuario | RF-07, RF-11 | Alta | 01, 06 |
| **CU-10** | Limpiar filtro | Usuario | RF-18 | Media | 01, 03 |
| **CU-11** | Contactar por teléfono | Usuario | RF-16 | Media | 01, 05 |
| **CU-12** | Enviar correo electrónico | Usuario | RF-16 | Media | 01, 05 |

---

# 10. ESPECIFICACIÓN DETALLADA DE CASOS DE USO

## CU-01 — Registrar contacto

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-01 |
| **Nombre** | Registrar contacto |
| **Actor** | Usuario |
| **Objetivo** | Incorporar un contacto nuevo con sus datos personales y fotografía. |
| **Requerimientos** | RF-01, RF-09, RF-10, RF-11, RF-13, RF-17, RF-19 |
| **Restricciones RNF** | RNF-01, RNF-02, RNF-03, RNF-04, RNF-05, RNF-06, RNF-07, RNF-08, RNF-09, RNF-10 |
| **Prioridad** | Alta |
| **Pantalla** | `crear.php` → `guardar.php` |

### Precondiciones

- La aplicación está disponible y la base de datos responde.
- El usuario tiene una fotografía en formato JPG, JPEG, PNG o WEBP de máximo 3 MB.

### Flujo principal

1. El usuario pulsa **Nuevo Contacto** en el directorio o en la barra de navegación.
2. El sistema abre `crear.php` y genera un token CSRF.
3. El usuario captura nombre, apellido, teléfono, correo, dirección y notas.
4. El usuario pulsa **Seleccionar Fotografía** y elige un archivo.
5. El navegador previsualiza la imagen con `FileReader`.
6. El usuario pulsa **Guardar Contacto**.
7. El formulario envía un `POST` multipart a `guardar.php`.
8. El servidor exige el método `POST` y valida el token CSRF.
9. El servidor limpia las entradas con `trim()` y valida campos obligatorios, longitudes, teléfono y correo.
10. El servidor valida la imagen: error de subida, tamaño, extensión y tipo MIME real con `finfo`.
11. Si todo es válido, genera un nombre único, mueve la foto a `archivos/` y ejecuta el `INSERT` con PDO.
12. El sistema guarda un mensaje flash de éxito y redirige al directorio.

### Flujos alternativos

- **A1. Token CSRF inválido:** se muestra un flash de seguridad y se regresa a `crear.php`.
- **A2. Errores de validación:** se conservan los datos en sesión, se muestran las alertas y se regresa al formulario.
- **A3. El usuario cancela:** se regresa al directorio sin insertar.
- **A4. La fotografía no cumple el formato o tamaño:** se informa el error y no se guarda el contacto.

### Excepciones

- **E1. Error al mover la fotografía:** se muestra un mensaje y se conservan los datos.
- **E2. Error SQL:** se elimina la foto recién subida para evitar archivos huérfanos y se regresa al formulario.

### Postcondiciones

- Existe un nuevo registro en `contactos`.
- La fotografía está almacenada en `archivos/`.
- El usuario visualiza un mensaje de confirmación.

### Reglas de negocio

- Nombre, apellido, teléfono y fotografía son obligatorios.
- El teléfono debe tener entre 7 y 20 caracteres numéricos, espacios, guiones o paréntesis.
- El correo es opcional, pero si se captura debe tener formato válido.
- La fotografía no debe superar 3 MB.
- Solo se permiten JPG, JPEG, PNG y WEBP.

---

## CU-02 — Consultar directorio

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-02 |
| **Nombre** | Consultar directorio |
| **Actor** | Usuario |
| **Objetivo** | Visualizar todos los contactos registrados en orden alfabético. |
| **Requerimientos** | RF-02, RF-12, RF-13, RF-14, RF-17 |
| **Restricciones RNF** | RNF-01, RNF-03, RNF-05, RNF-06, RNF-07, RNF-12, RNF-13 |
| **Prioridad** | Alta |
| **Pantalla** | `index.php` |

### Precondiciones

- La base de datos está disponible.

### Flujo principal

1. El usuario abre la aplicación.
2. El sistema obtiene una conexión PDO única.
3. Ejecuta `SELECT * FROM contactos ORDER BY nombre ASC, apellido ASC`.
4. Recorre los registros y verifica la existencia física de cada fotografía.
5. Si la foto no existe, usa `archivos/default.png`.
6. Escapa cada dato con `e()` y renderiza la tabla responsiva.
7. Muestra el contador total de registros.

### Flujos alternativos

- **A1. No hay contactos:** se muestra el estado vacío con la opción de registrar el primero.
- **A2. Error de base de datos:** se registra el error en el log, se muestra un flash y el listado queda vacío.

### Postcondiciones

- El usuario visualiza el directorio completo o el estado vacío.
- Los datos se muestran sanitizados.

### Reglas de negocio

- El orden es alfabético por nombre y apellido.
- La fotografía faltante se sustituye por `default.png`.
- El contador refleja el número de registros mostrados.

---

## CU-03 — Buscar contacto

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-03 |
| **Nombre** | Buscar contacto |
| **Actor** | Usuario |
| **Objetivo** | Filtrar el directorio por un término de búsqueda. |
| **Requerimientos** | RF-03, RF-12, RF-14, RF-18 |
| **Restricciones RNF** | RNF-01, RNF-03, RNF-06, RNF-07, RNF-12 |
| **Prioridad** | Alta |
| **Pantalla** | `index.php`, `includes/menu.php` |

### Precondiciones

- El directorio está disponible.

### Flujo principal

1. El usuario escribe un término en el buscador del directorio o de la barra de navegación.
2. El formulario envía `GET index.php?q=...`.
3. El servidor limpia el término con `trim()`.
4. Ejecuta una consulta preparada con `LIKE` sobre nombre, apellido, teléfono, correo y nombre completo.
5. Los comodines `%` se agregan al valor del parámetro, no a la cadena SQL.
6. Se muestran los resultados, el contador y el término buscado.

### Flujos alternativos

- **A1. Sin coincidencias:** se muestra el estado vacío y la opción de ver todos.
- **A2. El usuario limpia el filtro:** se regresa al listado completo.

### Postcondiciones

- El usuario visualiza solo los contactos coincidentes o el estado vacío.

### Reglas de negocio

- La búsqueda no distingue un único campo: abarca nombre, apellido, teléfono, correo y nombre completo.
- La búsqueda es de tipo parcial, no exacta.
- No se permite concatenar el término directamente en el SQL.

---

## CU-04 — Ver detalle del contacto

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-04 |
| **Nombre** | Ver detalle del contacto |
| **Actor** | Usuario |
| **Objetivo** | Consultar la ficha completa de un contacto. |
| **Requerimientos** | RF-04, RF-12, RF-13, RF-15, RF-16, RF-17 |
| **Restricciones RNF** | RNF-01, RNF-03, RNF-05, RNF-06, RNF-07, RNF-13 |
| **Prioridad** | Alta |
| **Pantalla** | `ver.php` |

### Precondiciones

- Existe un contacto con el identificador solicitado.

### Flujo principal

1. El usuario pulsa el nombre o la fotografía de un contacto.
2. El sistema recibe `ver.php?id=...`.
3. Valida el ID con `filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT)`.
4. Consulta el contacto con una sentencia preparada y `LIMIT 1`.
5. Verifica la fotografía y aplica `default.png` si hace falta.
6. Escapa los datos y renderiza foto, nombre, ID, teléfono, correo, dirección, notas y fecha.
7. Ofrece acciones para llamar, enviar correo, editar, eliminar y volver.

### Flujos alternativos

- **A1. ID inválido:** se muestra un flash de error y se redirige al directorio.
- **A2. Contacto inexistente:** se muestra un flash de advertencia y se redirige.
- **A3. Error de base de datos:** se registra el error y se redirige con un mensaje genérico.

### Postcondiciones

- El usuario visualiza la ficha completa o recibe una notificación controlada.

### Reglas de negocio

- El identificador debe ser un entero positivo.
- El teléfono es obligatorio, por lo que el enlace `tel:` siempre está disponible.
- El enlace `mailto:` solo se muestra cuando el contacto tiene correo registrado.

---

## CU-05 — Actualizar contacto

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-05 |
| **Nombre** | Actualizar contacto |
| **Actor** | Usuario |
| **Objetivo** | Modificar los datos de un contacto y, opcionalmente, su fotografía. |
| **Requerimientos** | RF-05, RF-06, RF-09, RF-10, RF-11, RF-13, RF-19 |
| **Restricciones RNF** | RNF-01, RNF-02, RNF-03, RNF-04, RNF-05, RNF-06, RNF-07, RNF-08, RNF-09, RNF-10 |
| **Prioridad** | Alta |
| **Pantalla** | `editar.php` → `actualizar.php` |

### Precondiciones

- El contacto existe.
- La base de datos está disponible.

### Flujo principal

1. El usuario pulsa **Editar** desde el directorio o el detalle.
2. El sistema valida el ID y carga los datos actuales en `editar.php`.
3. El usuario modifica los campos y, opcionalmente, selecciona una nueva fotografía.
4. Al enviar, `actualizar.php` exige `POST` y valida el token CSRF.
5. Valida el ID, limpia las entradas y aplica las reglas de validación.
6. Si hay una nueva imagen, valida tamaño, extensión y MIME, y la guarda con un nombre único.
7. Ejecuta `UPDATE contactos SET ... WHERE id = :id` con PDO.
8. Si se reemplazó la foto, elimina la anterior salvo que sea una imagen protegida.
9. Guarda un flash de éxito y redirige a `ver.php?id=...`.

### Flujos alternativos

- **A1. Errores de validación:** se regresa a `editar.php?id=...` con un flash y sin perder el contexto.
- **A2. El usuario no elige foto:** se conserva el valor de `foto_actual`.
- **A3. Error al subir la nueva foto:** se informa y no se ejecuta el `UPDATE`.

### Excepciones

- **E1. Error SQL:** se elimina la nueva foto para no dejar huérfanos y se regresa a la edición.

### Postcondiciones

- El registro queda actualizado.
- La fotografía anterior se elimina solo si fue reemplazada y no es protegida.

### Reglas de negocio

- Se aplican las mismas validaciones del registro.
- La foto es opcional en la edición.
- Las imágenes `default.png`, `contacto1.png`, `contacto2.png` y `contacto3.png` están protegidas.

---

## CU-06 — Eliminar contacto

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-06 |
| **Nombre** | Eliminar contacto |
| **Actor** | Usuario |
| **Objetivo** | Borrar definitivamente un contacto y su fotografía. |
| **Requerimientos** | RF-07, RF-08, RF-11, RF-12, RF-13, RF-15, RF-20 |
| **Restricciones RNF** | RNF-01, RNF-02, RNF-03, RNF-05, RNF-07, RNF-08, RNF-14 |
| **Prioridad** | Alta |
| **Pantalla** | `eliminar.php` |

### Precondiciones

- El contacto existe.

### Flujo principal

1. El usuario pulsa **Eliminar** desde el directorio, el detalle o la edición.
2. El sistema recibe `eliminar.php?id=...` por `GET` y muestra una pantalla de confirmación.
3. La pantalla presenta foto, nombre, ID y teléfono, junto con un token CSRF.
4. El usuario pulsa **Sí, Eliminar Definitivamente**.
5. El servidor exige `POST` y valida el token CSRF.
6. Recupera el nombre de la fotografía asociada.
7. Ejecuta `DELETE FROM contactos WHERE id = :id` con PDO.
8. Si la foto no es una imagen protegida, ejecuta `unlink()` sobre el archivo.
9. Guarda un flash de éxito y redirige al directorio.

### Flujos alternativos

- **A1. El usuario cancela:** vuelve al directorio sin cambios.
- **A2. ID inválido o contacto inexistente:** flash y redirección.
- **A3. Token CSRF inválido:** se rechaza la operación y se redirige.

### Excepciones

- **E1. Error SQL:** se registra el error y se redirige sin borrar archivos.

### Postcondiciones

- El registro desaparece de la base de datos.
- La fotografía se elimina del servidor, excepto las imágenes protegidas.

### Reglas de negocio

- La eliminación nunca se ejecuta por `GET`.
- Las imágenes de ejemplo están protegidas.
- La acción es irreversible.

---

## CU-07 — Gestionar fotografía

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-07 |
| **Nombre** | Gestionar fotografía |
| **Actor** | Usuario |
| **Objetivo** | Seleccionar, previsualizar, reemplazar o conservar la fotografía de un contacto. |
| **Requerimientos** | RF-01, RF-06, RF-10, RF-17 |
| **Restricciones RNF** | RNF-04, RNF-08, RNF-09 |
| **Prioridad** | Alta |
| **Pantallas** | `crear.php`, `editar.php` |

**Subcasos:** seleccionar imagen, previsualizar imagen, reemplazar imagen, conservar imagen actual.

**Flujo principal (registro):**

1. El usuario pulsa **Seleccionar Fotografía**.
2. El sistema abre el selector de archivos con filtro JPG, PNG y WEBP.
3. El usuario elige una imagen.
4. El navegador la previsualiza con `FileReader`.
5. Al guardar, el servidor valida y almacena la imagen.

**Flujo principal (edición):**

1. El sistema muestra la fotografía actual.
2. El usuario puede elegir una nueva o no seleccionar ninguna.
3. Si elige una nueva, se reemplaza; si no, se conserva la actual.

**Reglas de negocio:** la foto es obligatoria al crear, opcional al editar; máximo 3 MB; solo JPG, JPEG, PNG y WEBP; nombre único en el servidor.

---

## CU-08 — Validar formulario

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-08 |
| **Nombre** | Validar formulario |
| **Actor** | Sistema (incluido por CU-01 y CU-05) |
| **Objetivo** | Verificar que los datos y la imagen cumplan las reglas antes de persistir. |
| **Requerimientos** | RF-09, RF-10, RF-19 |
| **Restricciones RNF** | RNF-01, RNF-04, RNF-05, RNF-09 |
| **Prioridad** | Alta |

**Validaciones aplicadas:**

- Nombre y apellido obligatorios, máximo 100 caracteres.
- Teléfono obligatorio, entre 7 y 20 caracteres válidos.
- Correo opcional con formato válido.
- Foto obligatoria al crear.
- Tamaño máximo de 3 MB.
- Extensión permitida: JPG, JPEG, PNG, WEBP.
- Tipo MIME real permitido: `image/jpeg`, `image/png`, `image/webp`.
- Token CSRF válido.

**Resultado:** si hay errores, se conservan los datos y se muestran alertas; si no, el flujo continúa.

---

## CU-09 — Confirmar eliminación

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-09 |
| **Nombre** | Confirmar eliminación |
| **Actor** | Usuario |
| **Objetivo** | Evitar borrados accidentales mediante una confirmación explícita. |
| **Requerimientos** | RF-07, RF-11 |
| **Restricciones RNF** | RNF-02, RNF-03, RNF-14 |
| **Prioridad** | Alta |
| **Pantalla** | `eliminar.php` |

**Flujo principal:**

1. El sistema muestra foto, nombre, ID y teléfono del contacto.
2. El usuario decide cancelar o confirmar.
3. Si confirma, se envía un `POST` con token CSRF.
4. Si cancela, se regresa al directorio.

**Reglas de negocio:** no se permite eliminar por `GET`; la confirmación debe ser explícita.

---

## CU-10 — Limpiar filtro

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-10 |
| **Nombre** | Limpiar filtro |
| **Actor** | Usuario |
| **Objetivo** | Regresar al listado completo después de una búsqueda. |
| **Requerimientos** | RF-18 |
| **Restricciones RNF** | RNF-06 |
| **Prioridad** | Media |
| **Pantallas** | `index.php`, `includes/menu.php` |

**Flujo principal:** el usuario pulsa la **X** o **Mostrar todos**; el sistema navega a `index.php` sin el parámetro `q`.

**Postcondición:** se muestra el directorio completo.

---

## CU-11 — Contactar por teléfono

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-11 |
| **Nombre** | Contactar por teléfono |
| **Actor** | Usuario |
| **Objetivo** | Iniciar una llamada desde el dispositivo. |
| **Requerimientos** | RF-16 |
| **Restricciones RNF** | RNF-06 |
| **Prioridad** | Media |
| **Pantallas** | `index.php`, `ver.php` |

**Flujo principal:** el usuario pulsa el teléfono o el botón **Llamar**; el navegador abre el enlace `tel:`.

**Postcondición:** se abre la aplicación telefónica del dispositivo.

---

## CU-12 — Enviar correo electrónico

| Campo | Descripción |
| :--- | :--- |
| **ID** | CU-12 |
| **Nombre** | Enviar correo electrónico |
| **Actor** | Usuario |
| **Objetivo** | Redactar un correo al contacto desde el cliente de correo. |
| **Requerimientos** | RF-16 |
| **Restricciones RNF** | RNF-06 |
| **Prioridad** | Media |
| **Pantallas** | `ver.php` |

**Flujo principal:** el usuario pulsa el correo o el botón **Enviar Correo**; el navegador abre el enlace `mailto:`.

**Postcondición:** se abre el cliente de correo con el destinatario precargado.

---

# 11. CASOS DE USO DE LA INTERFAZ

Los diagramas de interfaz muestran la misma funcionalidad desde la perspectiva de las pantallas. No agregan requisitos nuevos: permiten verificar que cada caso de uso tenga un punto de acceso visible.

## 11.1 Pantalla Directorio — `index.php`

**Caso de uso principal:** CU-02 Consultar directorio.

| Elemento de interfaz | Acción del usuario | Caso de uso | Resultado |
| :--- | :--- | :--- | :--- |
| Tabla de contactos | Abrir la aplicación | CU-02 | Listado alfabético con foto, nombre, teléfono, correo y dirección. |
| Campo de búsqueda | Escribir y pulsar **Filtrar** | CU-03 | Resultados filtrados y contador. |
| Botón **X** | Pulsar limpiar | CU-10 | Regresa al listado completo. |
| Nombre o fotografía | Clic | CU-04 | Navega a `ver.php?id=...`. |
| Botón de lápiz | Clic | CU-05 | Navega a `editar.php?id=...`. |
| Botón de papelera | Clic | CU-06 | Navega a `eliminar.php?id=...`. |
| Botón **Nuevo Contacto** | Clic | CU-01 | Navega a `crear.php`. |
| Estado vacío | Sin resultados | CU-02 / CU-03 | Mensaje y opción para ver todos o registrar. |

**Restricciones visibles:** contador de registros, respaldo `default.png`, datos escapados con `e()`.

## 11.2 Pantalla Nuevo Contacto — `crear.php`

**Caso de uso principal:** CU-01 Registrar contacto.

| Elemento de interfaz | Acción del usuario | Caso de uso | Resultado |
| :--- | :--- | :--- | :--- |
| Avatar con borde punteado | Clic en **Seleccionar Fotografía** | CU-07 | Abre el selector de archivos. |
| Previsualización | Elegir archivo | CU-07 | `FileReader` muestra la imagen. |
| Campos del formulario | Capturar datos | CU-01 | Nombre, apellido, teléfono, correo, dirección y notas. |
| Botón **Guardar Contacto** | Enviar formulario | CU-01 / CU-08 | Valida, guarda foto, ejecuta `INSERT` y redirige. |
| Botón **Cancelar** | Clic | CU-01 | Vuelve al directorio sin guardar. |
| Alertas rojas | Datos inválidos | CU-08 | Regresa con los datos previos. |

## 11.3 Pantalla Detalle — `ver.php`

**Caso de uso principal:** CU-04 Ver detalle del contacto.

| Elemento de interfaz | Acción del usuario | Caso de uso | Resultado |
| :--- | :--- | :--- | :--- |
| Foto, nombre e ID | Abrir ficha | CU-04 | Perfil completo. |
| Teléfono + **Llamar** | Clic | CU-11 | Abre `tel:`. |
| Correo + **Enviar Correo** | Clic | CU-12 | Abre `mailto:`. |
| Botón **Editar** | Clic | CU-05 | Navega a `editar.php?id=...`. |
| Botón **Eliminar** | Clic | CU-06 / CU-09 | Navega a `eliminar.php?id=...`. |
| Botón **Volver al Directorio** | Clic | CU-02 | Regresa a `index.php`. |
| ID inválido o inexistente | Forzar URL | CU-04 | Flash y redirección. |

## 11.4 Pantalla Edición — `editar.php` y `actualizar.php`

**Caso de uso principal:** CU-05 Actualizar contacto.

| Elemento de interfaz | Acción del usuario | Caso de uso | Resultado |
| :--- | :--- | :--- | :--- |
| Formulario precargado | Abrir edición | CU-05 | Muestra los valores actuales. |
| Campos editables | Modificar datos | CU-05 | Nombre, apellido, teléfono, correo, dirección y notas. |
| Botón **Cambiar Fotografía** | Elegir archivo | CU-07 | Reemplaza la imagen. |
| Sin archivo nuevo | Guardar | CU-07 | Conserva la fotografía actual. |
| Botón **Actualizar Contacto** | Enviar formulario | CU-05 / CU-08 | Ejecuta `UPDATE` y redirige al detalle. |
| Botón **Cancelar** | Clic | CU-05 | Vuelve al detalle. |
| Botón **Eliminar Registro** | Clic | CU-06 / CU-09 | Navega a la confirmación. |

## 11.5 Pantalla Confirmar Eliminación — `eliminar.php`

**Caso de uso principal:** CU-06 Eliminar contacto.

| Elemento de interfaz | Acción del usuario | Caso de uso | Resultado |
| :--- | :--- | :--- | :--- |
| Tarjeta roja de advertencia | Abrir pantalla | CU-09 | Muestra foto, nombre, ID y teléfono. |
| Botón **Cancelar** | Clic | CU-06 | Regresa sin borrar. |
| Botón **Sí, Eliminar Definitivamente** | Enviar POST | CU-06 | Valida CSRF, ejecuta `DELETE` y elimina la foto. |
| Imágenes de ejemplo | Intento de borrado | CU-06 | No se eliminan las imágenes protegidas. |

---

# 12. MATRIZ DE TRAZABILIDAD

## 12.1 Trazabilidad requerimiento funcional → caso de uso → código

| RF | Caso de uso | Diagrama | Archivo(s) |
| :--- | :--- | :--- | :--- |
| RF-01 | CU-01 | 01, 02, 04 | `crear.php`, `guardar.php` |
| RF-02 | CU-02 | 01, 02, 03 | `index.php` |
| RF-03 | CU-03 | 01, 02, 03 | `index.php`, `includes/menu.php` |
| RF-04 | CU-04 | 01, 02, 05 | `ver.php` |
| RF-05 | CU-05 | 01, 02, 06 | `editar.php`, `actualizar.php` |
| RF-06 | CU-05, CU-07 | 01, 04, 06 | `editar.php`, `actualizar.php` |
| RF-07 | CU-06, CU-09 | 01, 06 | `eliminar.php` |
| RF-08 | CU-06 | 01, 06 | `eliminar.php` |
| RF-09 | CU-01, CU-05, CU-08 | 01, 04, 06 | `guardar.php`, `actualizar.php` |
| RF-10 | CU-01, CU-05, CU-08 | 01, 04, 06 | `guardar.php`, `actualizar.php` |
| RF-11 | CU-01, CU-05, CU-06 | 01, 04, 06 | `guardar.php`, `actualizar.php`, `eliminar.php` |
| RF-12 | Todos | Todos | `config/db.php`, vistas |
| RF-13 | Todos | Todos | `config/db.php`, `includes/header.php` |
| RF-14 | CU-02, CU-03 | 01, 03 | `index.php` |
| RF-15 | CU-04, CU-05, CU-06 | 01, 05, 06 | `ver.php`, `editar.php`, `eliminar.php` |
| RF-16 | CU-04, CU-11, CU-12 | 01, 05 | `index.php`, `ver.php` |
| RF-17 | CU-02, CU-04, CU-05 | 01, 03, 05 | `index.php`, `ver.php`, `editar.php` |
| RF-18 | CU-03, CU-10 | 01, 03 | `index.php`, `includes/menu.php` |
| RF-19 | CU-01, CU-05 | 04, 06 | `guardar.php`, `actualizar.php` |
| RF-20 | CU-06 | 06 | `eliminar.php` |

## 12.2 Trazabilidad requerimiento no funcional → caso de uso

| RNF | Casos de uso donde aplica | Evidencia |
| :--- | :--- | :--- |
| RNF-01 | CU-01 a CU-06 | `prepare()` y `execute()` en los controladores. |
| RNF-02 | CU-01, CU-05, CU-06 | Token CSRF en formularios y validación en servidor. |
| RNF-03 | Todos | Función `e()` sobre datos de salida. |
| RNF-04 | CU-01, CU-05, CU-08 | Validación con `finfo` y lista de MIME permitidos. |
| RNF-05 | Todos con base de datos | `error_log()` y mensajes genéricos al usuario. |
| RNF-06 | CU-02, CU-03, CU-04, CU-05, CU-07 | Bootstrap 5.3 y diseño responsivo. |
| RNF-07 | Todos | PHP 8, PDO MySQL y `utf8mb4`. |
| RNF-08 | CU-01, CU-05, CU-06 | Carpeta `archivos/` con permisos de escritura. |
| RNF-09 | CU-01, CU-05 | Nombre con `bin2hex(random_bytes(8))` y `time()`. |
| RNF-10 | Todos | Vistas, controladores, configuración e includes separados. |
| RNF-11 | Todos | Constantes `DB_*` leídas desde variables de entorno. |
| RNF-12 | CU-02, CU-03 | Una sola consulta por listado o búsqueda. |
| RNF-13 | Todos | Mensaje controlado ante fallo de conexión. |
| RNF-14 | CU-06 | Lista de fotos protegidas antes de `unlink()`. |

## 12.3 Lista de verificación de la rúbrica

- [x] Todos los requerimientos funcionales tienen al menos un caso de uso asociado.
- [x] Todos los casos de uso tienen un actor identificado.
- [x] Todos los casos de uso están codificados (`CU-01` a `CU-12`).
- [x] Los casos de uso principales tienen especificación completa.
- [x] Los requerimientos no funcionales se documentan como restricciones, no como óvalos.
- [x] Se aplicaron relaciones `<<include>>` y `<<extend>>` justificadas.
- [x] Se aplicó generalización para agrupar variantes.
- [x] La jerarquización mantiene casos principales a la izquierda y subcasos a la derecha.
- [x] Cada caso de uso de interfaz tiene relación con una pantalla del sistema.
- [x] La matriz de trazabilidad conecta RF, CU, diagramas y código.

---

# 13. CONCLUSIÓN

El modelado de casos de uso permitió transformar los requerimientos funcionales de la Agenda de Contactos en un conjunto organizado de doce casos de uso, agrupados en operaciones CRUD, gestión de fotografía, validación, confirmación y acciones de contacto.

La jerarquización aplicada facilita la lectura del sistema: el actor se mantiene a la izquierda, los casos principales ocupan la primera columna y las variantes se subordinan a la derecha mediante generalizaciones, `<<include>>` y `<<extend>>`. Los requerimientos no funcionales se integraron como restricciones de seguridad, usabilidad, compatibilidad e integridad, evitando representarlos erróneamente como casos de uso.

La documentación resultante permite verificar que cada requerimiento tiene un caso de uso, que cada caso de uso tiene un flujo definido y que cada acción visible en la interfaz corresponde a una funcionalidad del sistema. Con ello se cubre el criterio de **trazabilidad completa** solicitado para la entrega.

---

# 14. ANEXOS

## 14.1 Archivos de esta entrega

| Archivo | Tipo | Uso |
| :--- | :--- | :--- |
| `DOCUMENTACION_CASOS_DE_USO.md` | Documento | Este informe. |
| `01-casos-uso-general.puml` / `.png` | PlantUML + PNG | Diagrama general del sistema. |
| `02-casos-uso-interfaz.puml` / `.png` | PlantUML + PNG | Mapa general de pantallas. |
| `03-casos-uso-interfaz-directorio.puml` / `.png` | PlantUML + PNG | Casos de uso del directorio. |
| `04-casos-uso-interfaz-registro.puml` / `.png` | PlantUML + PNG | Casos de uso del registro. |
| `05-casos-uso-interfaz-detalle.puml` / `.png` | PlantUML + PNG | Casos de uso del detalle. |
| `06-casos-uso-interfaz-editar-eliminar.puml` / `.png` | PlantUML + PNG | Casos de uso de edición y eliminación. |

## 14.2 Cómo exportar los diagramas

```bash
# Validar sintaxis
plantuml -checkonly docs/casos-de-uso/*.puml

# Exportar a PNG
plantuml -tpng docs/casos-de-uso/*.puml

# Exportar a SVG
plantuml -tsvg docs/casos-de-uso/*.puml

# Exportar a PDF
plantuml -tpdf docs/casos-de-uso/*.puml
```

En Visual Studio Code se puede instalar la extensión **PlantUML** de jebbs y usar `Alt + D` para previsualizar cada archivo `.puml`.

## 14.3 Glosario

| Término | Definición |
| :--- | :--- |
| **Actor** | Rol que interactúa con el sistema. |
| **Caso de uso** | Objetivo funcional que el sistema permite alcanzar a un actor. |
| **Include** | Relación donde un caso de uso obligatoriamente ejecuta otro. |
| **Extend** | Relación donde un caso de uso se ejecuta opcionalmente dentro de otro. |
| **Generalización** | Relación donde un caso de uso hijo especializa a un padre. |
| **RF** | Requerimiento funcional: qué hace el sistema. |
| **RNF** | Requerimiento no funcional: cómo debe comportarse. |
| **CSRF** | Ataque de falsificación de petición en sitios cruzados; se mitiga con tokens. |
| **PDO** | Capa de acceso a datos de PHP con sentencias preparadas. |

## 14.4 Control de versiones del documento

| Versión | Fecha | Cambio |
| :--- | :--- | :--- |
| 1.0 | 7 de diciembre de 2026 | Documentación inicial de casos de uso, RF/RNF, diagramas y trazabilidad. |
