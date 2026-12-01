# Bitácora de Proyecto: EcoClasifica HSE: juego de clasificación de residuos

> **Propósito**: La bitácora registra de forma cronológica (*append-only*) únicamente acontecimientos y decisiones relevantes a lo largo de la vida del proyecto. No debe utilizarse como lista de tareas ni como registro de cambios triviales.

---

## Criterios de Registro

### ¿Qué registrar en la bitácora?
- Decisiones técnicas (arquitectura, librerías, algoritmos, patrones).
- Decisiones funcionales (definición de reglas de negocio, cambios de alcance).
- Cambios importantes de lógica o comportamiento del sistema.
- Alternativas descartadas y la justificación del descarte.
- Problemas relevantes encontrados durante el desarrollo o pruebas.
- Soluciones importantes a problemas críticos o cuellos de botella.
- Resultados significativos de pruebas (hitos de calidad, benchmark).
- Dependencias, restricciones o limitaciones técnicas descubiertas.

### ¿Qué NO registrar?
- Correcciones ortográficas o de redacción.
- Movimientos o renombrados triviales de archivos.
- Cambios de formato, estilos cosméticos o indentación.
- Acciones cotidianas sin impacto funcional o técnico.
- Modificaciones menores de código sin alteración de la arquitectura o reglas.

---

## Formato Estándar para Entradas

Cada acontecimiento relevante debe agregarse al final del documento siguiendo esta estructura:

```markdown
## YYYY-MM-DD — Título Descriptivo

### Situación
Contexto o problemática encontrada que motivó la acción o decisión.

### Decisión o hallazgo
La determinación técnica/funcional adoptada o el descubrimiento realizado.

### Motivo
Por qué se tomó esa decisión específica o por qué el hallazgo es relevante, incluyendo alternativas evaluadas si aplica.

### Impacto
Consecuencias técnicas, operativas, funcionales o sobre los entregables y el cronograma del proyecto.
```

---

## Registro Histórico de Decisiones
<!-- Agregar nuevas entradas a continuación de forma cronológica (append-only) -->

## 2026-12-01 — Incorporación al estándar y código IN-02 aprobado (Claude)

### Situación
El proyecto tenía fila en el registro (PRJ-004) pero no tenía `PROYECTO.md` ni `BITACORA.md`. Según el historial de Git, el juego se construyó el 2026-10-13 en tres commits: la primera versión, el ajuste del diseño para celulares con un código QR, y la corrección del HUD adaptable, del corte de textos y de ventanas que quedaban visibles. Se publica en GitHub Pages (<https://pevb1014.github.io/juego-residuos-hse/>). En noviembre de 2026 la carpeta se movió a la carpeta de área `HSE/`. El 2026-12-01 la carpeta PROYECTOS adoptó el instructivo 01-SG-GQ-IN-02 de codificación de activos digitales.

### Decisión o hallazgo
- Se crean `PROYECTO.md` y `BITACORA.md` desde las plantillas, solo con lo que muestran los archivos; lo demás queda `Pendiente de definir`.
- Código aprobado el 2026-12-01 (sesión de coordinación, confirmado por el usuario): **`01-SG-HSE-APP-01`**, activo independiente (una sola app web), registrado en la tabla «Activos digitales (IN-02)».
- Fase `Desarrollo` (aprobada por el usuario): el juego está construido y publicado, pero no hay pruebas con usuarios ni aprobación para pasar a producción. Estado del activo: `En desarrollo`.
- Hallazgos: el repositorio de GitHub es público, aunque el estándar exige privado (probablemente porque GitHub Pages gratuito lo requiere), y está en una cuenta personal. El `README.md` dice que cada acierto suma 2 s, pero el código no lo hace.

### Motivo
Aplicar el estándar de gestión y el instructivo IN-02 a los proyectos existentes (decisión del usuario del 2026-12-01).

### Impacto
- El validador `GESTION/activos/inventario.py` deja de mostrar PRJ-004 como pendiente.
- Queda pendiente aplicar la §7 de IN-02 (código delante del nombre visible del juego y en las descripciones), que requiere aprobación porque cambia lo publicado.
- Los demás pendientes quedan en la sección 15 de `PROYECTO.md`.

## 2026-12-01 — Código IN-02 en el título del juego y el README (Claude)

### Situación
La §7 de `GESTION/CODIFICACION_ACTIVOS.md` pide que las apps lleven el código delante del nombre que ve el usuario. El nombre del juego aparece en el título de la página (`index.html`), en el `README.md` y en GitHub (repositorio `juego-residuos-hse` y su dirección de GitHub Pages). La ventana de bienvenida dice «¡Clasificación de Residuos HSE!», sin el nombre del juego.

### Decisión o hallazgo
Con aprobación del usuario se aplicó el código solo en dos lugares:
- Título de la página: `01-SG-HSE-APP-01 EcoClasifica HSE - Juego de Clasificación de Residuos`.
- `README.md`: la descripción empieza con `01-SG-HSE-APP-01 · `.

No se tocaron la ventana de bienvenida, la descripción del repositorio en GitHub, el nombre del repositorio ni la dirección de publicación.

### Motivo
El nombre del repositorio y la dirección de GitHub Pages son la base del enlace y del código QR; cambiarlos rompería el acceso. El título no lo usa el código JavaScript (no hay referencias a `document.title`), así que cambiarlo no afecta el juego.

### Impacto
Probado en local (servidor `http.server` en 127.0.0.1): la pestaña muestra el título nuevo, la ventana de bienvenida y el modo Estándar arrancan normal y la consola no muestra errores. El juego publicado conserva el título anterior hasta que el cambio se suba a GitHub.

## 2026-12-01 — Publicación del título con el código IN-02 (Claude)

### Situación
El cambio de título con el código `01-SG-HSE-APP-01` estaba en el commit `8ba3e92`, sin subir.

### Decisión o hallazgo
Con autorización del usuario se subió a `origin/main`. GitHub Pages terminó el despliegue del commit `8ba3e92` y la página publicada (<https://pevb1014.github.io/juego-residuos-hse/>) ya muestra el título nuevo.

### Motivo
Completar la aplicación de la §7 de IN-02 en el activo publicado.

### Impacto
La versión del activo en la tabla IN-02 pasa de 1 a 2, porque la versión sube con cada cambio publicado. El enlace y el código QR no cambian.
