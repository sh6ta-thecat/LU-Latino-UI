# LU (Latino UI)

**Biblioteca de interfaces gráficas para el lenguaje de programación Latino.**

LU (Latino UI) es un proyecto cuyo objetivo es proporcionar una biblioteca de interfaces gráficas para el lenguaje de programación [Latino](https://github.com/lenguaje-latino/latino).

Su propósito es permitir que los desarrolladores puedan crear aplicaciones con interfaces gráficas modernas, tanto para la Web como para escritorio, utilizando Latino como lenguaje principal.

La idea es ofrecer una API sencilla, intuitiva y completamente en español, evitando que los desarrolladores tengan que escribir directamente HTML, CSS, JavaScript o C para construir sus interfaces.

> **Estado del proyecto:** En planificación y diseño. El desarrollo todavía no ha comenzado.

---

## ¿Qué es Latino UI?

Latino UI pretende convertirse en una biblioteca gráfica que permita desarrollar aplicaciones mediante una misma API, independientemente de la plataforma de destino.

La biblioteca tendrá dos motores principales:

- **Web:** permitirá construir interfaces para aplicaciones web, generando internamente HTML, CSS y JavaScript.
- **Desktop:** permitirá construir aplicaciones de escritorio mediante una solución multiplataforma que todavía debe investigarse y seleccionarse.

La intención es reutilizar la mayor cantidad posible de código entre ambos motores.

De esta manera, los desarrolladores podrán concentrarse en construir sus aplicaciones sin tener que aprender diferentes tecnologías gráficas para cada plataforma.

## Objetivos principales

- Proporcionar una biblioteca gráfica propia para Latino.
- Ofrecer una API completamente en español.
- Facilitar la creación de aplicaciones Web y Desktop.
- Mantener una sintaxis sencilla e intuitiva.
- Reutilizar componentes y lógica entre plataformas.
- Ofrecer un sistema de temas personalizables.
- Permitir crear interfaces modernas y profesionales.
- Mantener una arquitectura modular y extensible.
- Facilitar la instalación y utilización fuera de cualquier IDE.
- Proporcionar documentación, ejemplos y herramientas para los desarrolladores.

## Motores de interfaz

### 1. Motor Web

El motor Web permitirá desarrollar interfaces que puedan ejecutarse en navegadores.

Latino UI se encargará de generar internamente los recursos necesarios para representar las interfaces.

Tecnologías consideradas:

- HTML.
- CSS.
- JavaScript.
- Frameworks CSS opcionales, según las necesidades del proyecto.

El objetivo es que el desarrollador no tenga que escribir directamente estos lenguajes para utilizar los componentes de Latino UI.

### 2. Motor Desktop

El motor Desktop estará destinado a la creación de aplicaciones de escritorio.

Se investigarán alternativas multiplataforma, considerando especialmente:

- Qt.
- GTK.
- Otras tecnologías que permitan una integración adecuada con Latino.

Todavía no se ha seleccionado definitivamente el motor gráfico.

Se priorizarán el rendimiento, la estabilidad, la facilidad de distribución y la compatibilidad con Windows, Linux y macOS.

## Componentes previstos

La biblioteca contempla incorporar progresivamente diferentes categorías de componentes.

### Contenedores
- Ventana.
- Contenedor.
- Panel.
- Grid.
- Flex.
- Card.

### Elementos visuales
- Texto.
- Títulos.
- Imágenes.
- Iconos.
- Separadores.

### Botones
- Botón.
- Botón de icono.
- Grupo de botones.

### Formularios
- Entrada de texto.
- Área de texto.
- Selector.
- Checkbox.
- Radio.
- Switch.

### Navegación
- Barra de navegación.
- Sidebar.
- Pestañas.
- Menús.

### Componentes avanzados
- Modal.
- Diálogos.
- Tablas.
- Alertas.
- Notificaciones.
- Tooltips.
- Barras de progreso.

Esta lista es una propuesta inicial y podrá ampliarse conforme avance el desarrollo.

## Sistema de diseño

Latino UI buscará ofrecer una apariencia moderna, consistente y personalizable.

Se contemplan las siguientes características:

- Temas claros y oscuros.
- Colores configurables.
- Tipografías personalizables.
- Bordes y esquinas redondeadas.
- Sombras.
- Espaciados configurables.
- Animaciones y transiciones.
- Diseños adaptables para Web.

Se buscará mantener una experiencia visual coherente entre los motores Web y Desktop, respetando las particularidades de cada plataforma.

## Integración con Latino

Latino UI será una biblioteca independiente del entorno de desarrollo.

Esto significa que no será obligatorio utilizar Latino Studio para desarrollar aplicaciones con ella.

Se pretende permitir su utilización desde diferentes editores y entornos de desarrollo, incluyendo Visual Studio Code y otros compatibles con el lenguaje Latino.

Su distribución tendrá un mecanismo de instalación propio, mediante descarga o comandos, una vez definido el sistema de módulos y dependencias.

## Relación con Latino Studio

Latino UI y Latino Studio serán proyectos independientes, pero estarán diseñados para trabajar conjuntamente.

**Latino Studio utilizará Latino UI para construir su propia interfaz gráfica a partir de una futura versión 3.0 de Latino UI**, siempre que la arquitectura y las capacidades de la biblioteca lo permitan.

Esta integración permitirá que Latino UI sea utilizada en un proyecto real y de mayor complejidad, ayudando a comprobar su estabilidad y mejorar sus componentes.

## Plan de desarrollo

### Latino UI 1.0 — Fundamentos
- Investigación del intérprete Latino.
- Diseño de la arquitectura.
- Desarrollo del núcleo.
- Integración con el lenguaje.
- Primeros componentes.
- Implementación inicial de los motores Web y Desktop.
- Instalación y documentación.

### Latino UI 2.0 — Evolución y estabilidad
- Ampliación de componentes.
- Mejoras de rendimiento.
- Mejoras en los motores gráficos.
- Sistema de temas.
- Mayor compatibilidad entre plataformas.
- Pruebas y documentación avanzada.

### Latino UI 3.0 — Integración avanzada
- Sistema de diseño más completo.
- Diseñador visual de interfaces.
- Generación de código.
- Archivos visuales editables.
- Integración avanzada con Latino Studio.
- Utilización de Latino UI en la propia interfaz de Latino Studio.

Las versiones y sus funcionalidades son una planificación inicial, no compromisos de lanzamiento.

## Principios del proyecto

1. **Independencia:** Latino UI debe poder utilizarse sin depender de Latino Studio.
2. **Simplicidad:** su API debe ser fácil de aprender y utilizar.
3. **Español:** la API y la documentación estarán orientadas al español.
4. **Multiplataforma:** se buscará reutilizar la mayor cantidad posible de código.
5. **Modularidad:** cada motor y componente tendrá responsabilidades bien definidas.
6. **Estabilidad:** se priorizarán las pruebas y la compatibilidad.
7. **Documentación:** cada funcionalidad deberá contar con ejemplos y explicaciones.
8. **Accesibilidad:** se buscará facilitar el desarrollo de interfaces para diferentes usuarios.

## Licencia y distribución

El proyecto pretende ofrecer su código fuente públicamente y facilitar su utilización por la comunidad.

Las condiciones definitivas de licencia, modificación, redistribución y utilización comercial están pendientes de definición.

## Estado actual

Latino UI se encuentra en una etapa inicial de planificación.

Las primeras actividades estarán enfocadas en investigar el funcionamiento interno de Latino, estudiar su integración con bibliotecas externas y establecer una arquitectura técnica viable.

Todavía no existe una implementación funcional de los motores ni de los componentes descritos.

## Proyecto relacionado

- **LS (Latino Studio):** entorno de desarrollo integrado para el lenguaje Latino.

---

**LU (Latino UI)**  
*Interfaces gráficas para el lenguaje Latino.*
