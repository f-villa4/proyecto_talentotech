# Análisis de explotación de recursos naturales y distribución de regalías en Colombia

## Descripción del proyecto

Este proyecto analiza la relación entre la explotación de recursos naturales, la generación de regalías y la distribución de los recursos públicos en Colombia.

A partir de datos de producción minera e hidrocarburífera y de proyectos financiados mediante el Sistema General de Regalías (SGR), se desarrolla un análisis exploratorio para identificar patrones de concentración territorial, evolución de los ingresos y prioridades de inversión pública.

El estudio presta especial atención a tres sectores: Ciencia, Tecnología e Innovación; Minas y Energía; y Ambiente y Desarrollo Sostenible. El propósito es explorar la correspondencia entre la generación de recursos provenientes de actividades extractivas y su posterior asignación a proyectos de inversión.

El análisis fue desarrollado en Python mediante Google Colab, incorporando técnicas de procesamiento de datos, estadística descriptiva y visualización.

## Objetivos

### Objetivo general

Analizar la generación de regalías derivadas de la explotación de recursos naturales en Colombia y su relación con la distribución de los recursos del Sistema General de Regalías.

### Objetivos específicos

- Examinar la producción minera e hidrocarburífera y su distribución territorial.
- Identificar los principales departamentos y recursos naturales generadores de regalías y compensaciones.
- Analizar la evolución temporal de la producción y los ingresos asociados.
- Caracterizar la distribución de los proyectos financiados por el SGR según departamento, sector y estado de ejecución.
- Explorar la relación entre la generación de regalías y la inversión en proyectos de ambiente y desarrollo sostenible.

## Fuentes de datos

El proyecto integra información de diferentes fuentes institucionales:

| Fuente | Información |
|---|---|
| Agencia Nacional de Minería (ANM) | Volúmenes de explotación minera y pagos de regalías y compensaciones. |
| Información de producción de hidrocarburos | Producción y regalías por campo para los años 2019, 2020 y 2021. |
| Sistema General de Regalías (SGR) | Proyectos financiados, valores de inversión y características sectoriales. |
| Departamento Nacional de Planeación (DNP) | Información complementaria sobre las características y horizontes de ejecución de los proyectos. |

## Metodología

El análisis se desarrolla mediante las siguientes etapas:

1. **Recolección y exploración:** carga de los conjuntos de datos, inspección de sus dimensiones, variables y características.
2. **Limpieza y transformación:** preparación de los datos, tratamiento de variables y adecuación de estructuras para su posterior análisis.
3. **Análisis de explotación minera:** evaluación de los volúmenes de producción y de los valores de regalías y compensaciones por recurso natural, departamento y período.
4. **Análisis de hidrocarburos:** comparación de la producción de petróleo y gas, distribución territorial, evolución de regalías y comportamiento de los precios.
5. **Análisis de inversión pública:** caracterización de los proyectos financiados por el SGR según departamento, sector, valor de inversión y estado.
6. **Análisis comparativo:** exploración de las relaciones entre la generación de recursos extractivos y su distribución en proyectos de inversión pública.
7. **Visualización geográfica:** representación espacial de la producción gravable de hidrocarburos mediante mapas de calor interactivos.

## Principales resultados

Entre los resultados identificados en el análisis se encuentran:

- **Hidrocarburos:** el petróleo representa aproximadamente el 83,4 % del valor de las regalías analizadas. El departamento del Meta concentra el 51,1 % de la producción de petróleo, mientras que Casanare concentra el 62,7 % de la producción de gas.
- **Minería:** el carbón representa aproximadamente el 79,4 % del valor de las contraprestaciones mineras. Cesar concentra el 58,3 % de este valor, seguido de La Guajira y Antioquia.
- **Inversión pública:** el sector Transporte concentra aproximadamente el 32,3 % de la inversión analizada mediante los proyectos del SGR.
- **Distribución territorial:** se identifican diferencias entre los territorios que generan recursos provenientes de actividades extractivas y aquellos que reciben financiación para proyectos de inversión.
- **Ambiente y desarrollo sostenible:** se examina la participación de este sector en la inversión pública y su relación con los recursos generados por actividades extractivas.

Estos resultados corresponden a los conjuntos de datos y períodos estudiados y no deben interpretarse como indicadores de la situación actual.

## Tecnologías y herramientas

- **Python:** procesamiento y análisis de datos.
- **Google Colab:** entorno de desarrollo.
- **Pandas:** manipulación, limpieza y transformación de datos.
- **NumPy:** operaciones numéricas.
- **Matplotlib y Seaborn:** visualización estadística.
- **SciPy:** herramientas de análisis científico.
- **Scikit-learn:** herramientas de procesamiento y análisis de datos.
- **Folium:** elaboración de mapas interactivos.

## Estructura del repositorio

```text
proyecto_talentotech/
│
├── Proyecto_talentotech.ipynb
│
├── Produccion_y_Regalias_por_Campo_2019.csv
├── Produccion_y_Regalias_por_Campo_2020.csv
├── Produccion_y_Regalias_por_Campo_2021.csv
│
├── ANM_Vol_men_de_Explotaci_n_de_Minerales_Asociados_a_Pagos_de_Regal_as_20250404.csv
├── proyectos-financiados-SGR.csv
│
├── mapa_hidrocarburos (1).html
│
├── requirements.txt
└── README.md
```

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/f-villa4/proyecto_talentotech.git

cd proyecto_talentotech
```

### 2. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecutar el notebook

Abrir `Proyecto_talentotech.ipynb` en Google Colab o en un entorno Jupyter Notebook y ejecutar las celdas en orden.

El notebook descarga algunos conjuntos de datos directamente desde el repositorio y desde un recurso publicado en GitHub Releases, por lo que se requiere conexión a internet.

### 4. Consultar el mapa interactivo

Abrir el archivo HTML del mapa de hidrocarburos en un navegador web para explorar la distribución geográfica de la producción gravable de petróleo y gas.

## Autores

Karen Solar (karensohe33@gmail.com)

Claudia Buriticá (claudiaburi7@gmail.com)

Felipe Villa Velásquez (felipevillav4@gmail.com)

Proyecto desarrollado en el marco de Talentotech.
