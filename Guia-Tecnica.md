# Documentación Técnica

---

## Arquitectura del Sistema

El sistema sigue una arquitectura en capas:

Interfaz Gráfica (GUI)  
↓  
Motor ETL  
↓  
Base de Datos  
↓  
Tablero de Visualización  

---

## Reglas de Negocio

La lógica de filtrado y validación se encuentra centralizada en:

`src/utils/filters.py`

---

## Modelo de Datos

Se utiliza un esquema de estrella compuesto por:

- Tabla de hechos (Indicadores)
- Dimensiones:
  - Curso
  - Período
  - Programa
  - Docente

---

## Generación del Ejecutable

Requiere instalación de `pyinstaller`.

Comando de construcción:

`python build.py`

El ejecutable se genera en la carpeta `/dist`.