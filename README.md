# sprint7-final-project
Proyecto final - Anaisis de empresa telecomunicaciones S7
# Análisis de Clientes y Patrones de Uso en ConnectaTel

## Objetivo del proyecto

El objetivo de este proyecto es analizar el comportamiento de los usuarios de ConnectaTel mediante la integración de información demográfica, planes contratados y registros de uso del servicio. A partir del análisis exploratorio y la limpieza de los datos, se busca identificar segmentos de clientes, patrones de consumo y oportunidades para mejorar la oferta comercial de la empresa.

---

## Datasets utilizados

El proyecto utiliza tres conjuntos de datos:

- **plans.csv**
  - Catálogo de planes disponibles, incluyendo precios y beneficios.

- **users_latam.csv**
  - Información de los usuarios, como identificador, edad, ciudad, fecha de registro, plan contratado y fecha de cancelación del servicio.

- **usage.csv**
  - Registros de actividad de los usuarios, incluyendo llamadas, mensajes, duración de llamadas y longitud de mensajes.

---

## Etapas del análisis

El desarrollo del proyecto siguió las siguientes etapas:

1. **Carga de datos**
   - Importación de librerías.
   - Lectura de los archivos CSV.

2. **Exploración inicial**
   - Revisión de dimensiones.
   - Verificación de tipos de datos.
   - Identificación de valores nulos.

3. **Limpieza de datos**
   - Corrección de valores sentinels.
   - Conversión de variables de fecha.
   - Identificación y tratamiento de fechas fuera de rango.
   - Verificación del mecanismo de valores faltantes (MAR).

4. **Transformación de datos**
   - Agregación del consumo por usuario.
   - Integración de la información de uso con el perfil de los clientes.
   - Creación de variables derivadas para segmentación.

5. **Análisis exploratorio**
   - Estadísticos descriptivos.
   - Distribución de variables numéricas.
   - Análisis de variables categóricas.
   - Identificación de valores atípicos mediante boxplots.

6. **Segmentación de clientes**
   - Clasificación por grupo de edad.
   - Clasificación por nivel de uso.

7. **Conclusiones y recomendaciones**
   - Identificación de oportunidades de negocio.
   - Recomendaciones para optimizar la oferta de planes.

---

## Cómo ejecutar el notebook

1. Clonar o descargar el repositorio.

2. Colocar los archivos:

   - `plans.csv`
   - `users_latam.csv`
   - `usage.csv`

   dentro de la carpeta `/datasets/`.

3. Instalar las librerías necesarias:

```bash
pip install pandas matplotlib seaborn numpy
```

4. Ejecutar las celdas en orden, desde la carga de datos hasta las conclusiones.

---

## Guía de reproducción

Para reproducir completamente el análisis:

- Verificar que los archivos CSV se encuentren en la ruta correcta.
- Ejecutar todas las celdas del notebook de forma secuencial.
- Revisar los resultados obtenidos en cada etapa del análisis exploratorio.
- Comparar los gráficos, tablas estadísticas y segmentaciones con las conclusiones finales para validar los hallazgos.

El notebook genera automáticamente las transformaciones, visualizaciones y análisis necesarios para reproducir los resultados del proyecto.
