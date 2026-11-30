# 🌱 Campesinos Forjadores de Paz (CFP)

### Landing Page Institucional | AGUABONITA, Cundinamarca, Colombia

<div align="center">

**Una experiencia web interactiva para visibilizar los proyectos, las iniciativas y el trabajo de las comunidades campesinas de la región del Sumapaz.**

[![Astro](https://img.shields.io/badge/Astro-Framework-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![GSAP](https://img.shields.io/badge/GSAP-Animations-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://gsap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-Styles-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)

</div>

---

## 📖 Sobre el proyecto

**Campesinos Forjadores de Paz (CFP)** es una landing page institucional desarrollada para fortalecer la presencia digital y visibilizar el trabajo de una asociación rural ubicada en **AGUABONITA, Cundinamarca, Colombia**, en la región del Sumapaz.

La asociación está conformada principalmente por mujeres rurales y productores agropecuarios que trabajan por el fortalecimiento de la calidad de vida del campesinado, el desarrollo de proyectos productivos y el crecimiento de las comunidades rurales.

El proyecto busca transmitir su identidad, presentar sus iniciativas, compartir sus avances y acercar la asociación a nuevas oportunidades de colaboración.

### 🎯 Objetivo

Desarrollar una experiencia web moderna, interactiva y adaptable a diferentes dispositivos que permita comunicar la identidad de CFP, destacar sus proyectos agrícolas y facilitar el acceso a su información institucional.

---

## ✨ Características principales

### 🌄 1. Presentación visual interactiva

- Sección principal con contenido institucional e imágenes representativas de la asociación.
- Animaciones de entrada y aparición progresiva de elementos.
- Efectos visuales desarrollados con GSAP.
- Adaptación de la presentación a diferentes tamaños de pantalla.

### 🧭 2. Navegación flotante adaptativa

- Barra de navegación con efecto Glassmorphism.
- Desplazamiento suave entre secciones mediante GSAP ScrollToPlugin.
- Menú desplegable adaptable a dispositivos móviles.
- Navegación dinámica según la sección visible.
- Indicador de progreso de desplazamiento.

### 💧 3. Sección institucional con efectos interactivos

- Presentación de la historia, identidad y propósito de la asociación.
- Animaciones de aparición progresiva.
- Efecto de ondas sobre el texto mediante Canvas y JavaScript.
- Interacciones con el cursor y adaptación a dispositivos táctiles.
- Consideraciones de rendimiento y preferencias de movimiento reducido.

### 🌱 4. Portafolio dinámico: proyectos y visión

Sistema de pestañas interactivas que permite visualizar las iniciativas de la asociación.

**Proyectos actuales:**

- Subsidio Tarjeta Campesina.
- Insumos Agrícolas.
- Mujeres Arandaneras.

**Proyectos y metas a futuro:**

- CFP App.
- Mejoramiento de la sede de la asociación.

La sección incorpora imágenes, transiciones animadas y una distribución adaptable a dispositivos móviles.

### 🍇 5. Asociados y participación comunitaria

- Galería horizontal de imágenes con desplazamiento continuo.
- Carrusel interactivo.
- Contadores numéricos animados para presentar información de la comunidad.
- Animaciones vinculadas al desplazamiento.
- Presentación visual de las actividades y la participación de los asociados.

### 📰 6. Noticias y actualizaciones

- Espacio para eventos y actividades de la asociación.
- Publicación de capacitaciones y procesos formativos.
- Visibilización de alianzas institucionales, incluyendo iniciativas relacionadas con el SENA y la Secretaría de Mujer y Género.
- Noticias acompañadas de imágenes y enlaces externos.
- Animaciones de entrada y microinteracciones.

### 🎬 7. Transiciones entre secciones con GSAP

Se implementaron transiciones vinculadas al desplazamiento para conectar visualmente las secciones principales de la landing page.

**Transiciones desarrolladas:**

1. Acerca de → Proyectos y visión.
2. Proyectos y visión → Asociados.
3. Asociados → Noticias.
4. Noticias → Footer.

Estas transiciones utilizan GSAP y ScrollTrigger para coordinar la aparición de títulos, fondos, elementos decorativos y contenido.

### ⚡ 8. Organización y optimización de recursos

- Procesamiento de imágenes mediante `astro:assets`.
- Arquitectura basada en componentes Astro.
- Separación de estilos y lógica JavaScript.
- Organización modular de animaciones y efectos visuales.
- Gestión del ciclo de vida de las animaciones para evitar inicializaciones duplicadas.
- Consideraciones de rendimiento en las interacciones vinculadas al desplazamiento.

### 📱 9. Diseño adaptable (Responsive Design)

- Adaptación de la interfaz a diferentes tamaños de pantalla.
- Organización flexible de componentes.
- Ajustes de navegación y contenido para dispositivos móviles y tabletas.
- Adaptación de tipografías, imágenes y elementos interactivos.
- Ajustes de animaciones según las características del dispositivo.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| [Astro](https://astro.build/) | Framework principal para el desarrollo de la landing page mediante componentes. |
| [GSAP](https://gsap.com/) | Biblioteca para animaciones, transiciones y efectos interactivos. |
| [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript) | Lógica de navegación, interactividad y efectos visuales. |
| [HTML5](https://developer.mozilla.org/es/docs/Web/HTML) | Estructura semántica del contenido. |
| [CSS3](https://developer.mozilla.org/es/docs/Web/CSS) | Estilos, diseño responsivo y efectos visuales. |


---

## 📂 Estructura del proyecto

```text
RepoPruebas/
│
├── public/
│   └── Recursos estáticos
│
├── src/
│   ├── assets/
│   │   └── Imágenes de proyectos, noticias y galería
│   │
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Aboutme.astro
│   │   ├── Projectsandvision.astro
│   │   ├── News.astro
│   │   ├── Footer.astro
│   │   └── Otros componentes
│   │
│   ├── css/
│   │   ├── global.css
│   │   └── animaciones.css
│   │
│   ├── js/
│   │   ├── components/
│   │   ├── global/
│   │   ├── gsap.js
│   │   └── index.js
│   │
│   ├── layouts/
│   │   └── Layout.astro
│   │
│   └── pages/
│       └── index.astro
│
├── astro.config.mjs
├── package.json
├── package-lock.json
└── tsconfig.json
```

La organización permite mantener separadas las responsabilidades de cada componente y facilita la incorporación de nuevas secciones, efectos y funcionalidades.

---

## 🚀 Instalación y ejecución local

### 1. Requisitos previos

Antes de comenzar, asegúrate de tener instalado:

- [Node.js](https://nodejs.org/) versión **22.12.0 o superior**.
- npm.
- [Git](https://git-scm.com/).

### 2. Clonar el repositorio

```bash
git clone  https://github.com/capesinos-forjadores-de-paz/landing.git
```

### 3. Acceder al directorio

```bash
cd ..
```

### 4. Instalar dependencias

```bash
npm install
```

### 5. Iniciar el servidor de desarrollo

```bash
npm run dev
```

El proyecto estará disponible en:

```text
http://localhost:4321
```

### 6. Compilar para producción

```bash
npm run build
```

### 7. Previsualizar la compilación

```bash
npm run preview
```

---

## 📜 Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera la versión de producción. |
| `npm run preview` | Permite visualizar localmente la compilación. |
| `npm run astro` | Ejecuta la interfaz de comandos de Astro. |

---

## 👩‍💻 Desarrollo

**Briyit Natalia Villalobos Rodríguez**

Ingeniera de Sistemas y Computación

**Desarrollo Frontend**

Desarrollo de componentes Astro, implementación de interacciones con JavaScript, integración de animaciones GSAP y adaptación de la interfaz a diferentes dispositivos.

[![GitHub](https://img.shields.io/badge/GitHub-natalia482-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/natalia482)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Perfil_profesional-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/briyit-natalia-villalobos-rodriguez-ingeniera-de-sistemas/)

---

## 🤝 Contacto de la asociación

**Asociación Campesinos Forjadores de Paz (CFP)**

- 📍 **Ubicación:** AGUABONITA, Cundinamarca, Colombia.
- 📱 **WhatsApp:** [+57 313 803 7661](https://wa.me/573138037661).
- 📘 **Facebook:** Asociación Campesinos Forjadores de Paz.

---

<div align="center">

### 🌱 Campesinos Forjadores de Paz

*Trabajando por el campo, construyendo oportunidades y fortaleciendo comunidades.*

</div>