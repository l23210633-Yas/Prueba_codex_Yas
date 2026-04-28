# Plantilla de Propuesta de Tarea (GitHub Classroom)

## 1) Título de la Práctica
**Diseño de Práctica Temática Pequeña en Terminal**

> Puedes personalizar el título final de tu propuesta. Ejemplos válidos:
> - **Mini Toolkit en ARM64**
> - **Asistente de Estudio en Terminal**
> - **Reporteador de Información del Sistema**
> - **Organizador de Archivos**
> - **Juego de Aprendizaje en Línea de Comandos**

---

## 2) Descripción General
En esta actividad **no vas a empezar por programar mucho**, sino por **diseñar y documentar** una propuesta clara de proyecto pequeño para terminal.

Tu objetivo será plantear una práctica temática que pueda desarrollarse en poco tiempo y con recursos limitados (por ejemplo, usando la versión gratuita de Codex u otra IA con límites de uso).

Debes elegir **un solo lenguaje principal** para tu propuesta:
- **ARM64 Assembly**
- **C**
- **Python**
- **Bash**

> **Nota importante sobre ARM64 Assembly:** úsalo solo si el programa será **muy pequeño** (por ejemplo: operaciones básicas, manejo simple de entrada/salida o utilidades mínimas de consola).

### Enfoque de la actividad
La prioridad es:
1. Definir el problema o necesidad.
2. Justificar por qué tu idea es útil.
3. Planear la estructura del repositorio.
4. Diseñar pruebas básicas.
5. Documentar decisiones técnicas antes de construir demasiado código.

### Restricciones del proyecto
Para mantener la práctica acotada y viable, **evita**:
- Frameworks grandes.
- APIs pagadas.
- Bases de datos.
- Servicios de nube.
- Contenedores (Docker, etc.).
- Dependencias complejas o difíciles de instalar.

---

## 3) Entregables del Estudiante
Tu repositorio debe incluir, como mínimo, los siguientes archivos:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Elementos opcionales:
- `src/`
- `scripts/`
- `tests/`

---

## 4) Estructura Recomendada del Repositorio
Usa esta estructura mínima como base:

```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

---

## 5) Contenido Esperado por Archivo

### `README.md`
Incluye:
- Nombre del proyecto.
- Lenguaje principal elegido.
- Descripción breve (3 a 6 líneas).
- Objetivo general.
- Alcance (qué sí incluye y qué no incluye).
- Instrucciones mínimas para ejecutar (si ya hay prototipo).

### `docs/propuesta.md`
Debe responder:
- ¿Qué problema resuelve tu práctica?
- ¿Quién sería el usuario objetivo?
- ¿Qué entradas recibe el programa?
- ¿Qué salidas produce?
- ¿Cuál es la funcionalidad mínima viable (MVP)?
- ¿Qué funciones/módulos consideras implementar primero?

### `docs/caso_de_uso.md`
Describe al menos:
- Un escenario realista de uso.
- Paso a paso de interacción del usuario con el programa.
- Resultado esperado.
- Posibles errores de usuario y cómo se comunicarían.

### `docs/estructura_repositorio.md`
Explica:
- Qué guarda cada carpeta/archivo.
- Convenciones de nombres (archivos, scripts, funciones).
- Flujo de trabajo propuesto (por ejemplo: documentar → prototipo → prueba).

### `docs/plan_de_pruebas.md`
Incluye una tabla simple de casos de prueba:
- ID de prueba.
- Entrada.
- Comportamiento esperado.
- Resultado esperado.
- Estado (Pendiente / En progreso / Validado).

Ejemplo de tabla:

| ID | Entrada | Comportamiento esperado | Resultado esperado | Estado |
|----|---------|-------------------------|--------------------|--------|
| P01 | argumento válido | procesa sin errores | salida con formato correcto | Pendiente |
| P02 | entrada vacía | muestra mensaje de ayuda | no se cae el programa | Pendiente |

---

## 6) Criterios de Evaluación (Rúbrica sugerida)

1. **Claridad de la propuesta (30%)**
   - Problema bien definido.
   - Objetivo específico y alcanzable.

2. **Calidad de documentación (30%)**
   - Archivos completos, ordenados y coherentes.
   - Redacción técnica clara.

3. **Viabilidad técnica (20%)**
   - Alcance pequeño y realista.
   - Lenguaje y herramientas apropiadas.

4. **Planeación de pruebas y estructura (20%)**
   - Casos de prueba útiles.
   - Estructura del repo consistente.

---

## 7) Requisitos de Alcance (muy importante)
Tu propuesta **debe ser pequeña**. Como guía:
- Tiempo estimado de implementación: **4 a 8 horas**.
- Máximo recomendado: **3 funcionalidades principales**.
- Sin dependencias no esenciales.
- Debe poder correrse localmente por terminal.

Si tu idea excede ese tamaño, reduce alcance con esta regla:
- “Primero versión mínima funcional, después mejoras opcionales”.

---

## 8) Entrega
1. Sube tu repositorio en GitHub Classroom con todos los documentos solicitados.
2. Verifica que los nombres de archivos coincidan exactamente con los indicados.
3. Asegúrate de que cualquier script de ejecución tenga permisos y pasos claros.

---

## 9) Plantilla breve para iniciar `docs/propuesta.md`

```md
# Propuesta de Proyecto

## Título tentativo

## Lenguaje principal
(ARM64 Assembly / C / Python / Bash)

## Problema que se desea resolver

## Usuario objetivo

## Objetivo general

## Funcionalidad mínima viable (MVP)

## Entradas y salidas esperadas

## Alcance
### Incluye
- 

### No incluye
- 

## Plan inicial de implementación (pasos cortos)
1.
2.
3.
```

---

## 10) Recomendación final del docente
Antes de codificar fuerte, valida que tu propuesta conteste con claridad:
- **qué** vas a construir,
- **para quién**,
- **por qué**,
- y **cómo comprobarás** que funciona.

Si esos puntos están bien documentados, el desarrollo técnico será mucho más ordenado y rápido.
