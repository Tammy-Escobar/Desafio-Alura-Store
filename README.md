# 🏬 Desafío Alura Store: Análisis de Rendimiento y Decisión Estratégica

## 📌 Propósito del Análisis
Este proyecto tiene como objetivo principal evaluar el rendimiento comercial de cuatro sucursales de "Alura Store". A través de la manipulación y análisis de datos utilizando Python y Pandas, se busca proveer una base empírica para ayudar al Señor Juan a tomar una decisión estratégica de desinversión: identificar y seleccionar la tienda con menor desempeño (menor lucro) para su posterior venta, permitiendo así liberar capital para la inversión en un nuevo modelo de negocio.

## 📂 Estructura del Proyecto y Organización de Archivos
El proyecto está estructurado de la siguiente manera, siguiendo el flujo de trabajo establecido mediante Trello y GitHub:
```
📁 Alura-Store-Analysis/
│
├── 📄 AluraStoreLatam.ipynb      # Cuaderno principal de Google Colab con el análisis en Python.
├── 📄 README.md                  # Documentación principal del proyecto (este archivo).
│
└── 📁 base-de-datos-challenge1-latam/  # Carpeta con los datasets originales (archivos CSV).
    ├── 📄 tienda_1 .csv          # Datos de ventas, clientes y logística de la Tienda 1.
    ├── 📄 tienda_2.csv           # Datos de ventas, clientes y logística de la Tienda 2.
    ├── 📄 tienda_3.csv           # Datos de ventas, clientes y logística de la Tienda 3.
    └── 📄 tienda_4.csv           # Datos de ventas, clientes y logística de la Tienda 4.
```

## 📊 Insights Obtenidos (Hallazgos Clave)
El análisis cruzado de las cinco dimensiones evaluadas arrojó los siguientes insights determinantes:
1. **Facturación Total (Criterio de Lucro)**: La Tienda 4 es la unidad con menor volumen de ingresos ($1,038,375,700.00 COP), presentando una brecha negativa de más de $112 millones respecto a la tienda líder (Tienda 1).
2. **Tendencia de Consumo Uniforme**: La categoría "Muebles" es consistentemente la más popular en las cuatro sucursales. El bajo rendimiento de la Tienda 4 no se debe a un catálogo desalineado con el mercado general.
3. **Paradoja de Eficiencia vs. Ingresos**: A pesar de que la Tienda 4 ostenta el Costo Promedio de Envío más bajo ($23,459.46) de todo el grupo, no logra capitalizar esta ventaja logística para escalar su facturación bruta.
4. **Calidad y Reputación**: La satisfacción del cliente en la Tienda 4 (4.00 / 5.00 estrellas) supera incluso a la tienda de mayor facturación. Esto indica que la pérdida de ingresos está ligada a un problema de volumen o conversión, no de reputación o calidad del producto.

## 🎯 Conclusión Estratégica: Se recomienda al Señor Juan proceder con la venta de la Tienda 4.
### 🚀 Instrucciones para Ejecutar el Notebook
Para reproducir este análisis y verificar los hallazgos en Google Colab, sigue estos pasos:
1. **Clonar el repositorio**:
```
git clone [https://github.com/tu-usuario/Alura-Store-Analysis.git](https://github.com/tu-usuario/Alura-Store-Analysis.git)
```
(Reemplaza la URL con el enlace real a tu repositorio de GitHub).
2. **Abrir en Google Colab**:
- Ve a Google Colab.
- Selecciona Archivo -> Subir notebook.
- Carga el archivo AluraStoreLatam.ipynb descargado en el paso anterior.
3. **Cargar los Datos (Paso Crítico)**:
- En Colab, abre el panel lateral izquierdo haciendo clic en el icono de Carpeta (Archivos).
- Haz clic en el icono de Subir al almacenamiento de sesión (hoja con flecha hacia arriba).
- Selecciona y sube los cuatro archivos CSV (tienda_1 .csv, tienda_2.csv, tienda_3.csv, tienda_4.csv) extraídos de la carpeta base-de-datos-challenge1-latam.
- Nota: Asegúrate de que los nombres de los archivos coincidan exactamente, incluyendo el espacio en tienda_1 .csv.
4. **Ejecutar el Código**:
- En la barra de menú superior de Colab, ve a Entorno de ejecución y selecciona Ejecutar todas.
- Alternativamente, puedes ejecutar cada celda de código manualmente usando Shift + Enter.
