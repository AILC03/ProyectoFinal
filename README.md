<div align="center">

# Calculadora Numérica

**Aplicación web académica para resolver ecuaciones y explorar métodos numéricos.**

<img src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/JavaScript-A16207?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
<img src="https://img.shields.io/badge/math.js-475569?style=flat-square" alt="math.js">
<img src="https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router">
<img src="https://img.shields.io/badge/Proyecto%20acad%C3%A9mico-64748B?style=flat-square" alt="Proyecto académico">

[Métodos](#métodos-numéricos) · [Funcionamiento](#funcionamiento) · [Instalación](#instalación) · [Tecnologías](#tecnologías)

</div>

---

## Acerca del proyecto

Calculadora interactiva que reúne cinco métodos numéricos. Permite introducir ecuaciones y parámetros, calcular aproximaciones y consultar resultados por iteración para comprender el proceso de convergencia.

## Métodos numéricos

| Método | Aplicación | Ruta |
| --- | --- | --- |
| Bisección | Aproximación de raíces en un intervalo | `/biseccion` |
| Punto fijo | Aproximación mediante iteración de una función | `/punto-fijo` |
| Falsa posición | Aproximación de raíces por interpolación | `/falsa-posicion` |
| Newton-Raphson | Aproximación de raíces mediante derivadas | `/newton-raphson` |
| Gauss-Seidel | Solución iterativa de un sistema de tres ecuaciones | `/Gauss-seidel` |

## Funcionamiento

```mermaid
flowchart LR
  A[Seleccionar método] --> B[Introducir ecuaciones y parámetros]
  B --> C[Ejecutar cálculo]
  C --> D[Resultados por iteración]
```

- Formularios específicos por método.
- Control de tolerancia y límite de iteraciones.
- Tablas de resultados y error aproximado.
- Medición del tiempo de ejecución, por ejemplo en bisección y Gauss-Seidel.
- Visualización gráfica con GeoGebra en el método de bisección.

> [!NOTE]
> Herramienta de aprendizaje; la convergencia depende del método, la ecuación y los valores iniciales. No sustituye una comprobación matemática del resultado.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| React | Interfaz de usuario |
| JavaScript | Implementación de algoritmos |
| math.js | Evaluación de expresiones matemáticas |
| React Router | Navegación entre métodos |
| Create React App | Configuración original del proyecto |

## Estructura

```text
src/
├── App.js                 # Rutas de la aplicación
├── pages/home.jsx         # Selección de método
└── components/           # Métodos y componentes de resultados
```

## Instalación

Requisitos: Git, Node.js y npm.

```bash
git clone https://github.com/AILC03/ProyectoFinal.git
cd ProyectoFinal
npm install
npm start
```

Abre la aplicación en `http://localhost:3000`.

## Comandos disponibles

| Comando | Acción |
| --- | --- |
| `npm start` | Ejecutar en desarrollo |
| `npm test` | Ejecutar el entorno de pruebas |
| `npm run build` | Generar archivos de producción en `build/` |

El proyecto conserva su configuración original de Create React App. Consulta su [documentación](https://github.com/facebook/create-react-app) para detalles técnicos.

## Repositorio

**Ángel Iván López Calvillo** · [GitHub](https://github.com/AILC03)
