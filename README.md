# Sistema de Gestión - Gomería "El Puente"

Aplicación web desarrollada para la administración integral de la operatoria diaria de un taller mecánico / gomería orientado a flotas corporativas. Incluye emisión de órdenes de trabajo y remitos (OI y OIB), gestión de clientes y condiciones impositivas, 3 listas de precios simultáneas, seguimiento de cheques y cálculo automático de IVA.

Proyecto desarrollado para la materia **Programación 4** de la **Tecnicatura Superior en Programación (UTN)**.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Variables de entorno](#variables-de-entorno)
- [Requisitos previos](#requisitos-previos)
- [Instalación y puesta en marcha](#instalación-y-puesta-en-marcha)
- [Ejecución de Pruebas Automáticas](#ejecución-de-pruebas-automáticas)
- [Arquitectura y Buenas Prácticas](#arquitectura-y-buenas-prácticas)

---

## Funcionalidades

- **Inicio y Cierre de Caja Diaria (`/`, `/caja-diaria`):**
  - Tablero principal con métricas reales del mes y alertas de remitos pendientes y cheques próximos a vencer (`dashboard_service`).
  - Vista de **Cierre de Caja Diaria** por fecha con resumen de remitos del día (facturado, pagado y pendiente), cheques con vencimiento en la fecha y movimientos/gastos de gomeros.
  - Acceso directo al manual de usuario en PDF (`/manual`) desde el inicio.

- **Mataburros (Emisión de Remitos):**
  - Registro de órdenes de trabajo con soporte para comprobantes oficiales (**OI**) y adicionales (**OIB**).
  - Dos modalidades de carga: selección múltiple de tareas del tarifario con controles `+ / -` (L1, L2, L3 y cálculo de IVA 21%) o **carga directa por total final** en formato argentino (`1.250,50`) para remitos sin desglose de tareas.
  - Selector manual de fecha (por defecto la fecha del día actual, con soporte para registrar remitos pasados o diferidos).
  - Vinculación automática en tiempo real del cliente seleccionado con su lista de precios habitual (L1, L2, L3) y tipo de comprobante sugerido.
  - Estandarización y validación estricta: formato `XXXXX` (5 dígitos numéricos) para **OI** y `00XXXX` (`00` seguido de 4 dígitos) para **OIB**.
  - Tareas temporales: se cobran en un remito puntual sin incorporarlas al tarifario general.
  - **Vista imprimible** del remito (`/remito/<id>/imprimir`): comprobante formal en A4 con datos institucionales de la empresa, desglose de tareas, área de firmas, guardado directo como PDF desde el navegador y botón **Enviar por WhatsApp**.

- **Módulo de Clientes:**
  - Alta y consulta de empresas (Razón Social, CUIT con validación algorítmica de módulo 11 de AFIP, teléfono, email).
  - Asignación de condición impositiva (Con IVA / Sin IVA) y lista de precios habitual (1, 2 o 3).
  - Carga optimizada: muestra inicialmente las 6 empresas con mayor movimiento y permite localizar cualquier empresa mediante buscador en tiempo real (nombre, CUIT o teléfono).
  - Edición de datos de la empresa y ocultar / reactivar clientes sin borrar su historial.
  - **Unificación de clientes duplicados (solo admin):** traslada remitos, cheques y vehículos al cliente principal, conserva el nombre del duplicado como alias y completa solo datos faltantes sin pisar IVA ni lista de precios.
  - Validación de CUIT duplicado en tiempo real (API asíncrona `/clientes/validar-cuit`).
  - Historial detallado por empresa con navegación mensual por pestañas, paginación incremental de remitos (de a 10 registros manteniendo los totales completos) y exportación a Excel.

- **Precios y Tarifario:**
  - Lista de precios con 3 columnas diferenciadas por política comercial (`L1`, `L2`, `L3`) e importes en formato argentino.
  - Alta, edición y opción de **ocultar / reactivar tareas** sin perder el historial de remitos previos.
  - Actualización masiva desde Excel en la misma pantalla («Actualizar precios desde Excel»): modo comparación previa, creación de tareas nuevas y backup automático antes de modificar la base.

- **Historial General y Remitos:**
  - Tabla interactiva de remitos con paginación incremental (`/clientes/remitos-pagina`), ordenamiento dinámico por columnas y envío rápido por WhatsApp.
  - Despliegue en acordeón de los renglones de tareas realizadas por remito sin recargar la página.
  - Actualización del estado de cobro (`Aceptado` / `EN PROCESO` / `PAGADO`, con etiqueta visual **Aceptado** para pendientes iniciales) mediante peticiones asíncronas (`fetch` POST).
  - Carga opcional de foto del remito (JPG, PNG, GIF o WEBP, hasta 5 MB) con acceso protegido desde el detalle.
  - Exportación general por cliente a Excel, con una pestaña por mes y cálculo de Importe, IVA, Total y Saldo según la condición de IVA.
  - Exportación mensual a imagen PNG, incluyendo tareas, totales, estado y miniaturas disponibles.

- **Módulo de Cheques:**
  - Registro y seguimiento de cartera de cheques recibidos de clientes (número, banco emisor, cliente asociado por `id_cliente`, fecha de cobro e importe en formato argentino, sin fecha de emisión obligatoria).
  - Selector de cliente interactivo con búsqueda en tiempo real mediante **Choices.js**.
  - Control de estados: `Aceptado` (pendiente inicial), `Cobrado`, `Rechazado` y sugerencias automáticas de endosos previos.
  - Importación masiva desde Excel (`/cheques/importar`) con informe de resultados, creación automática de clientes nuevos con alias, detección de duplicados y backup previo automático.
  - Listado relacional con `LEFT JOIN clientes` para reflejar siempre la razón social canónica y resumen de cartera con cantidad total, pendientes e importe pendiente acumulado.

- **Módulo de Gomeros:**
  - Gestión de personal del taller: alta, edición, desactivación y **ficha individual por gomero** (`/gomeros/<id>`).
  - Control semanal de asistencia: registro de ausencias con descuento proporcional automático sobre el sueldo semanal y planilla semanal imprimible.
  - Registro, edición y eliminación de movimientos (adelantos, gastos, aguinaldo) por gomero y período, con importes en formato argentino y validación de tope semanal.
  - Gestión integral de **aguinaldos**: configuración por período (`AAAA-1` / `AAAA-2`), regla de sábado/domingo para adelantos de aguinaldo, registro/corrección/eliminación de pagos y planilla de aguinaldo imprimible.

- **Administración de Usuarios y Datos de Empresa (solo admin):**
  - Alta, edición y eliminación de usuarios con protección del último administrador activo, botón para mostrar/ocultar contraseña (`ver-contrasena.js`) y contraseña mínima de 8 caracteres.
  - Dos roles disponibles: `admin` (acceso total) y `usuario` (operador de mostrador).
  - Vista de datos comerciales de la empresa (`/empresa`) restringida a administradores.

- **Autenticación y Control de Acceso por Roles:**
  - Inicio y cierre de sesión seguro (`/login`, `/logout`) con contraseñas protegidas mediante hashing criptográfico con sal (`werkzeug.security`).
  - Decoradores `@login_requerido` y `@solo_admin` para proteger rutas contra accesos no autorizados.
  - Auditoría de eventos en `sistema.log` con usuario, rol y acción realizada.

- **Mantenimiento, Resguardo y Calidad:**
  - **Backup automático diario** al iniciar la app (`backup_service.py`) con rotación automática (conserva hasta 20 copias en `%APPDATA%\SG-Gomeria\backups` o `BACKUP_DIR`).
  - Resguardo manual bajo demanda (`/backup`, solo admin) en formato ZIP restaurable (`sg_gomeria.db` via SQLite Backup API + `fotos_remitos/...`).
  - Páginas de error personalizadas (`401`, `403`, `404` y `500`) con registro de eventos de auditoría en `sistema.log`.
  - Modo Milagritos 🧚 accesible vía sesión HTTP.
  - Scripts CLI de importación masiva con backup previo: clientes (`scripts/importar_clientes.py`), precios (`scripts/importar_precios.py`), cheques (`scripts/importar_cheques.py`) y remitos (`scripts/importar_remitos.py`).

---

## Tecnologías utilizadas

| Capa | Tecnología | Justificación |
|---|---|---|
| **Backend** | Python 3 + Flask 3.1 | Microframework ágil, modularizado con Blueprints. |
| **Base de Datos** | SQLite 3 | Motor relacional local, transaccional (ACID), con foreign keys activadas. |
| **Frontend** | HTML5 + Jinja2 | Herencia de plantillas modular (`base.html`), inyección global de contexto. |
| **Estilos** | CSS3 + Bootstrap 5.3 | Interfaz responsiva con componentes modernos y hojas CSS específicas. |
| **Interactividad** | JavaScript (ES6) | Asincronismo con `fetch`, manipulación del DOM y ordenamiento en cliente. |
| **Configuración** | `python-dotenv` | Separación estricta entre código fuente y variables de entorno (`.env`). |

---

## Estructura del proyecto

El proyecto implementa una arquitectura modular organizada en Blueprints y capas de soporte:

```
SG - Gomería/
│
├── app.py                      # Punto de entrada, filtros Jinja, configuración global y Blueprints
├── iniciar.bat                 # Lanzador de un solo clic para Windows (inicia servidor y abre navegador)
├── requirements.txt            # Dependencias principales del proyecto
├── requirements-import.txt     # Dependencias adicionales para scripts de importación
├── .env.example                # Plantilla de variables de entorno para desarrollo
├── .flake8                     # Configuración de auditoría de código PEP 8
├── .gitignore                  # Exclusión de archivos sensibles, logs, entornos y base de datos
├── README.md                   # Documentación técnica y guía de uso
│
├── config/                     # Configuración dinámica de la empresa (nombre, CUIT, dirección)
│   ├── empresa_loader.py       # Carga de datos institucionales (config/empresa.py local o ejemplo)
│   └── empresa_ejemplo.py      # Plantilla de referencia con valores de ejemplo
│
├── routes/                     # Controladores modularizados (Blueprints de Flask)
│   ├── auth.py                 # Login, logout y control de sesión
│   ├── general.py              # Inicio, caja diaria, empresa, manual PDF, acerca-de, salir y backups
│   ├── clientes.py             # Dashboard de empresas, historial, paginación, unificación y edición
│   ├── clientes_api.py         # API JSON liviana: validación de CUIT en tiempo real
│   ├── trabajos.py             # Mataburros (emisión de remitos), impresión y administración de precios
│   ├── exportaciones.py        # Descarga mensual de remitos en Excel e imagen
│   ├── cheques.py              # Cartera de cheques, importación desde Excel y cambios de estado
│   ├── gomeros.py              # Control semanal de asistencia, sueldos, ficha y aguinaldos
│   └── usuarios.py             # Administración de usuarios (solo admin)
│
├── utils/                      # Utilidades y funciones transversales
│   ├── seguridad.py            # Decoradores login_requerido, solo_admin y auditoría
│   ├── formateadores.py        # Validación CUIT, remitos OI/OIB, importes argentinos y parsers
│   ├── exportadores.py         # Generación de archivos XLSX y PNG
│   └── fotos.py                # Gestión de carga y acceso protegido a fotos de remitos
│
├── services/                   # Capa de servicios y lógica de negocio desacoplada
│   ├── trabajos_service.py     # Emisión, total directo, cálculo de IVA, edición y persistencia
│   ├── clientes_service.py     # Unificación de clientes duplicados y traslado de historial
│   ├── precios_service.py      # Importación web de precios desde Excel con comparación previa
│   ├── cheques_importacion_service.py # Orquestación de importación de cheques desde Excel
│   ├── archivos_excel.py       # Validación y backup compartido para importaciones Excel
│   ├── backup_service.py       # Backup consistente en ZIP (SQLite Backup API + fotos) y rotación
│   ├── exportaciones_service.py# Consulta y preparación de datos mensuales para exportar
│   ├── dashboard_service.py    # Métricas de inicio y cierre de caja diaria
│   └── gomeros_service.py      # Lógica de sueldos semanales, ausencias, movimientos y aguinaldos
│
├── database/                   # Persistencia y base de datos
│   ├── connection.py           # Conexión centralizada a SQLite (FK ON, row_factory)
│   ├── init_db.py              # Script DDL de inicialización y datos semilla
│   ├── datos_demo.sql          # Datos de demostración para evaluación
│   └── migraciones/
│       └── 001_indices_historial.sql # Índices de rendimiento para historial y consultas
│
├── scripts/                    # Utilidades de importación y administración
│   ├── importar_clientes.py    # Importador masivo de clientes desde Excel (con backup previo)
│   ├── importar_precios.py     # Importador de tarifario desde Excel (con validación de IVA)
│   ├── importar_cheques.py     # Importador de cheques desde Excel (con alias y detección de duplicados)
│   ├── importar_remitos.py     # Importador de remitos históricos
│   ├── generar_presentacion_pptx.py # Generador de presentación del proyecto
│   └── verificar_dependencias.py    # Verificación de librerías instaladas
│
├── templates/                  # Plantillas Jinja2
│   ├── base/
│   │   └── base.html           # Layout base compartido (Navbar, CDN Bootstrap, estilos)
│   ├── componentes/            # Fragmentos reutilizables (tabla/filas/paginación remitos, macros y modales gomeros)
│   ├── index.html              # Pantalla principal con métricas, alertas y acceso al manual
│   ├── caja_diaria.html        # Resumen y cierre de caja diaria
│   ├── mataburros.html         # Formulario de carga de trabajos (tareas o total directo)
│   ├── clientes.html           # Dashboard de empresas, unificación y tabla de remitos paginada
│   ├── historial-cliente.html  # Vista mensual consolidada por cliente
│   ├── precios.html            # Gestión de tarifas (L1, L2, L3), ocultar/reactivar e importación Excel
│   ├── cheques.html            # Cartera y seguimiento de cheques
│   ├── cheques_importacion.html# Informe de importación de cheques desde Excel
│   ├── gomeros.html            # Control semanal de asistencia, sueldos y aguinaldos
│   ├── gomero_ficha.html       # Ficha individual de gomero
│   ├── gomero_planilla_semana.html    # Planilla semanal imprimible
│   ├── gomero_planilla_aguinaldo.html # Planilla de aguinaldo imprimible
│   ├── usuarios.html           # Administración de usuarios del sistema
│   ├── empresa.html            # Datos comerciales de la empresa (solo admin)
│   ├── remito_imprimible.html  # Vista formal del remito para imprimir, PDF o WhatsApp
│   ├── login.html              # Inicio de sesión
│   ├── acerca-de.html          # Información del sistema
│   ├── salir.html              # Pantalla de confirmación de salida
│   └── error.html              # Vista unificada de errores HTTP (401, 403, 404, 500)
│
├── static/                     # Recursos estáticos
│   ├── css/                    # Hojas de estilo (estilos.css, cheques.css)
│   ├── js/                     # Scripts ES6 (clientes, mataburros, cheques, gomeros, importación, formatos, toasts, etc.)
│   └── logo.png                # Logo del taller
│
├── docs/                       # Manual de usuario en PDF, diagramas ER/casos de uso y documentación
│
└── tests/                      # Suite de pruebas automatizadas (181 tests en 17 módulos con unittest)
    ├── test_rutas.py               # Endpoints, seguridad, roles y navegación principal
    ├── test_trabajos_service.py    # Cálculo de tarifas, IVA, edición y persistencia de remitos
    ├── test_total_directo.py       # Remitos por total final, etiqueta Aceptado, cheques sin emisión y parsers
    ├── test_clientes.py            # Alta, edición y ocultar/reactivar clientes
    ├── test_clientes_ajax.py       # API de validación de CUIT en tiempo real
    ├── test_paginacion_clientes.py # Paginación de empresas/remitos y ruta del manual PDF
    ├── test_unificar_clientes.py   # Unificación de clientes duplicados y control de permisos
    ├── test_exportaciones.py       # Generación de archivos Excel y PNG
    ├── test_gomeros.py             # Asistencia, sueldos, movimientos, ficha, planillas y aguinaldos
    ├── test_importar_cheques.py    # Importación de cheques desde Excel y normalización de datos
    ├── test_importar_precios.py    # Núcleo de importación de precios desde Excel
    ├── test_importar_precios_web.py# Importación web de precios en /precios con comparación y backup
    ├── test_importes_argentinos.py # Carga y edición de importes con formato argentino
    ├── test_tareas_estado.py       # Ocultar y reactivar tareas en lista de precios
    ├── test_dashboard_service.py   # Métricas reales del tablero de inicio
    ├── test_ajustes_interfaz.py    # Ajustes de UI (ojito de contraseña, manual en inicio, gomeros)
    ├── test_usuarios.py            # Administración de usuarios y protección del último admin
    └── support.py                  # Utilidades compartidas de testing
```

---

## Variables de entorno

Se incluye un archivo `.env.example` de referencia con la configuración mínima:

| Variable | Descripción | Valor sugerido |
|---|---|---|
| `SECRET_KEY` | Clave criptográfica para firmas de sesión Flask | Cadena aleatoria segura en producción |
| `DATABASE_PATH` | Ruta al archivo de base de datos SQLite | `sg_gomeria.db` |
| `FLASK_DEBUG` | Modo depuración (`True` para desarrollo, `False` en producción) | `False` |
| `BACKUP_DIR` *(opcional)* | Carpeta personalizada para copias de respaldo ZIP | `%APPDATA%\SG-Gomeria\backups` |
| `UPLOAD_DIR` *(opcional)* | Carpeta raíz para fotos de remitos adjuntas | `uploads` |

---

## Requisitos previos

- **Python 3.10 o superior** ([python.org](https://www.python.org/))
- **Git** ([git-scm.com](https://git-scm.com/))
- Navegador web moderno (Chrome, Edge, Firefox, Brave)

---

## Instalación y puesta en marcha

### 1. Clonar el repositorio
```bash
git clone https://github.com/Tachi-GM/sg-gomeria.git
cd "sg-gomeria"
```

### 2. Crear y activar el entorno virtual
En Windows (PowerShell / CMD):
```bash
python -m venv venv
venv\Scripts\activate
```
En Linux / macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar las dependencias
```bash
pip install -r requirements.txt
```

### 4. Configurar las variables de entorno
```powershell
Copy-Item .env.example .env     # PowerShell
copy .env.example .env          # CMD
cp .env.example .env            # Bash
```

### 5. Inicializar la base de datos
```bash
python database/init_db.py
```
*Crea la base de datos `sg_gomeria.db` con todas sus tablas, restricciones y usuarios iniciales si aún no existen.*

### 6. Ejecución del sistema

#### Modo uso diario (Windows):
Hacer doble clic sobre el archivo **`iniciar.bat`**.
Este script activa automáticamente el entorno virtual, levanta el servidor Flask y abre el navegador predeterminado directamente en la pantalla de inicio de sesión (`http://127.0.0.1:5000/login`).

> Se puede crear un acceso directo en el Escritorio apuntando a `iniciar.bat` y cambiarle el icono para que funcione exactamente como un programa de escritorio tradicional, evitando la necesidad de abrir terminales o escribir comandos manuales.

#### Modo manual / desarrollo:
```bash
python app.py
```
Y luego abrir en el navegador: **http://127.0.0.1:5000/login**

---

## Ejecución de Pruebas y Calidad de Código

El proyecto cuenta con **181 pruebas automatizadas** distribuidas en **17 módulos** de test, desarrolladas con el módulo nativo `unittest` de Python, y alcanza un **88% de cobertura de código** (`4999` sentencias totales):

### 1. Ejecutar las pruebas
```bash
python -m unittest discover tests
```

Salida esperada:
```
Ran 181 tests in ~5s
OK
```

### 2. Medir cobertura con Coverage
```bash
coverage run -m unittest discover tests
coverage report -m
coverage html
```

### 3. Estándares de calidad y formato (Black y Flake8)
- **Formateo automático de código con Black:**
  ```bash
  black .
  ```
- **Auditoría de estilo y errores con Flake8:**
  ```bash
  flake8 . --count --statistics
  ```

---

## Arquitectura y Buenas Prácticas

1. **Modularización con Blueprints:** Rutas separadas por dominio funcional (`auth`, `clientes`, `clientes_api`, `trabajos`, `cheques`, `gomeros`, `exportaciones`, `usuarios`, `general`) en lugar de concentrar toda la aplicación en un único archivo.
2. **Capa de Servicios (`services/`):** Desacoplamiento estricto entre los controladores HTTP y la lógica comercial (`trabajos_service.py`, `clientes_service.py`, `gomeros_service.py`, `precios_service.py`, `cheques_importacion_service.py`, `dashboard_service.py`, `exportaciones_service.py`, `backup_service.py`).
3. **Separación de Persistencia y Conexiones:** Conexión centralizada en `database/connection.py`, garantizando conexiones de vida corta y cierre explícito tras cada operación.
4. **Integridad Referencial y Transacciones:** Claves foráneas activas (`PRAGMA foreign_keys = ON`), `id_cliente NOT NULL` en cheques y transacciones atómicas para operaciones compuestas (cabecera y renglones de tareas, unificación de clientes, importaciones masivas).
5. **Seguridad y Respaldo:** Contraseñas hasheadas con `werkzeug.security`, variables sensibles aisladas en `.env`, datos comerciales en `config/empresa.py` excluidos en `.gitignore`, y respaldo automático diario con rotación en ZIP via SQLite Backup API.
