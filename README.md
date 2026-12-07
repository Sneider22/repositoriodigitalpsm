<div align="center" style="margin-bottom: 20px;">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=008080&height=200&section=header&text=Repositorio%20Digital%20PSM&fontSize=50&fontColor=ffffff&animation=fadeIn" />

  <h1 align="center">🎓 Repositorio Digital PSM 🏢</h1>

  <p align="center">
    <strong>Plataforma diseñada para centralizar, preservar y difundir el conocimiento académico generado por la comunidad del <em>Politécnico Santiago Mariño</em>.</strong>
    <br />
    <em>Trabajo de Grado - Ingeniería de Sistemas</em>
  </p>

  <p align="center">
    <a href="https://reactjs.org/">
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    </a>
    <a href="https://vitejs.dev/">
      <img src="https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite" />
    </a>
        <a href="https://tailwindcss.com/">
      <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
    </a>
    <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">
      <img src="https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
    </a>
    <a href="https://supabase.com/">
      <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
    </a>
    <a href="https://www.postgresql.org/">
      <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    </a>
  </p>
</div>

---

## Visión General
Este sistema permite a los estudiantes registrar sus proyectos de grado, pasantías y trabajos de investigación y consultar los de sus compañeros, con un proceso de revisión previo a la publicación.

## Stack Tecnológico
- **Frontend:** React 18 con Vite.
- **Estilos:** Tailwind CSS, con diseño adaptable y modo oscuro.
- **Iconos:** Lucide React.
- **Backend:** Supabase (PostgreSQL y autenticación) para la gestión de sesiones y el almacenamiento de datos.
- **Navegación:** React Router v6.

---

## Sistema Experto: El Índice de Relevancia Académica (IRA)

El componente central del sistema es el **motor de inferencia**, que calcula el *IRA*: un índice que ordena los proyectos mediante un modelo de suma ponderada (*Weighted Sum Model*).

### Fórmula
```math
IRA = (Wt \times T) + (Wp \times P) + (Wv \times V) + (Ws \times S) + (Wk \times K)
```

### Ponderación de Variables
Cada factor del proyecto es normalizado a una escala del 0 a 100 y multiplicado por su peso:

- 📊 **( T ) Rigor (30%):** Basado en la jerarquía documental.
- 📈 **( P ) Impacto (25%):** Basado en descargas, con mayor peso, y en visualizaciones.
- ⏳ **( V ) Recencia (15%):** Penalización estandarizada por años de antigüedad.
- 🎓 **( S ) Afinidad (15%):** Según el semestre del responsable.
- 🧠 **( K ) Coincidencia Semántica (15%):** Coincidencia aproximada (*fuzzy matching*) con diccionarios técnicos de cada carrera de ingeniería.

*El índice también penaliza las descripciones vacías o de bajo esfuerzo.*

---

## Características Principales

### 1. Autenticación y roles
- Gestión de roles (Estudiante / Administrador).
- Perfil del usuario visible en la barra de navegación.

### 2. Exploración de proyectos
- Ordenamiento de los proyectos según el **IRA**.
- Filtros por carrera, semestre, sede y tipo de proyecto.
- Tarjetas con los datos principales de cada proyecto y su puntaje.

### 3. Detalle de cada proyecto
- Galería de imágenes con vista ampliada.
- Sección de archivos con descarga directa.
- Diseño adaptado a teléfono y escritorio.

### 4. Moderación
- Panel en el que el administrador revisa y aprueba cada entrega antes de su publicación.
- Indicadores de advertencia generados por el motor de inferencia.

---

## Capturas

<table>
  <tr>
    <td width="50%"><img src="public/screenshots/inicio.jpg" alt="Pantalla de inicio" /></td>
    <td width="50%"><img src="public/screenshots/repositorios.jpg" alt="Repositorio ordenado por el IRA" /></td>
  </tr>
  <tr>
    <td align="center">Pantalla de inicio</td>
    <td align="center">Repositorio ordenado por el IRA</td>
  </tr>
  <tr>
    <td width="50%"><img src="public/screenshots/detalle1.jpg" alt="Ficha del proyecto" /></td>
    <td width="50%"><img src="public/screenshots/detalle2.jpg" alt="Anexos del proyecto" /></td>
  </tr>
  <tr>
    <td align="center">Ficha del proyecto</td>
    <td align="center">Anexos y vista previa de archivos</td>
  </tr>
</table>

---

## Cualidades Técnicas
- **Diseño:** estilo *glassmorphism*, con modo claro y oscuro.
- **Sesiones:** gestionadas de forma centralizada mediante `AuthContext`.
- **Separación de la lógica:** el motor de inferencia vive en `expertSystem.js`, independiente de las vistas de React.

## Estructura del proyecto

<details>
<summary><b>Ver estructura de carpetas</b></summary>

```
repositoriodigitalpsm/
├── public/
│   └── screenshots/            Capturas utilizadas en este documento
├── src/
│   ├── components/
│   │   ├── home/               Secciones informativas de la página de inicio
│   │   ├── layout/             Barra de navegación y pie de página
│   │   └── repository/         Tarjeta de proyecto y formulario de carga
│   ├── context/
│   │   └── AuthContext.jsx     Sesión del usuario y control de roles
│   ├── data/
│   │   └── mockProjects.js     Proyectos de ejemplo
│   ├── hooks/
│   │   └── useTheme.js         Cambio entre modo claro y oscuro
│   ├── lib/
│   │   └── supabase.js         Conexión con Supabase
│   ├── pages/                  Vistas de la aplicación: inicio, autenticación,
│   │                           repositorio, detalle de proyecto, mis proyectos,
│   │                           información y panel de administración
│   ├── utils/
│   │   └── expertSystem.js     Motor de inferencia y cálculo del IRA
│   ├── App.jsx                 Rutas y composición general
│   ├── main.jsx                Punto de entrada de la aplicación
│   └── index.css               Estilos globales
├── index.html
├── package.json
├── tailwind.config.js
├── vercel.json
└── vite.config.js
```

</details>

---

## Autor

Desarrollado por **Sneider Araque**.

[![GitHub](https://img.shields.io/badge/GitHub-Sneider22-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sneider22)

<div align="center">
  <br/>
  <p>© 2026-1 - Repositorio Digital PSM. Todos los derechos reservados</p>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=008080&height=100&section=footer" />
</div>
