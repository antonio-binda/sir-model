# Modelo SIR – Simulación de propagación de enfermedades

Este repositorio contiene el código fuente y la documentación de un **modelo SIR** (Susceptible–Infectado–Recuperado) desarrollado como parte de mis estudios en Jala University.  El proyecto simula la propagación de enfermedades infecciosas en una población y permite visualizar cómo parámetros como la tasa de contagio o de recuperación afectan la dinámica del brote.

## 🧪 Descripción del Proyecto

El modelo SIR divide a la población en tres compartimentos:

1. **Susceptibles (S)** – Personas que pueden contraer la enfermedad.
2. **Infectados (I)** – Personas que tienen la enfermedad y pueden contagiar.
3. **Recuperados (R)** – Personas que ya no contagian (recuperadas o inmunes).

La simulación parte de un conjunto inicial de individuos en cada categoría y utiliza una serie de ecuaciones diferenciales para calcular la evolución en el tiempo.  Se implementa en **Python**, y se acompaña de visualizaciones en **Matplotlib** que permiten observar las curvas de S, I y R.

### Funcionalidades

- Configurar parámetros como el tamaño de la población, la tasa de transmisión (β) y la tasa de recuperación (γ).
- Ejecutar simulaciones en pasos discretos y obtener métricas clave (pico de contagios, duración del brote, etc.).
- Generar gráficas en tiempo real que muestran la evolución de S, I y R.
- Exportar resultados a archivos CSV para su análisis posterior.

### Estructura del Repositorio

- `src/` – Scripts de Python para la simulación y visualización.
- `data/` – Archivos de entrada y datos de ejemplo.
- `reports/` – Pósters y documentos relacionados (ES/EN) provenientes de la presentación del proyecto.
- `README.md` – Este documento.

### Requisitos

Para ejecutar el proyecto se recomienda tener instalado Python 3.8 o superior.  Las dependencias se encuentran en `requirements.txt` e incluyen:

```
matplotlib
numpy
pandas
```

### Uso

Clona este repositorio y ejecuta el script principal:

```bash
git clone https://github.com/antonio-binda/sir-model.git
cd sir-model
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python src/sir_simulation.py --beta 0.3 --gamma 0.1 --population 1000 --initial_infected 5
```

Los parámetros son personalizables a través de la línea de comandos.  Tras la ejecución, se generará una gráfica y se guardarán archivos de resultados en la carpeta `output/`.

### Documentación Adicional

Este proyecto fue presentado en una **conferencia de Matemáticas** el 18 de junio de 2025 y recibió el reconocimiento a **Mejor Proyecto**.  En la carpeta `reports/` encontrarás los pósters en español e inglés usados durante la exposición, así como la carta y certificado del **Dean’s List – Term I 2025**.

### Contribuciones

Se aceptan pull requests y sugerencias.  Si deseas reproducir este modelo en otra área (por ejemplo, epidemiología en redes), no dudes en abrir un issue.

### Licencia

Este proyecto está distribuido bajo la **licencia MIT**.  Consulta el archivo `LICENSE` para más detalles.

### Autor

Desarrollado por **Antonio Marcos Binda**.  Estudiante de Ingeniería de Software con interés en simulaciones matemáticas y visualización de datos.  Contacto: `bndistudio.official@gmail.com` o a través de [LinkedIn](https://www.linkedin.com/in/antonio-binda).
