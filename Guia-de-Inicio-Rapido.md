# Guía de Inicio Rápido

## Requisitos Previos

- Sistema operativo Windows 64-bit
- Conexión estable a internet
- Archivos obligatorios en la misma carpeta:
  - `app.exe`
  - `config.ini`
  - `bdd.env`

> ⚠ El archivo `bdd.env` contiene credenciales sensibles y no debe compartirse.

---

## Instalación

1. Descargar el archivo `.zip` desde la sección Releases del repositorio.
2. Extraer el contenido en una carpeta local.
3. Verificar que los tres archivos estén en la misma carpeta.

---

## Configuración Inicial

El archivo `config.ini` contiene parámetros de configuración.  
Solo debe modificarse si es necesario actualizar el token de Moodle.

Las fechas del análisis se configuran directamente desde la aplicación.

---

## Primera Ejecución

1. Ejecutar `app.exe`.
2. Seleccionar el rango de fechas desde el calendario.
3. Presionar **INICIAR**.
4. Esperar que el proceso ETL finalice.

Durante la ejecución el sistema:

- Extrae los cursos desde Moodle.
- Aplica filtros de calidad.
- Limpia y estandariza datos.
- Carga la información validada en la base de datos.