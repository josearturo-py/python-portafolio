# Proyecto de Análisis de Ventas e Inventario con Python

## 1. Introducción

Este proyecto busca construir un sistema modular en **Python** para analizar datos de ventas, controlar inventarios y practicar técnicas básicas de **Machine Learning**.  

Ser parte de un dataset ficticio con información de:

- **Ventas**  
- **Clientes**  
- **Productos**  

Además, se incluyen campos relacionados con inventario como **ExistenciasAlmacén** y **StockMínimo**, lo que permite enriquecer el análisis y simular escenarios de gestión empresarial.  

El propósito principal es servir como **guía de aprendizaje** y como un **portafolio práctico**, documentando cada paso del proceso de desarrollo y análisis.


## 2. Objetivos
- Implementar un modelo relacional simple con tres tablas principales.
- Desarrollar funciones de análisis exploratorio de ventas.
- Crear un módulo de inventario con alertas de stock.
- Practicar modelos básicos de ML (clasificación y regresión).
- Documentar todo el proceso como guía de aprendizaje y portafolio.


## 3. Estructura del Proyecto

```text
Proyecto_VentasR2/
├── main.py                  # Punto de entrada principal
├── data/                    # Archivos CSV/Excel
│   ├── ventas.csv
│   ├── clientes.csv
│   └── productos.csv
├── modules/                 # Módulos de Python
│   ├── load_data.py         # Carga y limpieza de datos
│   ├── analysis.py          # Estadísticas y análisis exploratorio
│   ├── inventory.py         # Funciones de inventario
│   ├── ml_models.py         # Modelos de Machine Learning
│   └── utils.py             # Funciones auxiliares
├── docs/                    # Documentación
└── proyecto_ventasR2.md
```


## 4. Fases de Desarrollo

### Fase 1: Preparación de datos
- Cargar tablas con Pandas.
- Validar tipos de datos (fechas, numéricos).
- Unir tablas con `merge`.

### Fase 2: Análisis exploratorio
- Ventas totales por mes.
- Productos más vendidos.
- Gráficos con Matplotlib/Seaborn (categorías, regiones, tendencias).

### Fase 3: Inventario
- Campos: `ExistenciasAlmacen`, `StockMínimo`.
- Función de alerta:
  
  ```python
  def alerta_stock(df):
      return df[df["ExistenciasAlmacen"] < df["StockMínimo"]]
  ```

Reporte de productos en riesgo.

### Fase 4: Machine Learning

Clasificación: segmentar clientes (ej. por segmento o región).

Regresión: predecir ventas futuras de un producto.

Librerías: scikit-learn, Pandas, NumPy.

### Fase 5: Presentación
Exportar resultados a CSV/Excel.

Opcional: entorno gráfico interactivo con Streamlit.

## 5. Dataset

### Tabla Ventas
- IDVenta  
- FechaVenta  
- ClienteID  
- ProductoID  
- Cantidad  
- PrecioUnitario  
- TotalVenta

### Tabla Clientes
- ClienteID
- Nombre
- Segmento
- Edad
- Región

### Tabla Productos
- ProductoID
- Nombre
- CategoriaProducto
- SubcategoriaProducto
- PrecioUnitario
- ExistenciasAlmacen
- StockMínimo

## 6. Diagrama de Flujo (Inventario)

```Mermaid
flowchart TD
    A[Inicio] --> B{Existencias < StockMínimo?}
    B -->|Sí| C[Generar alerta de reorden]
    B -->|No| D[Continuar sin acción]
    C --> E[Fin]
    D --> E[Fin]
```

## 7. Conclusiones

El proyecto **Proyecto_VentasR2** representa un ejercicio práctico de integración entre análisis de datos, control de inventarios y aplicación de técnicas básicas de **Machine Learning**.  

A través de su estructura modular se logra:
- Mantener un código organizado y escalable.  
- Facilitar la incorporación de nuevos módulos o funciones.  
- Documentar cada paso como parte de un portafolio profesional.  

Este trabajo no solo permite practicar conceptos técnicos de **Python, Pandas y ML**, sino que también sirve como una guía de referencia para futuros proyectos de análisis empresarial.  

En conclusión, el proyecto aporta valor como:
- **Herramienta de aprendizaje** para reforzar habilidades en programación y análisis de datos.  
- **Portafolio demostrativo** que refleja buenas prácticas de organización y documentación.  
- **Base inicial** para expandir hacia proyectos más complejos de predicción y optimización de ventas e inventarios.  


## 8. Próximos pasos

- **Implementar `load_data.py`**  
  - Crear funciones para cargar las tablas de Ventas, Clientes y Productos desde archivos CSV/Excel usando Pandas.  
  - Validar tipos de datos (fechas, numéricos).  
  - Manejar valores nulos o inconsistentes.  
  - Unir las tablas en un dataset enriquecido con `merge`.  

- **Crear funciones de análisis en `analysis.py`**  
  - Desarrollar estadísticas descriptivas y visualizaciones:  
    - Ventas totales por mes y por región.  
    - Productos más vendidos.  
    - Gráficos con Matplotlib/Seaborn para tendencias y comparaciones.  

- **Desarrollar módulo de inventario en `inventory.py`**  
  - Implementar funciones que detecten productos en riesgo de quiebre de stock:  
    - Comparar `ExistenciasAlmacen` vs `StockMínimo`.  
    - Generar reportes de productos que requieren reabastecimiento.  
    - Opcional: simular escenarios de inventario.  

- **Documentar resultados en este archivo (`proyecto_ventasR2.md`)**  
  - Registrar cada avance:  
    - Código implementado.  
    - Resultados obtenidos.  
    - Capturas de gráficos o tablas relevantes.  


