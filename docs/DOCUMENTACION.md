# Anaconda Quest Y2K — Documentación completa (Getting Started → Problemas y soluciones)

> Manual de autoservicio para ejecutar **Anaconda Quest Y2K** en local, dominar controles y misiones en el campus voxel de **Viper Corp**, resolver problemas de WebGL, módulos ES, Pointer Lock y audio por síntesis de voz sin soporte externo.

- **Sitio web:** <https://lott-campuzano.github.io/anaconda-quest-y2k/>
- **Página de ayuda interactiva:** <https://lott-campuzano.github.io/anaconda-quest-y2k/ayuda.html>
- **Notas de diseño:** [`docs/DESIGN.md`](DESIGN.md)
- **Repositorio:** <https://github.com/Lott-Campuzano/anaconda-quest-y2k>

---

## 1. Descripción y arquitectura

**Anaconda Quest Y2K** es un juego educativo 3D construido con **Three.js (WebGL)**, **ES Modules**, **TailwindCSS** (en el juego) y **Web Speech API** (notas de audio habladas), sin paso de compilación.

```text
anaconda-quest-y2k/
├── index.html          # Entrada HTML, HUD, importmap y módulo principal
├── ayuda.html          # Centro de ayuda offline-safe (autoservicio)
├── icon.svg            # Icono voxel de serpiente
├── vercel.json         # Configuración de despliegue estático
├── css/styles.css      # Estilos del canvas WebGL, bloques de código y ayuda (.aq-help-*)
├── js/
│   ├── main.js         # Bucle principal, interacción y estado
│   ├── constants.js    # Constantes globales y helpers
│   ├── voxels.js       # Terreno, árboles y edificios voxel (InstancedMesh)
│   ├── world.js        # Escena Three.js, iluminación y marcadores
│   ├── player.js       # Movimiento, controles y cámara pointer-lock
│   ├── missions.js     # Misiones (If/Else, For loop, Conda)
│   ├── audioLogs.js    # Notas de audio narrativas y snippets Python
│   ├── ui.js           # HUD, modales, diario y síntesis de voz
│   └── help.js         # Filtro progresivo de ayuda.html
└── docs/
    ├── DESIGN.md
    └── DOCUMENTACION.md# Este manual completo
```

---

## 2. Getting Started (Inicio rápido)

### Requisitos

- Navegador moderno con **WebGL** habilitado (Chrome, Edge, Firefox, Safari).
- Conexión a internet para cargar Three.js y TailwindCSS la primera vez en `index.html` (`ayuda.html` funciona incluso offline).
- **Servidor HTTP local** (obligatorio porque el juego usa ES Modules).

### Ejecutar localmente

```bash
# 1. Clonar el repositorio
git clone https://github.com/Lott-Campuzano/anaconda-quest-y2k.git
cd anaconda-quest-y2k

# 2. Iniciar servidor local (NO abrir con file://)
python3 -m http.server 8080
```

Abre `http://localhost:8080` en tu navegador y pulsa **Iniciar entrenamiento**.

---

## 3. Controles y misiones

| Tecla / Acción | Función |
| --- | --- |
| `W A S D` o flechas | Mover personaje |
| Ratón | Rotar cámara (clic en el canvas para *pointer lock*) |
| `Shift` | Correr (*sprint*) |
| `E` | Interactuar con misión o nota de audio |
| `M` | Abrir / cerrar el diario de aprendizaje |
| `Esc` | Liberar el cursor del canvas |

Misiones educativas incluidas: **If/Else** (sensor de tren), **For loop** (rescate con grúa pisos 1–4) y **Anaconda / Conda** (conflictos de versiones Python).

---

## 4. Problemas comunes y soluciones (sin necesidad de soporte)

### 1. Pantalla negra o error CORS al abrir `index.html` con `file://`
- **Causa:** Los navegadores bloquean `import` de ES Modules sin HTTP.
- **Solución:** Ejecuta `python3 -m http.server 8080` y abre `http://localhost:8080`.

### 2. El ratón no gira la cámara
- **Causa:** El canvas no tiene *pointer lock* activo o un modal/diario sigue abierto.
- **Solución:** Cierra el modal (`M` o botón cerrar) y haz clic directamente sobre el área 3D del juego.

### 3. No se escuchan las notas de audio
- **Causa:** La **Web Speech API** varía según navegador/SO, o falta interacción previa del usuario.
- **Solución:** Comprueba que el volumen y las voces del sistema estén activas, usa audífonos o prueba Chrome/Edge. El texto completo de cada nota también aparece en pantalla y en el diario (`M`).

### 4. Error de WebGL o rendimiento muy lento
- **Causa:** Aceleración por hardware desactivada en el navegador o GPU integrada con muchas pestañas abiertas.
- **Solución:** Activa *Hardware Acceleration* en ajustes del navegador, cierra pestañas pesadas y recarga.

### 5. No carga Three.js o estilos de Tailwind en `index.html`
- **Causa:** Entorno sin acceso a internet o extensión bloqueadora sobre CDNs.
- **Solución:** Comprueba tu conexión y desactiva temporalmente bloqueadores agresivos en `lott-campuzano.github.io`.

### 6. Te quedaste atascado o quieres reiniciar el entrenamiento
- **Solución:** Recarga la pestaña (`F5` / `Cmd+R`) para reiniciar el campus y el estado de las misiones limpiamente.

### Checklist de autodiagnóstico (5 pasos)
1. ¿Abriste el juego mediante `http://localhost:8080` o `https://lott-campuzano.github.io/anaconda-quest-y2k/`?
2. ¿Tienes WebGL y aceleración por hardware activos en tu navegador?
3. ¿Hiciste clic en el canvas para activar *pointer lock*?
4. ¿Cerraste el diario (`M`) antes de intentar moverte?
5. ¿Revisaste `F12 → Console` si Three.js o un módulo falló al cargar?

---

## 5. Contacto oficial (únicos medios)

| Canal | Enlace / Dirección | Qué incluir |
| --- | --- | --- |
| **GitHub Issue** | <https://github.com/Lott-Campuzano/anaconda-quest-y2k/issues/new> | Navegador, sistema operativo, misión afectada y error de consola (`F12`) |
| **Correo electrónico** | [lott-campuzano@proton.me](mailto:lott-campuzano@proton.me) | Asunto `[anaconda-quest-y2k] ...` |

---

Hecho con <3 por [Lott Campuzano](https://lott-campuzano.vercel.app/)
