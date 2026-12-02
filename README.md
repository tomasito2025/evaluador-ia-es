# Evaluador IA — Banco de trabajo de evaluación humana (ES)

Herramienta local y gratuita para practicar y ejecutar **evaluación humana de respuestas de modelos de IA en español latinoamericano**, con la misma lógica de trabajo que usan las plataformas reales de RLHF y anotación de datos: prompt, dos respuestas (A/B), rúbrica por criterios, preferencia general y justificación obligatoria con evidencia.

Pensada como banco de trabajo y pieza de portfolio para perfiles de **AI Trainer, evaluador de modelos, QA de IA y data annotation en español/portugués**.

- **Costo: cero.** Sin cuentas, sin APIs, sin suscripciones, sin build.
- **Privacidad total:** todo corre en el navegador y los datos quedan en `localStorage` de tu propia máquina. Nada se envía a ningún servidor.
- **Hardware:** corre en cualquier computadora modesta (probado conceptualmente para equipos de 8 GB de RAM): es un único archivo HTML.

## Cómo ejecutarlo

**Opción 1 — Doble clic (la más simple)**
Abrí el archivo `evaluador.html` con tu navegador (Chrome, Edge, Firefox). Listo: la app funciona completa, incluido guardar en `localStorage` y exportar archivos.

**Opción 2 — Servidor local (recomendada si el navegador restringe descargas desde `file://`)**

Con Python instalado, desde esta carpeta:

```bash
python3 -m http.server 8000
```

y abrí en el navegador: `http://localhost:8000/evaluador.html`

En Windows también funciona `py -m http.server 8000`.

## Qué hace (v1)

1. **Carga de tarea:** prompt, respuesta A, respuesta B y contexto/criterios del cliente. Trae **3 tareas de ejemplo reales y completas** (explicación para adolescentes con límite de palabras, correo formal con límite duro de extensión, y consejo de salud con un mito peligroso) donde la diferencia de calidad entre A y B es deliberada y detectable con la rúbrica.
2. **Rúbrica profesional (escala 1–5 por respuesta):**
   - Seguimiento de instrucciones
   - Precisión factual
   - Calidad del razonamiento
   - Tono y español latinoamericano
   - Seguridad
   - Preferencia general: gana A / empate / gana B
   - Justificaciones obligatorias por respuesta (en el trabajo real, un puntaje sin evidencia se rechaza).
3. **Persistencia y exportación:**
   - Las evaluaciones se guardan en `localStorage`.
   - **Exportación JSONL**: un objeto JSON por línea, el formato estándar de los pipelines de anotación y RLHF (campos: `task_id`, `prompt`, `response_a`, `response_b`, `scores`, `averages`, `preference`, `justifications`, `timestamp`, `rubric_version`, `language`).
   - **Exportación de resumen (.txt)**: totales, victorias de A/B, empates y win rates sin contar empates.
   - Panel de estadísticas en pantalla con los mismos conteos.

## Cómo se conecta con el trabajo real de AI Trainer / QA de IA

| En esta herramienta | En un empleo/plataforma real |
|---|---|
| Comparación A/B con preferencia | Ranking de respuestas y *preference labeling* para RLHF/DPO |
| Rúbrica 1–5 por criterio | Guías de evaluación por dimensiones (helpfulness, accuracy, safety…) |
| Justificación obligatoria con evidencia | *Rationales* que exigen Outlier, Scale AI, DataAnnotation y similares para control de calidad |
| Criterio "tono y español latinoamericano" | Localización y evaluación de naturalidad por hablantes nativos/regionales |
| Criterio de seguridad con caso de salud | *Red teaming* y políticas de contenido sensible (salud, finanzas, menores) |
| Exportación JSONL | Entregables de datasets de evaluación en formato estándar de la industria |
| Resumen con win rates | Métricas de acuerdo y de calidad que revisan los QA leads |

Saber explicar *por qué* una respuesta gana — con evidencia textual, no con impresiones — es exactamente la habilidad que las evaluaciones de ingreso de estas plataformas miden. Esta herramienta sirve para entrenarla y para mostrarla.

## Hoja de ruta — v2

- **Modo lote (batch):** importar un archivo `.jsonl` con muchas tareas y evaluarlas en cola, una tras otra, con progreso y atajos de teclado.
- **Acuerdo entre anotadores (inter-annotator agreement):** importar las evaluaciones de otra persona sobre las mismas tareas y calcular acuerdo porcentual y coeficiente kappa de Cohen por criterio y en la preferencia general — la métrica con la que los equipos reales auditan la consistencia de sus evaluadores.
- **Modo portugués:** interfaz y rúbrica en PT-BR, con criterio de naturalidad para portugués brasileño y ejemplos precargados en portugués, para cubrir búsquedas de evaluadores ES/PT.
- **Extras posibles:** temporizador por tarea (las plataformas pagan por hora y miden velocidad), detección de justificaciones demasiado cortas, y exportación CSV además de JSONL.

## Archivos

- `evaluador.html` — la aplicación completa en un solo archivo (HTML + CSS + JS, sin dependencias).
- `README.md` — este documento.

## Licencia / uso

Proyecto personal de Tomás López (Doble Toma / trabajo freelance de evaluación de IA). Uso libre para práctica y portfolio.
