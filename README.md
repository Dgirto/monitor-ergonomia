# Monitor Inteligente de Ergonomía — Laboratorio #7

Aplicación web que detecta la postura frente a la PC en tiempo real con **Teachable Machine (Pose / PoseNet)** y **TensorFlow.js**. Todo se procesa en el navegador; no se graba ni se envía video.

## Funciones
- Semáforo de estado: **verde** (postura correcta), **rojo** (mala postura), **amarillo** (ausente / pausa).
- Esqueleto PoseNet (17 puntos clave) dibujado sobre la cámara.
- Contador de alertas de mala postura.
- **Reto 1:** alerta por voz con `SpeechSynthesis` ("Corrige tu postura").
- **Reto 2:** la alerta roja solo se dispara tras **3 segundos continuos** de mala postura, con barra de progreso.

## Estructura
```
monitor-ergonomia/
├── my_pose_model/
│   ├── metadata.json
│   ├── model.json
│   └── weights.bin
└── index.html
```

## Ejecución
1. Entrena las clases `Postura Correcta`, `Mala Postura`, `Ausente` en Teachable Machine (Proyecto de posturas).
2. Exporta en TensorFlow.js y copia los 3 archivos a `my_pose_model/`.
3. En VS Code: clic derecho sobre `index.html` → **Open with Live Server**.
4. Clic en **Iniciar Monitoreo** y acepta el permiso de cámara.
