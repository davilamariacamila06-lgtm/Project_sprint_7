# Project_sprint_7
# Aplicación Web para Análisis de Datos de Vehículos (Streamlit)
Este proyecto consiste en una aplicación web desarrollada con Streamlit para visualizar y analizar un dataset de vehículos usados. Utiliza pandas para el manejo de datos y plotly-express para crear gráficos interactivos como histogramas y diagramas de dispersión. Hace parte del curso de análisis de datos y practica conceptos como entornos virtuales, EDA y despliegue de aplicaciones.
Opción B — Completa y clara

# Antes de ejecutar la aplicación asegúrate de tener instalado:
Python 3.10 o superior
pip actualizado
Un entorno virtual (venv o conda)
Git (opcional, solo si vas a clonar el repositorio)

# Generación de histogramas
Incluye un botón que permite crear un histograma interactivo utilizando Plotly Express. Este gráfico ayuda a explorar la distribución de variables como:
Kilometraje (odómetro)
Precio
Año del vehículo

# Gráfico de dispersión 
La aplicación también permite generar un gráfico de dispersión con un solo clic. Este tipo de gráfico es útil para analizar relaciones entre variables, por ejemplo:
Odómetro vs Precio
Año vs Precio

# Interacción mediante botones
La interfaz incluye botones que activan la creación de los gráficos. Esto:
Facilita la interacción del usuario
Permite ver los resultados en tiempo real
Ofrece gráficos completamente interactivos

# Lectura automática del archivo CSV
El archivo de datos se lee de manera automática cuando se ejecuta la aplicación, por lo que no se requiere ninguna configuración adicional del usuario

# Exploración de datos (EDA) básica
Esta herramienta está pensada como una introducción práctica al Análisis Exploratorio de Datos, permitiendo a los usuarios:
Identificar patrones
Visualizar tendencias
Comprender la forma en que se distribuyen las variables


# Requisitos del proyecto
El archivo requirements.txt contiene las librerías necesarias:
pandas
plotly_express
streamlit

# Instalación y configuración
Sigue estos pasos si quieres ejecutar el proyecto en tu equipo:
Clona el repositorio: git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
Crea un entorno virtual: python -m venv .venv
Activa el entorno virtual_ Windows: .venv\Scripts\activate
Instala las dependencias: pip install -r requirements.txt

# Cómo ejecutar la aplicación
Ejecuta este comando:streamlit run app.py
Streamlit abrirá la aplicación en tu navegador en: http://localhost:8501

# Estructura del proyecto
Project_sprint_7/
│── app.py               # Archivo principal de la aplicación
│── requirements.txt     # Dependencias del proyecto
│── vehicles_us.csv      # Archivo de datos (dataset)
│── README.md            # Documentación del proyecto
│
└── notebooks/
    └── EDA.ipynb        # Análisis Exploratorio de Datos
