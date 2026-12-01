---
id: PRJ-004
nombre: "EcoClasifica HSE: juego de clasificación de residuos"
area: HSE
identidad: uac
codigo: 01-SG-HSE-APP-01
codigo_estado: Aprobado
tipo: Aplicación web (HTML/CSS/JS)
estado: Activo
fase: Desarrollo
responsable: Pendiente de definir
fecha_inicio: 2026-10-13
ultima_actualizacion: 2026-12-01
---

# Proyecto: EcoClasifica HSE: juego de clasificación de residuos

> **Instrucción de uso**: Este documento representa el estado ACTUAL consolidado del proyecto. No funciona como historial ni bitácora de cambios cronológicos. No inventar información: si un dato no puede determinarse con evidencia suficiente, indicar `Pendiente de definir`. Si se identifica algo probable pero no confirmado, indicar `Hipótesis pendiente de validar: [explicación]`.

---

## 1. Objetivo

Juego web interactivo para la capacitación, concientización y evaluación en la separación de residuos según el código de colores de la **Resolución 2184 de 2019** (Colombia) y la **Matriz Integral de Gestión HSE Corporativa** (fuente: `README.md`).

Metas cuantificables o indicadores de éxito: `Pendiente de definir`.

## 2. Contexto

Proyecto del área HSE. Empresas o sedes donde se usa, público objetivo y responsable funcional: `Pendiente de definir`.

`identidad: uac` porque el código aprobado usa la empresa `01` (UAC, activos del grupo). El juego tiene un estilo visual propio de juego casual, no el estándar visual de la marca.

## 3. Situación actual — AS IS

### Descripción
`Pendiente de definir`. No hay evidencia en los archivos de cómo se capacita hoy en la separación de residuos.

### Flujo actual
`Pendiente de definir`. No se dibuja el diagrama por falta de información.

## 4. Problemas identificados
`Pendiente de definir`.

## 5. Requerimientos

### Funcionales
Tomados de lo construido (`README.md`, `index.html`, `js/game.js`):
- Clasificar residuos arrastrándolos a la caneca correcta (ratón o táctil, con *Pointer Events*) o tocando directamente la caneca.
- Dos modos: **Estándar** (3 canecas: verde, blanca y negra) e **Integral HSE** (5 canecas: agrega peligrosos y especiales).
- Puntaje, rachas, tiempo límite y mensaje en cada error indicando la caneca correcta.
- Resumen final con puntaje, aciertos, fallos, precisión y el detalle de los errores con consejos.
- Consulta de la matriz de clasificación HSE con buscador y filtros por categoría.
- Efectos de sonido sintetizados, con botón para silenciarlos.

### No funcionales
- 100 % estático: sin servidor, dependencias ni compilación.
- Diseño adaptable a computador y celular.
- Sin archivos de audio externos (Web Audio API).
- Usa Google Fonts (Fredoka y Nunito) por internet; sin conexión se ven las fuentes del sistema.

## 6. Alternativas evaluadas
`Pendiente de definir`.

## 7. Solución seleccionada
Juego web estático en HTML, CSS y JavaScript sin librerías, publicado en GitHub Pages. Justificación y alternativas descartadas: `Pendiente de definir`.

## 8. Proceso propuesto — TO BE

### Descripción
`Pendiente de definir`. No hay evidencia de cómo se integra el juego en las capacitaciones (quién lo aplica, cuándo y qué se hace con los resultados).

### Flujo propuesto
`Pendiente de definir`. No se dibuja el diagrama por falta de información.

## 9. Reglas de negocio
Implementadas en el código (`js/game.js`, `js/items-data.js`):

| Regla | Valor |
|---|---|
| Canecas modo Estándar | Verde: orgánicos aprovechables · Blanca: aprovechables · Negra: no aprovechables |
| Canecas adicionales modo Integral HSE | Roja: peligrosos · Naranja: especiales (luminarias, madera/estibas, RCD, RAEE) |
| Tiempo límite | 180 s en modo Estándar; 300 s en modo Integral HSE |
| Puntos por acierto | 100 + bono de racha de 20 por acierto seguido, máximo 160 |
| Bono por velocidad al terminar | 10 puntos por cada segundo restante |
| Fin de la partida | Al clasificar todos los residuos o al agotarse el tiempo |

La clasificación de cada residuo sigue la matriz cargada en `js/items-data.js`. Quién aprueba la matriz y cómo se actualiza: `Pendiente de definir`.

## 10. Arquitectura técnica
- **Lenguajes:** HTML5, CSS3 y JavaScript sin frameworks ni librerías.
- **APIs del navegador:** Pointer Events (arrastre con ratón y táctil) y Web Audio API (sonidos sintetizados).
- **Recursos externos:** Google Fonts.
- **Publicación:** GitHub Pages desde la rama `main`, carpeta raíz: <https://pevb1014.github.io/juego-residuos-hse/>.
- **Repositorio:** <https://github.com/Pevb1014/juego-residuos-hse> (público; ver sección 14).
- **Cómo ejecutar en local:** abrir `index.html` o servir la carpeta con `python -m http.server 8085` (detalle en `README.md`).
- **Configuración:** no requiere variables ni archivos de configuración.

## 11. Componentes

| Archivo | Responsabilidad |
|---|---|
| `index.html` | Estructura del juego: HUD, escenario, canecas y ventanas (bienvenida y modo, matriz, fin de partida) |
| `css/styles.css` | Estilos, diseño adaptable y animaciones |
| `js/game.js` | Lógica del juego: arrastre, clasificación, puntaje, tiempo, HUD y ventanas |
| `js/items-data.js` | Residuos con su categoría, gráfico SVG y consejo HSE |
| `js/audio.js` | Sonidos sintetizados con Web Audio API |
| `assets/background.jpg` | Fondo del escenario |
| `assets/qr_juego_residuos.png` | Código QR para abrir el juego. Hipótesis pendiente de validar: apunta a la dirección de GitHub Pages; el juego no lo usa |

### Activos digitales (IN-02)

| Código | Nombre | Descripción | Plataforma | Responsable | Fecha de implementación | Versión | Estado | Estado del código |
|---|---|---|---|---|---|---|---|---|
| 01-SG-HSE-APP-01 | 01-SG-HSE-APP-01 EcoClasifica HSE | Juego web para aprender y evaluar la separación de residuos según el código de colores y la matriz HSE | Web estática (HTML/CSS/JS) en GitHub Pages | Pendiente de definir | Pendiente de definir | 1 | En desarrollo | Aprobado |

## 12. Datos e integraciones
- **Entradas:** ninguna; la matriz de residuos está dentro del código (`js/items-data.js`).
- **Salidas:** solo en pantalla (resumen final). No guarda ni envía resultados.
- **Servicios externos:** Google Fonts y GitHub Pages.
- **Datos personales:** no recoge.

## 13. Pruebas
No hay pruebas automatizadas ni registro de pruebas con usuarios. Según los commits del 2026-10-13, se revisó el diseño en celular y se corrigieron el HUD adaptable, el corte de textos y ventanas que quedaban visibles. Qué se probó, con quién y su resultado: `Pendiente de definir`.

## 14. Riesgos y consideraciones
- **Repositorio público:** el estándar exige remoto privado. Hipótesis pendiente de validar: está público porque GitHub Pages gratuito solo publica repositorios públicos. Pasarlo a privado sin otro hospedaje dejaría sin servicio el enlace y el QR.
- **Dirección fija:** el QR y los enlaces compartidos dependen del nombre del repositorio y del usuario de GitHub; renombrarlos rompe el acceso.
- **Cuenta personal:** el repositorio está en una cuenta de GitHub personal, no de la empresa.
- **README desactualizado:** dice que cada acierto suma 2 s de tiempo extra, pero el código no lo hace.

## 15. Pendientes
- Definir el cargo del responsable funcional (metadatos y tabla IN-02).
- Completar con el área: objetivo medible, contexto, AS-IS, problemas, alternativas y TO-BE (secciones 1 a 8).
- Subir a GitHub el título con el código IN-02 (`index.html`) para que GitHub Pages lo publique; hasta entonces el juego publicado conserva el título anterior.
- Descripción del repositorio en GitHub sin el código IN-02: por decisión del usuario (2026-12-01) solo se aplicó en el título y el `README.md`.
- Decidir sobre el repositorio público frente al estándar (hospedaje alternativo o excepción aprobada).
- Requisitos para salir de `Desarrollo` que faltan: borrador de `docs/manual-usuario.md`.
- Requisitos para salir de `Pruebas`: pruebas con usuarios registradas en la sección 13, manual completo, PDF generados y aprobación del responsable en la bitácora.
- Reemplazar `.gitignore` por la plantilla `GESTION/PLANTILLAS/gitignore.txt`.
- Corregir en el `README.md` la regla de tiempo extra.

## 16. Resultado
Juego funcional publicado en GitHub Pages, con dos modos de juego y versión adaptada a celular. Uso real e impacto medido: `Pendiente de definir`.
