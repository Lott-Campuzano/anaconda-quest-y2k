<div align="center">

<img src="icon.svg" alt="Anaconda Quest: Y2K" width="112" />

# Anaconda Quest: Y2K

**A Y2K 3D open-world voxel browser game in Three.js and WebGL that teaches Python fundamentals, OOP, and Anaconda through real-world decision missions.**

[![Play Live](https://img.shields.io/badge/Play-GitHub%20Pages-7CFF6B?style=flat-square&logo=githubpages&logoColor=black)](https://lott-campuzano.github.io/anaconda-quest-y2k/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

**[English](#english)** · **[Español](#español)**

</div>

---

<a id="english"></a>
## English

An educational **open-world voxel art** browser game built with **Three.js (WebGL)** and **TailwindCSS**. It teaches **Python** fundamentals, **Object-Oriented Programming (OOP)**, and **Anaconda** environments through decision-based missions grounded in real-life scenarios instead of boilerplate typing drills.

Live playable demo: <https://lott-campuzano.github.io/anaconda-quest-y2k/>

### Story

As a kid you watched *"Anaconda"*, a movie where a developer used **Python** to patch the **Y2K bug** and save the world from collapse. That obsession pushed you into programming.

Years later you work at **Viper Corp**. Your best friend **Rafa** left **audio logs and field notes** across the campus to guide your training—from Python basics to OOP and Anaconda environments.

### Learning Objectives

| Area | Topics covered | Where to learn |
| --- | --- | --- |
| Python Fundamentals | Variables, data types, `if/elif/else`, `for/while` loops, functions, lists, and dictionaries | Missions 1–5 & Logs 1–5 |
| OOP | Classes, objects, `__init__`, attributes, methods, `self` | Mission 6 & Log 6 |
| Anaconda | Conda, virtual environments, package installation, `environment.yml` | Mission 7 & Log 7 |

### Game Mechanics

- **Open-world voxel campus:** freely explore Viper Corp.
- **Decision missions:** each mission presents a practical situation where you apply the right programming logic rather than memorizing syntax.
- **Audio logs:** notes left by Rafa with transcript, concept breakdown, Python snippet, and browser playback via Web Speech API.
- **Learning journal:** tracks every concept unlocked during your run.
- **Progress HUD:** shows completed missions, collected logs, and current objective.

#### Sample Missions

- **If/Else:** a track sensor spots a dog on the rails with a train approaching—choose the right conditional branch to trigger emergency braking.
- **For loop:** rescue Rafa with a crane by traversing floors 1 through 4 in order.
- **Anaconda:** two projects need conflicting Python and package versions—pick the right Conda environment strategy.

### Controls

| Key / Action | Function |
| --- | --- |
| `W A S D` or Arrow keys | Move character |
| Mouse | Rotate camera (click game canvas for pointer lock) |
| `Shift` | Sprint |
| `E` | Interact with mission or audio log |
| `M` | Toggle learning journal |

### Stack & Structure

- **Three.js (WebGL)** via ES Modules importmap (`THREE.InstancedMesh` terrain, lighting, voxel geometry).
- **TailwindCSS** for HUD, modals, and journal styling.
- **Web Speech API** for spoken audio-log playback.
- Zero build step required.

```text
anaconda-quest-y2k/
├── index.html              # HTML entry, HUD, importmap & main module
├── vercel.json             # Static deployment config
├── css/styles.css          # Custom canvas, kbd, code block & modal styles
├── js/
│   ├── main.js             # Entrypoint: init, render loop, interaction, state
│   ├── constants.js        # Global constants and helpers
│   ├── voxels.js           # Voxel materials, terrain, trees, buildings
│   ├── world.js            # Three.js scene, lighting, markers
│   ├── player.js           # Movement, input, pointer-lock camera
│   ├── missions.js         # Educational missions catalog & state
│   ├── audioLogs.js        # Narrative audio logs & code snippets
│   └── ui.js               # HUD, modal, journal, speech synthesis
└── docs/DESIGN.md          # Design notes and technical decisions
```

### Run Locally

Because the game uses ES Modules (`import`/`export`), serve it over HTTP rather than opening `file://`:

```bash
python3 -m http.server 8080
# Open http://localhost:8080
```

### Extending the Game

- **Add a mission:** edit `js/missions.js` and append to `MISSIONS` (world marker spawns automatically).
- **Add an audio log:** edit `js/audioLogs.js` and append to `AUDIO_LOGS`.
- **Modify the world:** customize `js/world.js` and `js/voxels.js`.

### Documentation & Help

- **Full manual (Getting Started → Troubleshooting):** [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md)
- **Interactive Help page:** <https://lott-campuzano.github.io/anaconda-quest-y2k/ayuda.html>
- **Contact (only official channels):**
  - Open a GitHub Issue: <https://github.com/Lott-Campuzano/anaconda-quest-y2k/issues/new>
  - Email: <mailto:lott-campuzano@proton.me> (`lott-campuzano@proton.me`)

### License

MIT — see [LICENSE](./LICENSE).

---

<a id="español"></a>
## Español

Videojuego educativo de **mundo abierto** en estilo **voxel art** para navegador, construido con **WebGL a través de Three.js** y **TailwindCSS**. Enseña fundamentos de **Python**, **Programación Orientada a Objetos (POO)** y **Anaconda** mediante misiones basadas en situaciones de la vida real, no escribiendo código.

Demo jugable en línea: <https://lott-campuzano.github.io/anaconda-quest-y2k/>

### Historia

Cuando eras niño viste *"Anaconda"*, una película donde un desarrollador usaba **Python** para corregir la falla del **Y2K (año 2000)** y salvaba al mundo del colapso. Esa obsesión te llevó a convertirte en programador.

Años después trabajas en **Viper Corp**. Tu mejor amigo, **Rafa**, dejó **notas de audio y registros** por todo el campus para guiarte en tu entrenamiento: desde fundamentos de Python hasta POO y entornos con Anaconda.

### Objetivos de aprendizaje

| Área | Conceptos cubiertos | Dónde se aprende |
|---|---|---|
| Fundamentos Python | Variables, tipos de datos, `if/elif/else`, bucles `for/while`, funciones, listas y diccionarios | Misiones 1-5 y Logs 1-5 |
| POO | Clases, objetos, `__init__`, atributos, métodos, `self` | Misión 6 y Log 6 |
| Anaconda | Conda, entornos virtuales, instalación de paquetes, `environment.yml` | Misión 7 y Log 7 |

### Mecánica del juego

- **Mundo abierto voxel:** explora libremente el campus de Viper Corp.
- **Misiones de decisión:** cada misión plantea un problema real y debes elegir la lógica correcta. No se escribe código; se aplica el concepto.
- **Notas de audio/logs:** registros dejados por Rafa. Incluyen transcripción, concepto y ejemplo de código. Se pueden reproducir con Web Speech API del navegador.
- **Diario de aprendizaje:** guarda los conceptos que has aprendido durante la partida.
- **Progreso HUD:** muestra misiones completadas, logs recolectados y objetivo actual.

#### Ejemplos de misiones

- **If/Else:** el sensor detecta un perro en las vías y un tren acercándose. Debes elegir la rama condicional correcta para activar la emergencia.
- **For loop:** debes rescatar a Rafa con una grúa recorriendo los niveles 1 al 4 en orden.
- **Anaconda:** dos proyectos necesitan versiones distintas de Python y paquetes; debes elegir el uso correcto de entornos conda.

### Controles

| Tecla / acción | Función |
|---|---|
| `W A S D` o flechas | Mover al personaje |
| Mouse | Rotar cámara (requiere click en el juego para pointer lock) |
| `Shift` | Correr |
| `E` | Interactuar con misión o nota de audio |
| `M` | Abrir/cerrar diario de aprendizaje |

### Tecnologías

- **Three.js (WebGL):** renderizado 3D, escena, cámara, iluminación, geometría voxel (`THREE.InstancedMesh`).
- **TailwindCSS (CDN):** estilos de interfaz/HUD/modal.
- **JavaScript ES Modules:** código modular sin bundler obligatorio.
- **Web Speech API:** reproducción de notas de audio (síntesis de voz) en navegadores compatibles.

### Ejecución local

> **Importante:** el proyecto usa ES Modules (`import`/`export`), por lo que debe servirse desde un servidor HTTP local. Abrir `index.html` con `file://` puede bloquear módulos.

```bash
python3 -m http.server 8080
# Abre http://localhost:8080
```

### Extender el juego

- **Agregar una misión:** edita `js/missions.js` y añade un objeto al arreglo `MISSIONS`. El marcador aparece automáticamente.
- **Agregar un log:** edita `js/audioLogs.js` y añade un objeto a `AUDIO_LOGS`.
- **Cambiar el mundo:** modifica `js/world.js` y `js/voxels.js`.
- **Ajustar dificultad/flujo:** modifica validaciones y feedback en `js/ui.js`.

### Documentación y Ayuda

- **Manual completo (Getting Started → Problemas y soluciones):** [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md)
- **Página de ayuda interactiva:** <https://lott-campuzano.github.io/anaconda-quest-y2k/ayuda.html>
- **Contacto (únicos medios oficiales):**
  - Abrir un Issue en GitHub: <https://github.com/Lott-Campuzano/anaconda-quest-y2k/issues/new>
  - Correo electrónico: <mailto:lott-campuzano@proton.me> (`lott-campuzano@proton.me`)

### Licencia

MIT. Ver [LICENSE](./LICENSE).
