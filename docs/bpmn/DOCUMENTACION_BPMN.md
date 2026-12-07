# Documentación de Procesos de Negocio (BPMN 2.0)
## Agenda de Contactos PHP + MySQL

---

# 1. Propósito

Este documento corresponde al **Paso 1 — Comprender el negocio**. Describe cómo opera la agenda de contactos de principio a fin mediante diagramas **BPMN 2.0**. Los diagramas se editan en **Camunda Modeler**.

Siguiendo la guía, el negocio **no se modeló en un solo diagrama gigante**. Hay un proceso general y cuatro procesos detallados, uno por cada operación del CRUD.

| Archivo | Proceso | Imagen |
| :--- | :--- | :--- |
| `00-proceso-general.bpmn` | Gestión general de la agenda (vista de alto nivel) | `00-proceso-general.png` |
| `01-registrar-contacto.bpmn` | Registrar contacto (CREATE) | `01-registrar-contacto.png` |
| `02-consultar-buscar-contacto.bpmn` | Consultar, buscar y ver detalle (READ) | `02-consultar-buscar-contacto.png` |
| `03-actualizar-contacto.bpmn` | Actualizar contacto (UPDATE) | `03-actualizar-contacto.png` |
| `04-eliminar-contacto.bpmn` | Eliminar contacto (DELETE) | `04-eliminar-contacto.png` |

---

# 2. Participantes

| Elemento BPMN | Nombre | Descripción |
| :--- | :--- | :--- |
| Pool (participante) | **Agenda de Contactos** | Organización y proceso modelado. |
| Carril (lane) | **Usuario** | Persona que administra sus contactos desde el navegador. Sus actividades son **tareas de usuario** (ícono de persona). |
| Carril (lane) | **Sistema Agenda Web** | Aplicación PHP que valida, procesa y responde. Sus actividades son **tareas de servicio** (ícono de engranes), es decir, tareas automatizadas. |
| Almacén de datos | **Base de datos MySQL (tabla contactos)** | Persistencia de los registros. |
| Almacén de datos | **Carpeta archivos/ (fotografías)** | Persistencia de las fotografías subidas. |

---

# 3. Notación utilizada (estándar BPMN 2.0)

| Símbolo | Uso en los diagramas |
| :--- | :--- |
| Evento de inicio (círculo delgado) | Necesidad del usuario que dispara el proceso. |
| Evento de fin (círculo grueso) | Resultado final del proceso: éxito, cancelación o rechazo. |
| Tarea de usuario | Acción manual del usuario en la interfaz. |
| Tarea de servicio | Acción automatizada que ejecuta el sistema. |
| Actividad de llamada (borde grueso con **+**) | En el proceso general, invoca a cada subproceso detallado. |
| Compuerta exclusiva (rombo con **X**) | Decisión con una sola salida posible. Las ramas se rotulan **Sí/No**. Una compuerta sin nombre une las ramas. |
| Flujo de secuencia (línea continua) | Orden cronológico de las actividades. |
| Asociación de datos (línea punteada) | Lectura o escritura en un almacén de datos. |

---

# 4. Descripción de los procesos

## 4.1 BPMN-00 — Gestión general de la agenda

El usuario abre la agenda y el sistema muestra el directorio. El usuario elige una operación: **consultar**, **registrar**, **actualizar** o **eliminar**. Cada una es una actividad de llamada que remite a su diagrama detallado. Al terminar, el usuario decide si realiza otra operación. Si responde que sí, vuelve al directorio. Si responde que no, el proceso termina.

## 4.2 BPMN-01 — Registrar contacto

1. El usuario solicita un nuevo contacto y el sistema muestra el formulario.
2. El usuario captura los datos, adjunta la fotografía y envía el formulario.
3. El sistema valida el **token CSRF**. Si no es válido, notifica el error y regresa al formulario.
4. El sistema valida los **campos y la fotografía** (extensión, tipo MIME y tamaño máximo de 3 MB). Si hay errores, los muestra conservando los datos y regresa al formulario.
5. El sistema almacena la fotografía con un **nombre único** e **inserta** el registro en la base de datos.
6. Si la inserción falla, **revierte** la fotografía subida y notifica el error. Si tiene éxito, muestra el mensaje en el directorio.

## 4.3 BPMN-02 — Consultar y buscar contacto

1. El sistema consulta los contactos ordenados alfabéticamente y muestra el directorio, o el estado vacío si no hay registros.
2. Si el contacto buscado no está a la vista, el usuario escribe un criterio. El sistema filtra por nombre, apellido, teléfono, correo o nombre completo.
3. Si no hay coincidencias, el sistema muestra el estado sin resultados y el usuario **limpia el filtro**.
4. El usuario selecciona un contacto. El sistema valida el identificador y carga la ficha. Si el contacto no existe, lo notifica y vuelve al directorio.
5. Con la ficha a la vista, el usuario puede **llamar** (enlace `tel:`) o **enviar un correo** (enlace `mailto:`).

## 4.4 BPMN-03 — Actualizar contacto

1. El sistema valida el identificador y carga los datos actuales. Si el contacto no existe, la edición se cancela.
2. El usuario modifica los datos y, de forma opcional, selecciona una fotografía nueva.
3. El sistema valida el token CSRF. Si no es válido, la actualización se rechaza.
4. El sistema valida los campos y la fotografía. Si hay errores, vuelve al formulario.
5. Si se adjuntó una fotografía, la almacena con un nombre único y después **actualiza** el registro.
6. Si la actualización falla, revierte la fotografía nueva. Si tiene éxito y la fotografía se reemplazó, **elimina la anterior** (salvo que sea una imagen protegida) y muestra la ficha actualizada.

## 4.5 BPMN-04 — Eliminar contacto

1. El sistema valida el identificador y muestra la **pantalla de confirmación**.
2. Si el usuario cancela, el contacto se conserva.
3. Si el usuario confirma, el sistema valida el token CSRF y **elimina el registro** de la base de datos.
4. Si la fotografía no está protegida y existe, el sistema **elimina el archivo** y muestra el mensaje de éxito.

---

# 5. Trazabilidad: tarea automatizada → caso de uso → requerimiento

Este apartado cubre el punto **"Todo cuadra"** de la lista de verificación: cada tarea automatizada del BPMN tiene su caso de uso.

| BPMN | Tarea | Tipo | Caso de uso | RF / RNF |
| :--- | :--- | :--- | :--- | :--- |
| 00 | Mostrar directorio de contactos | Servicio | CU-02 | RF-02, RF-14, RF-17 |
| 01 | Mostrar formulario de registro | Servicio | CU-01 | RF-01 |
| 01 | Validar token CSRF | Servicio | CU-01 | RF-11, RNF-02 |
| 01 | Notificar error de seguridad | Servicio | CU-01 | RF-13 |
| 01 | Validar datos y fotografía | Servicio | CU-08, CU-07 | RF-09, RF-10, RNF-04 |
| 01 | Mostrar errores de validación | Servicio | CU-08 | RF-13, RF-19 |
| 01 | Almacenar fotografía con nombre único | Servicio | CU-07 | RF-01, RNF-08, RNF-09 |
| 01 | Insertar contacto en la base de datos | Servicio | CU-01 | RF-01, RNF-01, RNF-05 |
| 01 | Revertir fotografía y notificar error | Servicio | CU-01, CU-07 | RF-13, RNF-05 |
| 01 | Mostrar mensaje de éxito en el directorio | Servicio | CU-01, CU-02 | RF-13 |
| 02 | Consultar contactos ordenados | Servicio | CU-02 | RF-02, RNF-12 |
| 02 | Mostrar directorio (o estado vacío) | Servicio | CU-02 | RF-12, RF-14, RF-17 |
| 02 | Filtrar contactos por criterio | Servicio | CU-03 | RF-03, RNF-01 |
| 02 | Mostrar estado sin resultados | Servicio | CU-03 | RF-14 |
| 02 | Limpiar filtro | Usuario | CU-10 | RF-18 |
| 02 | Mostrar resultados filtrados | Servicio | CU-03 | RF-03, RF-12 |
| 02 | Validar ID y cargar contacto | Servicio | CU-04 | RF-04, RF-15 |
| 02 | Notificar contacto no encontrado | Servicio | CU-04 | RF-13, RF-15 |
| 02 | Mostrar ficha completa del contacto | Servicio | CU-04 | RF-04, RF-16, RF-17 |
| 02 | Llamar por teléfono / Enviar correo | Usuario | CU-11, CU-12 | RF-16 |
| 03 | Validar ID y cargar datos actuales | Servicio | CU-05 | RF-05, RF-15 |
| 03 | Mostrar formulario con datos actuales | Servicio | CU-05 | RF-05, RF-17 |
| 03 | Validar token CSRF | Servicio | CU-05 | RF-11, RNF-02 |
| 03 | Validar campos y fotografía nueva | Servicio | CU-08, CU-07 | RF-09, RF-10, RNF-04 |
| 03 | Mostrar errores de validación | Servicio | CU-08 | RF-13, RF-19 |
| 03 | Almacenar fotografía nueva con nombre único | Servicio | CU-07 | RF-06, RNF-09 |
| 03 | Actualizar registro en la base de datos | Servicio | CU-05 | RF-05, RNF-01 |
| 03 | Revertir fotografía y notificar error | Servicio | CU-05, CU-07 | RF-13, RNF-05 |
| 03 | Eliminar fotografía anterior | Servicio | CU-07 | RF-06, RF-20, RNF-14 |
| 03 | Mostrar ficha actualizada | Servicio | CU-04, CU-05 | RF-13 |
| 04 | Validar ID y cargar contacto | Servicio | CU-06 | RF-15 |
| 04 | Mostrar pantalla de confirmación | Servicio | CU-09 | RF-07 |
| 04 | Validar token CSRF | Servicio | CU-06, CU-09 | RF-11, RNF-02 |
| 04 | Eliminar registro de la base de datos | Servicio | CU-06 | RF-08, RNF-01 |
| 04 | Eliminar archivo de fotografía | Servicio | CU-06 | RF-08, RF-20, RNF-14 |
| 04 | Mostrar mensaje de éxito en el directorio | Servicio | CU-06 | RF-13 |

Los datos que manejan estas tareas (id, nombre, apellido, teléfono, correo, dirección, notas y fotografía) son atributos de la clase `Contacto`, y la fotografía se modela con la clase `Fotografia`, del diagrama de clases (`docs/diagramas-clase/07-clases.puml`).

---

# 6. Cómo abrir y editar

1. Abrir **Camunda Modeler**.
2. Seleccionar *File → Open File…* y elegir el archivo `.bpmn` de esta carpeta.
3. Para regenerar la imagen, usar *File → Export As Image* (PNG o SVG).

Los procesos se marcaron como `isExecutable="false"` porque son **modelos de negocio documentales**, no procesos que se desplieguen en un motor.
