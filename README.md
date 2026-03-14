# SNAKE: NEURAL ARMAGEDDON 🐍🔥

**Snake: Neural Armageddon** es una experiencia arcade de próxima generación que fusiona el clásico juego de la serpiente con un entorno **3D inmersivo** y control mediante **Inteligencia Artificial Biométrica**. Olvídate del teclado: pilota una entidad cibernética en el espacio profundo usando los movimientos de tu cabeza y dispara ráfagas de plasma gestualmente.

---

## ✨ Características Principales

- **Control Neural Biométrico**: Utiliza la cámara web para rastrear la posición de tu rostro en tiempo real mediante **MediaPipe Face Mesh**.
- **Sistema de Armas por Gesto**: ¡Abre la boca para disparar plasma! La IA detecta la apertura mandibular para activar el sistema de defensa.
- **Motor Gráfico 3D**: Desarrollado con **Three.js**, con una estética "Cyber-Noir", rejillas láser, partículas estelares y efectos de *camera shake*.
- **HUD Dinámico**: Interfaz de usuario futurista que muestra la sincronización de biometría, puntos de núcleo y estado del armamento.
- **Audio Sintético**: Generación de efectos de sonido procedurales mediante **Web Audio API**.

---

## 🛠️ Stack Tecnológico

- **IA & Computer Vision**: [@mediapipe/face_mesh](https://google.github.io/mediapipe/solutions/face_mesh.html).
- **Renderizado 3D**: [Three.js](https://threejs.org/).
- **Cálculo Matemático**: Vectores 3D y normalización para interpolación de movimiento (LERP).
- **Frontend**: HTML5 Semántico, CSS3 (Orbitron Font) y Vanilla JavaScript.

---

## 🎮 Instrucciones de Pilotaje

| Acción | Gesto | Descripción |
| :--- | :--- | :--- |
| **Girar** | **Inclinación de Cabeza** | Mueve tu nariz hacia arriba, abajo, izquierda o derecha respecto al centro. |
| **Disparar** | **Abrir la Boca** | La IA detecta la distancia entre los labios internos para disparar ráfagas. |
| **Comer** | **Colisión 3D** | Recolecta octaedros energéticos para aumentar tu longitud y velocidad. |
| **Evitar** | **Maniobra** | No choques contra los límites del campo láser ni contra los orbes rojos de interferencia. |

---

## 🚀 Instalación y Despliegue

### Requisitos
- Cámara web funcional.
- Navegador moderno con soporte para **WebGL**.
- Buena iluminación para la precisión de la IA.

### Ejecución Local
Para evitar restricciones de seguridad del navegador con la carga de modelos de IA, se recomienda usar un servidor local:

1. **Clonar/Copiar**: Guarda el código en un archivo `index.html`.
2. **Servidor**: Si usas VS Code, utiliza la extensión **Live Server**. 
3. **Alternativa (Terminal)**:
   ```bash
   # Usando Python
   python -m http.server 8000
