# Documentación del Diagrama de Clases

## Agenda de Contactos PHP + MySQL

**Proyecto:** Agenda de Contactos con PHP 8, MySQL/MariaDB y PDO  
**Entregable:** Diagrama de clases UML del proyecto  
**Equipo:** David Raúl Vázquez Yáñez · Rebeca Jiménez Díaz · Elías Raziel Gómez Carrión  
**Diagrama fuente:** [`07-clases.puml`](07-clases.puml)  
**Imagen renderizada:** [`07-clases.png`](07-clases.png)

![Diagrama de clases de la Agenda de Contactos](07-clases.png)

---

## 1. Propósito

Este documento explica el **diagrama de clases** de la Agenda de Contactos: qué clases lo componen, qué atributos y métodos tiene cada una, cómo se relacionan entre sí y cómo se corresponden con los archivos PHP, la base de datos y los casos de uso del sistema.

El diagrama está escrito en **PlantUML** y forma parte de los entregables de modelado UML del proyecto. Se complementa con la documentación de casos de uso ubicada en [`docs/casos-de-uso/`](../casos-de-uso/DOCUMENTACION_CASOS_DE_USO.md).

---

## 2. Naturaleza del diagrama: diseño conceptual

La aplicación está implementada con **PHP procedimental**. No existen clases PHP con herencia ni interfaces formales en el código actual. Por ello, el diagrama de clases representa el **diseño conceptual** del dominio y la **separación de responsabilidades**, no una transcripción literal del código.

| Decisión de modelado | Justificación |
| :--- | :--- |
| Se usan clases conceptuales aunque el código sea procedimental. | Permite documentar responsabilidades, atributos y relaciones sin reescribir el sistema. |
| Cada clase indica su archivo o función real en una nota o en la tabla de trazabilidad. | Mantiene la conexión entre el diseño y la implementación. |
| Se modela la herencia de las vistas mediante `VistaBase`. | Refleja el uso real de `includes/header.php` y `includes/footer.php` compartidos por todas las pantallas. |
| Se modela `Fotografia` como objeto de valor. | La fotografía tiene reglas propias: formato, tamaño, nombre único y protección contra borrado. |
| Se usa composición entre `Contacto` y `Fotografia`. | En el modelo, la fotografía pertenece al contacto; si el contacto se elimina, su fotografía también se elimina (salvo imágenes protegidas). |

> **Importante:** el diagrama no afirma que el proyecto use programación orientada a objetos. Documenta el modelo que subyace al CRUD y facilita la evaluación de la rúbrica de UML.

---

## 3. Capas del diagrama

El diagrama se organiza en cuatro paquetes:

| Capa | Paquete PlantUML | Clases | Responsabilidad |
| :--- | :--- | :--- | :--- |
| **Presentación** | `Capa de presentación (Boundary)` | `VistaBase`, `index.php`, `crear.php`, `ver.php`, `editar.php`, `eliminar.php` | Mostrar HTML, formularios, tablas y mensajes al usuario. |
| **Control** | `Capa de control (Control)` | `AgendaController`, `ValidadorContacto`, `Resultado` | Coordinar operaciones, validar entradas y construir respuestas. |
| **Dominio** | `Modelo de dominio` | `Contacto`, `Fotografia` | Representar los datos y reglas del negocio. |
| **Infraestructura** | `Infraestructura` | `ContactoDAO`, `ConexionPDO`, `GestorFotografia`, `Seguridad`, `MensajeFlash` | Persistencia, archivos, conexión, seguridad y mensajes flash. |

Esta separación coincide con la organización real del proyecto:

```text
Vista (HTML + Bootstrap)
        ↓
Control (archivos PHP que reciben la petición)
        ↓
Dominio (contacto y fotografía)
        ↓
Infraestructura (PDO, archivos, CSRF, sesión)
```

---

## 4. Catálogo de clases

### 4.1 Capa de presentación

#### `VistaBase` — clase abstracta

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Boundary>>` |
| **Responsabilidad** | Definir la estructura común de todas las pantallas. |
| **Atributos** | No declara atributos propios. |
| **Métodos** | `renderizar(contenido)`, `incluirCabecera()`, `incluirPie()`. |
| **Implementación real** | `includes/header.php`, `includes/footer.php` y la estructura HTML repetida en cada vista. |

#### Vistas concretas

| Clase | Archivo real | Responsabilidad | Métodos esperados |
| :--- | :--- | :--- | :--- |
| `Directorio` | `index.php` | Listar contactos, buscar y mostrar el estado vacío. | `listar()`, `buscar(q)`, `mostrarTabla()`. |
| `NuevoContacto` | `crear.php` | Mostrar el formulario de alta y previsualizar la foto. | `mostrarFormulario()`, `previsualizarFoto()`. |
| `Detalle` | `ver.php` | Mostrar la ficha completa y las acciones de contacto. | `mostrarFicha(id)`, `mostrarAcciones()`. |
| `Edicion` | `editar.php` | Mostrar el formulario precargado y permitir cambiar la foto. | `cargarDatos(id)`, `mostrarFormulario()`. |
| `Confirmacion` | `eliminar.php` | Mostrar la advertencia y el botón de borrado definitivo. | `mostrarConfirmacion(id)`. |

Todas heredan de `VistaBase` porque comparten cabecera, pie, hoja de estilos y mensajes flash.

---

### 4.2 Capa de control

#### `AgendaController`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Control>>` |
| **Responsabilidad** | Coordinar las operaciones CRUD entre la vista, el validador, el repositorio y el gestor de fotos. |
| **Dependencias** | `ContactoDAO`, `ValidadorContacto`, `GestorFotografia`, `MensajeFlash`, `Seguridad`, `Resultado`. |

| Método | Entrada | Salida | Archivo real |
| :--- | :--- | :--- | :--- |
| `listar(q)` | Término opcional | Lista de contactos | `index.php` |
| `obtener(id)` | ID entero | `Contacto` | `ver.php`, `editar.php` |
| `registrar(datos, foto)` | Datos y fotografía | `Resultado` | `guardar.php` |
| `actualizar(datos, foto)` | Datos y fotografía opcional | `Resultado` | `actualizar.php` |
| `eliminar(id)` | ID entero | `Resultado` | `eliminar.php` |
| `buscar(q)` | Término | Lista filtrada | `index.php` |

#### `ValidadorContacto`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Control>>` |
| **Responsabilidad** | Verificar datos obligatorios, longitudes, teléfono, correo y fotografía. |
| **Implementación real** | Validaciones de `guardar.php` y `actualizar.php`. |

| Método | Regla que aplica |
| :--- | :--- |
| `validarDatos(datos)` | Nombre y apellido obligatorios (máx. 100), teléfono obligatorio (7–20 caracteres válidos), correo opcional con formato válido, longitudes de dirección y notas. |
| `validarImagen(foto)` | Archivo presente, tamaño máximo de 3 MB, extensión permitida y MIME real con `finfo`. |
| `esTelefonoValido(telefono)` | Solo dígitos, espacios, guiones, paréntesis y signo `+`. |
| `esCorreoValido(correo)` | Formato de correo electrónico válido. |

#### `Resultado`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<DTO>>` |
| **Responsabilidad** | Transportar el resultado de una operación: éxito, mensaje y lista de errores. |
| **Atributos** | `exito : bool`, `mensaje : string`, `errores : array`. |
| **Implementación real** | Arreglos de retorno y variables de sesión (`$_SESSION['flash']`, `$_SESSION['errors']`, `$_SESSION['old_data']`). |

---

### 4.3 Modelo de dominio

#### `Contacto`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Entity>>` |
| **Responsabilidad** | Representar un contacto de la agenda. |

| Atributo | Tipo | Columna en la base de datos | Obligatorio |
| :--- | :--- | :--- | :--- |
| `id` | `int` | `id` | Sí (autoincremental) |
| `nombre` | `string` | `nombre` | Sí |
| `apellido` | `string` | `apellido` | Sí |
| `telefono` | `string` | `telefono` | Sí |
| `email` | `string` | `email` | No |
| `direccion` | `string` | `direccion` | No |
| `notas` | `string` | `notas` | No |
| `fechaRegistro` | `DateTime` | `fecha_registro` | Sí (automática) |
| `fotografia` | `Fotografia` | `foto` | Sí al crear, opcional al editar |

| Método | Resultado |
| :--- | :--- |
| `nombreCompleto()` | Concatena nombre y apellido para mostrarlos en la interfaz. |
| `tieneFotografia()` | Indica si el contacto tiene una fotografía válida. |

#### `Fotografia`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Value Object>>` |
| **Responsabilidad** | Encapsular el archivo de imagen, su ruta y sus reglas de validez y protección. |

| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `nombreArchivo` | `string` | Nombre único generado con `bin2hex(random_bytes(8))` y `time()`. |
| `ruta` | `string` | Ruta física dentro de `archivos/`. |
| `tipoMime` | `string` | Tipo real detectado con `finfo`: `image/jpeg`, `image/png` o `image/webp`. |
| `tamanio` | `int` | Tamaño en bytes; máximo 3 MB. |

| Método | Resultado |
| :--- | :--- |
| `esValida()` | Comprueba extensión, MIME y tamaño. |
| `esProtegida()` | Indica si es `default.png`, `contacto1.png`, `contacto2.png` o `contacto3.png`. |
| `rutaPublica()` | Devuelve la ruta utilizable por el navegador. |

---

### 4.4 Infraestructura

#### `ContactoDAO`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Repository>>` |
| **Responsabilidad** | Ejecutar las operaciones SQL sobre la tabla `contactos` con PDO y sentencias preparadas. |
| **Implementación real** | Consultas de `index.php`, `ver.php`, `editar.php`, `guardar.php`, `actualizar.php` y `eliminar.php`. |

| Método | SQL equivalente |
| :--- | :--- |
| `listar()` | `SELECT * FROM contactos ORDER BY nombre ASC, apellido ASC` |
| `buscar(q)` | `SELECT * FROM contactos WHERE nombre LIKE ? OR apellido LIKE ? OR telefono LIKE ? OR email LIKE ? OR CONCAT(nombre, ' ', apellido) LIKE ?` |
| `obtenerPorId(id)` | `SELECT * FROM contactos WHERE id = ? LIMIT 1` |
| `insertar(contacto)` | `INSERT INTO contactos (...) VALUES (...)` |
| `actualizar(contacto)` | `UPDATE contactos SET ... WHERE id = ?` |
| `eliminar(id)` | `DELETE FROM contactos WHERE id = ?` |

#### `ConexionPDO`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Singleton>>` |
| **Responsabilidad** | Proporcionar una conexión PDO reutilizable. |
| **Implementación real** | `getDBConnection()` en `config/db.php`. |
| **Configuración** | `ATTR_ERRMODE = EXCEPTION`, `ATTR_DEFAULT_FETCH_MODE = ASSOC`, `ATTR_EMULATE_PREPARES = false`, `utf8mb4`. |

#### `GestorFotografia`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Service>>` |
| **Responsabilidad** | Validar, guardar, reemplazar y eliminar archivos de imagen. |
| **Implementación real** | `move_uploaded_file()`, `finfo`, `unlink()` y la carpeta `archivos/`. |

| Método | Responsabilidad |
| :--- | :--- |
| `validar(foto)` | Verifica error de subida, tamaño, extensión y MIME real. |
| `guardar(foto)` | Genera un nombre único y mueve el archivo a `archivos/`. |
| `reemplazar(anterior, nueva)` | Guarda la nueva imagen y elimina la anterior si no es protegida. |
| `eliminar(nombre)` | Borra la imagen del servidor si no es protegida. |
| `esImagenProtegida(nombre)` | Compara contra la lista de imágenes de ejemplo. |

#### `Seguridad`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Utility>>` |
| **Responsabilidad** | Escapar salidas y gestionar tokens CSRF. |
| **Implementación real** | `e()`, `getCsrfToken()` y `validateCsrfToken()` en `config/db.php`. |

| Método | Uso |
| :--- | :--- |
| `e(texto)` | Aplica `htmlspecialchars()` con `ENT_QUOTES` y `UTF-8`. |
| `generarCsrfToken()` | Crea y almacena un token en sesión. |
| `validarCsrfToken(token)` | Comprueba el token con `hash_equals()`. |

#### `MensajeFlash`

| Elemento | Descripción |
| :--- | :--- |
| **Esterotipo** | `<<Utility>>` |
| **Responsabilidad** | Guardar y recuperar mensajes de éxito, advertencia o error entre redirecciones. |
| **Implementación real** | `setFlash()` y `getFlash()` en `config/db.php`; renderizado en `includes/header.php`. |

---

## 5. Relaciones y multiplicidades

| Origen | Relación | Destino | Multiplicidad | Lectura |
| :--- | :--- | :--- | :--- | :--- |
| `VistaBase` | Generalización (`<|--`) | Vistas concretas | — (generalización) | Las pantallas heredan la estructura común. |
| `Directorio`, `NuevoContacto`, `Detalle`, `Edicion`, `Confirmacion` | Asociación (`-->`) | `AgendaController` | 1 → 1 | Cada vista utiliza el controlador para operar. |
| `AgendaController` | Asociación | `ContactoDAO` | 1 → 1 | Un controlador usa un repositorio. |
| `AgendaController` | Asociación | `ValidadorContacto` | 1 → 1 | Un controlador usa un validador. |
| `AgendaController` | Asociación | `GestorFotografia` | 1 → 1 | Un controlador usa un gestor de archivos. |
| `AgendaController` | Asociación | `MensajeFlash` | 1 → 1 | Un controlador publica mensajes flash. |
| `AgendaController` | Dependencia (`..>`) | `Seguridad`, `Resultado` | 1 → 1 | Usa funciones de seguridad y devuelve resultados. |
| `ContactoDAO` | Asociación | `Contacto` | 1 → 0..* | Un repositorio gestiona muchos contactos. |
| `ContactoDAO` | Asociación | `ConexionPDO` | 1 → 1 | Un repositorio usa una conexión. |
| `Contacto` | Composición (`*--`) | `Fotografia` | 1 → 0..1 | Un contacto contiene como máximo una fotografía. |
| `ValidadorContacto` | Dependencia | `Contacto`, `Fotografia` | 1 → 0..* | Valida los datos y la imagen antes de persistir. |
| `GestorFotografia` | Dependencia | `Fotografia` | 1 → 0..* | Almacena y reemplaza imágenes. |

### 5.1 Lectura de las relaciones principales

```text
ContactoDAO "1" --> "0..*" Contacto : gestiona
```

Un repositorio gestiona cero o muchos contactos. La multiplicidad `0..*` permite que la agenda esté vacía.

```text
Contacto "1" *-- "0..1" Fotografia : contiene
```

Un contacto contiene como máximo una fotografía. La composición indica que la fotografía forma parte del contacto y se elimina con él, excepto las imágenes protegidas.

```text
VistaBase <|-- Directorio
```

`Directorio` hereda de `VistaBase` la cabecera, el pie y la estructura común de presentación.

---

## 6. Trazabilidad con los archivos del proyecto

| Clase del diagrama | Archivo o función real | Evidencia |
| :--- | :--- | :--- |
| `VistaBase` | `includes/header.php`, `includes/footer.php` | Cabecera, navegación, mensajes flash y scripts compartidos. |
| `Directorio` | `index.php` | Consulta, búsqueda, tabla y estado vacío. |
| `NuevoContacto` | `crear.php` | Formulario de alta y previsualización con `FileReader`. |
| `Detalle` | `ver.php` | Ficha completa y enlaces `tel:` / `mailto:`. |
| `Edicion` | `editar.php` | Formulario precargado y foto actual. |
| `Confirmacion` | `eliminar.php` | Pantalla de advertencia y POST de borrado. |
| `AgendaController` | `index.php`, `guardar.php`, `actualizar.php`, `eliminar.php`, `ver.php` | Flujo procedimental de cada operación. |
| `ValidadorContacto` | `guardar.php`, `actualizar.php` | Validaciones de campos y de imagen. |
| `Resultado` | `$_SESSION['flash']`, `$_SESSION['errors']`, `$_SESSION['old_data']` | Transporte de mensajes y errores. |
| `Contacto` | Tabla `contactos` | Arreglos asociativos devueltos por PDO. |
| `Fotografia` | Columna `foto` y carpeta `archivos/` | Nombre, ruta, MIME y tamaño. |
| `ContactoDAO` | `prepare()` / `execute()` en los controladores | Operaciones CRUD con PDO. |
| `ConexionPDO` | `getDBConnection()` en `config/db.php` | Conexión única y configuración PDO. |
| `GestorFotografia` | `move_uploaded_file()`, `finfo`, `unlink()` | Validación y gestión física de archivos. |
| `Seguridad` | `e()`, `getCsrfToken()`, `validateCsrfToken()` | Escape de salida y protección CSRF. |
| `MensajeFlash` | `setFlash()`, `getFlash()` | Mensajes entre redirecciones. |

---

## 7. Trazabilidad con la base de datos

Tabla `contactos` del esquema `sql/schema.sql`:

| Columna SQL | Tipo | Atributo de `Contacto` | Observación |
| :--- | :--- | :--- | :--- |
| `id` | `INT AUTO_INCREMENT` | `id` | Clave primaria. |
| `nombre` | `VARCHAR(100)` | `nombre` | Obligatorio. |
| `apellido` | `VARCHAR(100)` | `apellido` | Obligatorio. |
| `telefono` | `VARCHAR(30)` | `telefono` | Obligatorio. |
| `foto` | `VARCHAR(255)` | `fotografia.nombreArchivo` | Nombre del archivo en `archivos/`. |
| `email` | `VARCHAR(150)` | `email` | Opcional. |
| `direccion` | `VARCHAR(255)` | `direccion` | Opcional. |
| `notas` | `TEXT` | `notas` | Opcional. |
| `fecha_registro` | `TIMESTAMP` | `fechaRegistro` | Valor automático. |

---

## 8. Trazabilidad con los casos de uso

| Caso de uso | Clases que participan |
| :--- | :--- |
| CU-01 Registrar contacto | `NuevoContacto`, `AgendaController`, `ValidadorContacto`, `GestorFotografia`, `Contacto`, `Fotografia`, `ContactoDAO`, `Resultado`, `MensajeFlash`. |
| CU-02 Consultar directorio | `Directorio`, `AgendaController`, `ContactoDAO`, `Contacto`, `Resultado`. |
| CU-03 Buscar contacto | `Directorio`, `AgendaController`, `ContactoDAO`, `Contacto`, `Seguridad`. |
| CU-04 Ver detalle | `Detalle`, `AgendaController`, `ContactoDAO`, `Contacto`, `Fotografia`. |
| CU-05 Actualizar contacto | `Edicion`, `AgendaController`, `ValidadorContacto`, `GestorFotografia`, `Contacto`, `ContactoDAO`, `Resultado`. |
| CU-06 Eliminar contacto | `Confirmacion`, `AgendaController`, `ContactoDAO`, `GestorFotografia`, `Seguridad`, `Contacto`. |
| CU-07 Gestionar fotografía | `GestorFotografia`, `Fotografia`, `Contacto`, `ValidadorContacto`. |
| CU-08 Validar formulario | `ValidadorContacto`, `Resultado`, `Contacto`, `Fotografia`. |
| CU-09 Confirmar eliminación | `Confirmacion`, `Seguridad`, `AgendaController`. |
| CU-10 Limpiar filtro | `Directorio`, `AgendaController`. |
| CU-11 Contactar por teléfono | `Detalle`, `Directorio`, `Contacto`. |
| CU-12 Enviar correo | `Detalle`, `Contacto`. |

> La especificación completa de cada caso de uso está en
> [`docs/casos-de-uso/DOCUMENTACION_CASOS_DE_USO.md`](../casos-de-uso/DOCUMENTACION_CASOS_DE_USO.md).

---

## 9. Requerimientos no funcionales reflejados en el diseño

| RNF | Cómo se refleja en el diagrama de clases |
| :--- | :--- |
| **RNF-01** Sentencias preparadas | `ContactoDAO` concentra el acceso a datos con PDO. |
| **RNF-02** Protección CSRF | `Seguridad` expone generación y validación de tokens. |
| **RNF-03** Escape de salida | `Seguridad.e()` y `VistaBase` para el renderizado seguro. |
| **RNF-04** Validación de imagen | `ValidadorContacto.validarImagen()` y `GestorFotografia.validar()`. |
| **RNF-05** Errores internos controlados | `Resultado` transporta mensajes públicos; los errores SQL se registran aparte. |
| **RNF-06** Interfaz responsiva | Las vistas heredan de `VistaBase` y usan Bootstrap 5.3. |
| **RNF-07** Compatibilidad PHP/MySQL | `ConexionPDO` configura PDO con `utf8mb4`. |
| **RNF-08** Permisos de `archivos/` | `GestorFotografia` encapsula el acceso al sistema de archivos. |
| **RNF-09** Nombres únicos de imagen | `Fotografia.nombreArchivo` se genera de forma única. |
| **RNF-10** Separación de responsabilidades | Paquetes de presentación, control, dominio e infraestructura. |
| **RNF-11** Configuración portable | `ConexionPDO` lee constantes `DB_*` desde variables de entorno. |
| **RNF-12** Rendimiento del listado | `ContactoDAO.listar()` y `buscar()` resuelven todo en una consulta. |
| **RNF-14** Imágenes protegidas | `Fotografia.esProtegida()` y `GestorFotografia.esImagenProtegida()`. |

---

## 10. Cómo renderizar el diagrama

### Línea de comandos

```bash
# Validar sintaxis
plantuml -checkonly docs/diagramas-clase/07-clases.puml

# Exportar a PNG
plantuml -tpng docs/diagramas-clase/07-clases.puml

# Exportar a SVG (recomendado para documentos)
plantuml -tsvg docs/diagramas-clase/07-clases.puml

# Exportar a PDF
plantuml -tpdf docs/diagramas-clase/07-clases.puml
```

### Visual Studio Code

1. Instalar la extensión **PlantUML** de jebbs.
2. Abrir `07-clases.puml`.
3. Pulsar `Alt + D` para previsualizar.
4. Usar **PlantUML: Export Current Diagram** para generar la imagen.

### Alternativa en línea

Subir el contenido del archivo a [https://www.plantuml.com/plantuml](https://www.plantuml.com/plantuml).

---

## 11. Checklist de la rúbrica

- [x] Las clases se obtuvieron de los sustantivos clave del dominio: contacto, fotografía, directorio, confirmación.
- [x] Cada clase tiene atributos coherentes con la base de datos y la interfaz.
- [x] Cada clase tiene métodos relacionados con los verbos de los casos de uso.
- [x] Se usan relaciones de **asociación**, **herencia** y **composición**.
- [x] Se declaran multiplicidades (`1`, `0..1`, `0..*`).
- [x] Cada clase se relaciona con un archivo o función real del proyecto.
- [x] El diagrama compila sin errores con PlantUML.
- [x] La documentación explica la naturaleza conceptual del modelo y la implementación procedimental.

---

## 12. Estructura de esta entrega

```text
docs/
├── casos-de-uso/
│   ├── DOCUMENTACION_CASOS_DE_USO.md
│   ├── 01-casos-uso-general.puml
│   ├── 02-casos-uso-interfaz.puml
│   ├── 03-casos-uso-interfaz-directorio.puml
│   ├── 04-casos-uso-interfaz-registro.puml
│   ├── 05-casos-uso-interfaz-detalle.puml
│   └── 06-casos-uso-interfaz-editar-eliminar.puml
└── diagramas-clase/
    ├── DOCUMENTACION_CLASES.md
    └── 07-clases.puml
```
