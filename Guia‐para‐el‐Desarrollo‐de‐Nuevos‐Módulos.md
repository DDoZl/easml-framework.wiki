```markdown
# 🧪 Guía para el Desarrollo de Nuevos Módulos

El framework E.A.S.M.L es extensible y permite la adición de nuevas amenazas. Para mantener la consistencia del laboratorio, cualquier módulo nuevo debe seguir estrictamente la arquitectura modular y el estándar de desarrollo del proyecto.

---

## 📁 Estructura Obligatoria del Directorio

Cada nuevo módulo debe alojarse en una carpeta propia dentro de `modulos/` utilizando la nomenclatura numérica secuencial (ej. `15_nombre_amenaza/`):

```text
modulos/XX_nombre/
├── README.md         # Teoría profunda, Tríada CIA, Controles CIS y diagramas
├── {nombre}.py       # Script principal de emulación asíncrona / secuencial
└── defensa.py        # Script de detección, mitigación y restauración limpia

```

---

## 🛠️ Estándar de Código para los Scripts

Para garantizar la compatibilidad con el motor asíncrono de la TUI (`core/tui.py`), los scripts de simulación y defensa deben cumplir con las siguientes reglas de diseño técnico:

### 1. Confinamiento Absoluto (`SAFE`)

* Está estrictamente prohibido realizar acciones fuera del directorio controlado `./directorio_pruebas/`.
* El script debe importar y validar las rutas compartidas a través de `core/common.py`.

### 2. Argumentos de Línea de Comandos Básicos

Todo script de emulación debe procesar de forma nativa mediante `argparse` o condicionales de control los siguientes argumentos obligatorios:

* `--help` / `-h`: Descripción educativa del vector de ataque y sus fases.
* `--clean`: Eliminación selectiva de todos los artefactos o mutaciones generadas exclusivamente por ese módulo, restaurando el estado previo del laboratorio.

### 3. Salida de Consola Explicativa (`EDU`)

* La salida estándar (`stdout`) debe ser detallada, imprimiendo paso a paso las fases de la simulación o defensa en líneas limpias.
* Evita el uso de animaciones complejas basadas en caracteres que rompan el buffer de logs de la TUI (`RichLog`/`TextLog`). Usa saltos de línea estándar `\n`.

---

## 📝 Plantilla Estándar para el `README.md` del Módulo

El archivo de documentación interna debe estructurarse bajo las siguientes secciones de análisis académico:

1. **Descripción Técnica:** Mecánica detallada del vector de ataque a nivel de sistema operativo.
2. **Impacto en Gobernanza (Tríada CIA):** Justificación de cuál de los tres pilares se degrada durante el ataque.
3. **Mecanismo de Mitigación (CIS Controls):** Relación directa con los controles globales aplicados en `defensa.py`.
4. **Diagrama de Flujo (Mermaid):** Representación visual paso a paso de las fases de ejecución de la amenaza y su contraparte defensiva.

```

```