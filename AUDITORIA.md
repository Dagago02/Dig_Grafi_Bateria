# Auditoría técnica — Plataforma Batería de Riesgo Psicosocial

**Fecha:** 28 de noviembre de 2026
**Alcance:** backend (FastAPI + SQLAlchemy), motor de cálculo, frontend (React + Vite), Docker, pruebas y datos de la base local.
**Contexto:** la app corre en local, sin requisitos de seguridad. El objetivo es que **digitar encuestas físicas y graficarlas funcione bien y sin errores**.

---

## 1. Resumen ejecutivo

### Lo que está bien
- **El motor de cálculo es correcto.** Comparé el código contra cada tabla de `official_data/baremos_y_formulas_transformacion.md`: dirección de los 123 + 97 + 31 ítems, ítems por dimensión, factores de transformación, los 5 rangos de cada baremo (dimensiones, dominios, totales, extralaboral grupos 1 y 2, estrés y total general) y las fórmulas. **Todo coincide.** Además lo probé con 1.800 encuestas aleatorias contra una implementación de referencia independiente: mismos puntajes y mismos niveles de riesgo.
- Las preguntas filtro ("atiende clientes", "es jefe") ponen la dimensión en 0, como dice el manual.
- Dashboard, baremos por departamento y Excel solo incluyen participantes **completados**.
- El flujo completo (empresa → evaluación → participante → digitación → resultados → dashboard → Excel) funciona de punta a punta, en SQLite y en **PostgreSQL 15 real**.
- La arquitectura es adecuada para una app local: API REST + SPA + Postgres en Docker, con las respuestas originales separadas de los resultados (se pueden recalcular).

### Lo que hay que corregir (en orden)
| # | Problema | Impacto |
|---|---|---|
| BUG-01 | Las preguntas sin responder se califican como "Nunca" | Puntajes inventados si falta una respuesta |
| BUG-08 | Cambiar de Forma A↔B mezcla respuestas y deja resultados viejos | Resultados y gráficas incorrectas |
| BUG-10 | El Excel exporta datos **fijos inventados** (Bogotá, estrato 3, 8 horas…) | El entregable tiene datos falsos |
| BUG-07 | Los listados devuelven máximo 100 registros | Con más de 100 trabajadores "desaparecen" en Participantes y en el Dashboard |
| DATOS-1 | Categorías duplicadas en gráficas ("Soltero(a)" / "Soltero (a)", "M" / "Masculino") | Gráficas demográficas partidas |
| BUG-02/12 | El backend acepta cualquier valor y marca "completado" sin validar | Depende 100 % de que el frontend no falle |

El resto son mejoras de robustez y limpieza (secciones 3 a 6).

---

## 2. Pruebas creadas y cómo ejecutarlas

### Archivos nuevos o modificados (solo en `backend/tests/`, no toqué el código de la app)
| Archivo | Qué prueba |
|---|---|
| `tests/referencia_oficial.py` | **Implementación de referencia** que lee las tablas directamente del `.md` oficial. No importa nada de `app`. |
| `tests/test_motor_vs_documento_oficial.py` | 153 tests: cada tabla del código contra el `.md`, baremos sin huecos ni solapes, límites de cada rango, ejemplos oficiales del manual (34/56 → 60,7, etc.), extremos 0 y 100, y 1.800 encuestas aleatorias contra la referencia. |
| `tests/test_flujo_completo.py` | Flujo de punta a punta **igual que el Digitador** (mismos endpoints y valores): 8 participantes A/B en 2 áreas + 1 incompleto; verifica resultados individuales, sincronización de la ficha, idempotencia, dashboard, baremos por departamento, Excel, recálculo, filtros, reglas de negocio y borrados. Incluye los tests de los bugs. |
| `tests/test_excel_export.py` | **Corregido**: estaba desactualizado (esperaba ver en el Excel un participante no completado). Ahora verifica que sí sale el completado y no el pendiente. |

Los bugs están escritos como `xfail(strict=True)`: la suite queda verde, y **cuando se corrija un bug, su test empieza a pasar y pytest lo marca (XPASS) para que se quite la marca**. Así cada corrección queda protegida contra regresiones.

### Resultado
- Suite completa en SQLite: **183 pasan, 12 xfail (bugs documentados)**. Antes: 16 pasaban y 1 fallaba.
- Flujo completo y motor contra **PostgreSQL 15**: 166 pasan, 12 xfail.
- Frontend: `vite build` compila, pero `tsc` reporta 62 errores de tipos (sección 5).

### Comandos
```bash
# Desde la raíz del proyecto, en PowerShell, con la imagen del backend
# (contenedor desechable con SQLite temporal; NO toca tus datos)
docker run --rm -v "${PWD}/backend:/app" -v "${PWD}/official_data:/app/official_data:ro" -w /app dig_grafi_bateria-backend python -m pytest -q

# Alternativa: reconstruir el backend (copia los tests nuevos a la imagen) y ejecutar ahí
docker-compose build backend; docker-compose up -d backend
docker exec bateria_backend python -m pytest -q

# Contra un PostgreSQL de PRUEBAS (¡el test borra y recrea las tablas! nunca apuntar a bateria_db)
docker run -d --rm --name pg_test -e POSTGRES_PASSWORD=test -p 5499:5432 postgres:15-alpine
TEST_DATABASE_URL=postgresql+psycopg2://postgres:test@localhost:5499/postgres python -m pytest tests/test_flujo_completo.py
docker stop pg_test

# Ver por qué falla un bug documentado
python -m pytest tests/test_flujo_completo.py -k bug08 --runxfail
```

---

## 3. Hallazgos del backend

Severidad: 🔴 Alta (resultados incorrectos o pérdida de información) · 🟠 Media (errores o comportamientos confusos) · 🟡 Baja (limpieza).

### 🔴 BUG-01 — Respuestas faltantes se califican como "Nunca"
`app/calculations/intralaboral.py:198`, `extralaboral.py:64`, `estres.py:50` usan `answers_map.get(item, "Nunca")`. En un ítem directo, "Nunca" = 4 puntos (el máximo riesgo). Un participante sin respuestas sale "Riesgo muy alto".
El manual (sección 0, "Reglas de invalidación") dice que un ítem sin responder es dato perdido, que cada dimensión tiene un mínimo de ítems (algunas toleran 1 faltante, la mayoría ninguno) y que si no se cumple **no se calcula** la dimensión, ni su dominio, ni el total.
Hoy no impacta los reportes porque el frontend obliga a responder todo antes de "Completado" y solo se grafican los completados, pero cualquier dato faltante (importación, error de red, edición) produce un puntaje inventado sin aviso.
**Corrección:** marcar el ítem como faltante, aplicar la regla de mínimos por dimensión (las tablas 1.2, 2.2 y 3.2 ya traen la columna "Mínimo respondido") y guardar `puntaje_transformado = NULL` / `nivel_riesgo = "No calculable"` cuando no se cumpla. El estrés exige los 31 ítems.

### 🔴 BUG-08 — Cambiar de Forma A↔B mezcla respuestas y deja resultados viejos
- `calculator.py:40` agrupa las respuestas por `q.numero` **sin filtrar por la forma del participante**. Si existen respuestas de A y de B (los números 1–97 se repiten), gana la que aparezca última en la consulta, que no tiene orden garantizado.
- `upsert_res` (`calculator.py:63`) actualiza o crea resultados pero **nunca borra** los que ya no aplican. Al pasar de A a B quedan guardadas "Exigencias de responsabilidad del cargo", "Consistencia del rol" y "Relación con los colaboradores", y el dashboard las cuenta como si fueran de **Forma B**.
Lo comprobé: tras A → B el dashboard de B muestra esas 3 dimensiones, y al volver a A el cálculo usa respuestas de B.
**Corrección:** en `calculate_participant_results` filtrar `Question.forma == forma` para el intralaboral y borrar los `Result` del participante antes de insertar los nuevos (o borrar los que no se recalcularon). Opcional: al cambiar `tipo_forma` en el formulario, avisar que las respuestas del intralaboral anterior no se usarán.

### 🔴 BUG-10 — El Excel exporta datos fijos inventados
`app/reports/excel_exporter.py:176-193` escribe valores fijos para **todos** los participantes: ciudad "Bogotá", departamento "Cundinamarca", estrato `3`, vivienda "Propia", personas a cargo `1`, horas `8`, salario "Fijo", tipo de cargo deducido de la forma, "Años en el cargo" = años en la empresa, año de nacimiento `2026 - edad` y fecha de aplicación = fecha de creación de la evaluación.
Todas esas respuestas sí existen en la ficha (preguntas 7, 8, 9, 10, 11, 14, 15, 18 y 19), así que el Excel entregable contiene datos falsos.
**Corrección:** leer las respuestas de `datos_generales` del participante (como hace `dashboard_stats.py` con `answers_by_part`) y escribir el valor real de cada pregunta.

### 🟠 BUG-07 — Los listados devuelven máximo 100 registros
`participants.py:66`, `evaluations.py:44` y `companies.py:28` tienen `limit=100` por defecto, y el frontend nunca envía `limit` ni pagina. Con más de 100 trabajadores:
- la pantalla Participantes muestra solo 100,
- el Dashboard inicial cuenta como máximo 100 participantes y 100 completados.
El dashboard de resultados y el Excel **no** tienen este problema (no usan el límite).
**Corrección rápida:** subir el límite por defecto (p. ej. `limit: int = 5000`). **Mejor:** un endpoint `/participants/count` para el Dashboard y paginación en la tabla.

### 🟠 BUG-02 — Se acepta cualquier valor como respuesta
`answers.py:30-46` guarda el texto tal cual y `likert.py:40` convierte lo que no reconoce en `0`. Un "7", un "si" o un error de tipeo en un ítem directo se califica como "Siempre" = 0 puntos, sin aviso.
**Corrección:** validar contra las opciones de la pregunta (`Question.opciones`, o la escala del JSON) y responder 422 con el número de la pregunta.

### 🟠 BUG-12 — El backend marca "completado" sin validar
`answers.py:49` acepta cualquier `estado_evaluacion` (incluso "terminado" o "completado" con cero respuestas). La validación de las 4 secciones existe solo en `Digitador.tsx` (`isFullyCompleted`).
**Corrección:** validar en el backend que el estado sea uno de los 3 permitidos y, para "completado", que estén las 4 secciones completas (respetando las preguntas filtro). Pendientes.md, punto 3, lo pide.

### 🟠 BUG-03 — `question_id` inexistente produce error 500
`answers.py` no verifica que la pregunta exista; PostgreSQL rechaza la llave foránea y **se pierde todo el lote** con un error 500 genérico.
**Corrección:** cargar los ids válidos una vez y responder 422 indicando cuál no existe.

### 🟠 BUG-04 — `/results/evaluation/{id}/summary` siempre devuelve ceros
`results.py:108` busca `tipo_resultado == "total:general"`, `"total:intralaboral"`, etc., pero el calculador guarda `tipo_resultado="general"` con `nombre_target` = "intralaboral", "extralaboral", "estres" o "total_general". El frontend no usa este endpoint hoy.
**Corrección:** filtrar por `tipo_resultado == "general"` y `nombre_target`, o eliminar el endpoint.

### 🟠 BUG-05 — Una empresa "inactivo" sí permite crear evaluaciones
`evaluations.py:23` compara con `"inactiva"`/`"archivada"`, pero `Companies.tsx` solo ofrece `"activo"`/`"inactivo"`. `Evaluations.tsx:314` tiene el mismo error, así que la regla de Pendientes.md (punto 5) no funciona.
**Corrección:** unificar los valores (idealmente un `Enum` en el schema) y comparar con `"inactivo"`.

### 🟠 BUG-06 — Borrar una empresa con evaluaciones da error 500
`companies.py:79`: la relación no tiene cascada y la llave foránea es `RESTRICT`, así que la base rechaza el borrado y el usuario ve "Error al eliminar".
**Corrección:** responder 409 con un mensaje claro ("La empresa tiene N evaluaciones"), o borrar en cascada con confirmación.

### 🟠 BUG-11 — Año de nacimiento sin validar
`answers.py:61` calcula `edad = año_actual - valor`. Si el digitador escribe la edad (35) en vez del año, la edad queda en 1991 y el participante cae en el rango "Más de 55 años".
**Corrección:** aceptar solo años entre 1930 y (año actual − 14). En el frontend, `min`/`max` en el input y un mensaje de ayuda.

### 🟠 Otros puntos del backend
- **Los errores de cálculo se ocultan.** `answers.py:75-78` hace `except Exception: pass`, y `calculate-evaluation` solo hace `print`. Si el cálculo falla, el usuario ve "guardado" pero los resultados quedan viejos. Recomendación: registrar el error con `logging` y devolver una advertencia en la respuesta.
- **Un GET modifica datos.** `GET /results/participant/{id}` (`results.py:58`) recalcula y escribe en cada consulta, y el Excel también recalcula a cada participante. Funciona, pero es lento con muchos participantes y mezcla lectura con escritura. Recomendación: calcular solo al guardar respuestas o al pulsar "Recalcular", y que los GET solo lean.
- **Fallback silencioso a SQLite** (`app/db/session.py:6-10`): si falta el driver de PostgreSQL, la app guarda en un archivo `local.db` dentro del contenedor **sin avisar**, y los datos se pierden al recrear el contenedor. Pasa, por ejemplo, si alguien actualiza SQLAlchemy a 2.1 (cambia el driver por defecto de `postgresql://`; me ocurrió en las pruebas). Recomendación: quitar el fallback o usar `postgresql+psycopg2://` explícito en `DATABASE_URL`.
- **No se usan las migraciones.** La base en vivo no tiene tabla `alembic_version`, así que las tablas se crearon por otra vía y Alembic no conoce su estado. Si un modelo cambia (p. ej. agregar `nivel_ocupacional`), no habrá cómo migrar sin riesgo. Recomendación: `alembic stamp head` sobre la base actual (tras verificar que coincide con `001_initial_schema.py`) y ejecutar `alembic upgrade head` al arrancar el contenedor.
- **Las preguntas que salen del JSON no se desactivan.** `seed_questions_from_json` crea y actualiza, pero nunca marca `activa=False` las que ya no están. En tu base hay 2 huérfanas de una versión anterior: `FA_90106` y `FA_90115`, con el mismo `numero` que las preguntas filtro (ver sección 6).
- `questionnaire_service.py:98-99`: `total_seeded += 1` duplicado (el contador del seed sale inflado; es solo cosmético).
- Bloques sin efecto: `questionnaire_service.py:217-220` (un `if` que nunca se cumple) y `q["db_id"] = qid` repetido.
- `seeds.py` carga preguntas "[PREGUNTA DE PRUEBA]" con códigos `TEST_*`. Si alguien lo ejecuta, aparecen en el cuestionario. Conviene eliminarlo o moverlo a `tests/`.

### 🟡 BUG-09 — Redondeo
El manual pide redondeo estándar (",25 → ,3"), pero Python `round()` usa redondeo bancario: 1/16 × 100 = 6,25 → **6,2**. Revisé todos los baremos y **ningún nivel de riesgo cambia** por esto (los empates solo ocurren en x,25 / x,75 y ninguno cae justo en un límite), pero el puntaje mostrado puede diferir en 0,1 del cálculo manual.
**Corrección:** una función `round1()` con `Decimal(...).quantize(Decimal("0.1"), ROUND_HALF_UP)` usada en todo el motor (hay una lista para copiar en `tests/referencia_oficial.py`).

### 🟡 Verificación manual recomendada — ítems 19 y 22 del cuestionario de estrés
El código coincide con el `.md` (ítem 19 en el grupo de peso 6 e ítem 22 en el de peso 3). Sin embargo, de memoria, la Tabla 4 del manual del cuestionario de estrés (3.ª versión) los asigna al revés: 22 en el grupo 6/4/2/0 y 19 en el grupo 3/2/1/0. No pude confirmarlo porque esa página de `baremos.pdf` está escaneada como imagen. **Revisar la tabla impresa**; si el `.md` tiene un error, hay que corregir el `.md` y `estres.py` (los tests detectarán cualquier diferencia entre ambos).

---

## 4. Revisión de arquitectura

### Estado actual
```
React (Vite, :5173) ──HTTP/JSON──> FastAPI (:8000) ──SQLAlchemy──> PostgreSQL 15 (volumen Docker)
                                        │
                                        └── lee official_data/*.json (preguntas) en modo lectura
```
- **Modelo de datos:** `Company → Evaluation → Participant → Answer` (respuestas originales) y `Result` (calculados, con `algorithm_version`). La separación respuesta/resultado es correcta y permite recalcular.
- **Motor:** módulos puros (`intralaboral.py`, `extralaboral.py`, `estres.py`) sin acceso a base de datos. Fáciles de probar. Muy bien.
- **Cuestionarios:** la estructura se sirve desde los JSON oficiales y se le inyectan los ids de la base. Funciona.

### Recomendaciones de arquitectura (de mayor a menor beneficio)
1. **Una sola "regla de completitud" en el backend.** Una función `estado_secciones(participante)` que devuelva, por sección, cuántas preguntas aplican y cuántas faltan (respetando filtros). La usarían el endpoint de guardado (BUG-12), el motor (BUG-01) y el frontend (mostrar "faltan 3 en Extralaboral").
2. **Derivar la forma y el grupo ocupacional de la pregunta 14 de la ficha** (el `.md`, sección 7, lo recomienda). Hoy `tipo_forma` se elige a mano al crear el participante y nada verifica que coincida con la P14. Un "Operario" digitado como Forma A recibe el cuestionario y los baremos equivocados. Como mínimo: mostrar una advertencia si la P14 contradice la forma.
3. **Calcular en un solo lugar.** Recalcular al guardar respuestas (y con el botón "Recalcular"), y que dashboard, Excel y GET solo lean `Result`. Borrar los resultados obsoletos en cada recálculo (BUG-08).
4. **Valores controlados con `Enum`** en los schemas: estado de empresa, estado de evaluación, estado del participante, forma. Evita BUG-05 y errores de tipeo.
5. **Una sola fuente para los datos demográficos.** Hoy existen en dos lugares: el formulario del participante (sexo "M", estado civil "Soltero(a)", nivel "Profesional") y la ficha ("Masculino", "Soltero (a)", "Profesional completo"). La ficha sobrescribe al formulario y salen categorías duplicadas en las gráficas. Recomendación: dejar en el formulario solo cédula, nombre, forma y evaluación, y tomar todo lo demográfico de la ficha.
6. **Configuración en JSON** (el `.md`, sección 8.2, lo sugiere): los baremos, ítems y factores están escritos a mano en Python. Funciona y ya está protegido por los tests nuevos, así que es opcional.
7. **Copias de seguridad automáticas.** Los datos viven en un volumen Docker de un solo equipo. Recomendación: un script (o tarea programada de Windows) que ejecute diariamente el `pg_dump` de `GUIA_BACKUP.md` y guarde el archivo con la fecha en otra carpeta o disco.
8. **Pruebas en el arranque.** Agregar `pytest` como paso del `Dockerfile` (o un script `run_tests.bat`) para correr la suite antes de cada entrega.

---

## 5. Hallazgos del frontend

### 🟠 TypeScript: 62 errores que el build no muestra
`npm run build` ejecuta solo `vite build`, que **no verifica tipos**; por eso compila. `npx tsc --noEmit` reporta 62 errores:
- `pages/Digitador.tsx:50-51`: propiedad `escala_respuesta` declarada dos veces. Línea 364: `pb: '16px'` no es CSS válido (el padding inferior no se aplica; debería ser `paddingBottom`).
- `components/Dashboard.tsx` importa un tipo `DashboardStats` que no existe.
- Gráficas de Recharts: firmas de `formatter` incompatibles con Recharts 3 (BarChartCard, PieChartCard, RiskGroupedBarChart, ConsolidatedRiskChart). Hoy funcionan, pero conviene tiparlas bien.
- `utils/external-parsers/storage.ts` importa módulos que no existen (`idb-keyval`, `uuid`, `@/types/...`). Es código muerto, porque nadie lo importa; se puede borrar.
- Unos 25 imports o variables sin usar.

**Recomendación:** cambiar el script a `"build": "tsc --noEmit && vite build"` después de corregirlos, para que un error de tipos no llegue al usuario.

### 🟠 Otros puntos del frontend
- **`components/charts/RiskStackedBarChart.tsx:43`** — `...item` va **después** de los porcentajes y los sobrescribe con los conteos crudos, así que el gráfico mostraría conteos con el símbolo %. Hoy **no se usa** en ninguna pantalla (sí se usa `RiskGroupedBarChart`, que está bien). Borrarlo o corregirlo antes de reutilizarlo.
- **"Guardar y Siguiente"** (`Digitador.tsx:501`) cambia de pestaña sin esperar a que termine el guardado. Si falla, el mensaje de error aparece ya en otra sección. Recomendación: `await saveAnswers()` y cambiar de pestaña solo si salió bien.
- **No hay autoguardado ni aviso al salir.** Si se cierra la pestaña o se pulsa "Volver" a mitad de una encuesta de 123 preguntas, se pierde lo no guardado. Recomendación: guardar borrador al cambiar de sección (ya ocurre con "Siguiente") y un aviso `beforeunload` si hay cambios sin guardar.
- **Productividad del digitador:** para digitar papel rápido, conviene navegar con teclado (teclas 0–4 para marcar la opción y avance automático a la siguiente pregunta) y resaltar las preguntas sin responder al pulsar "Marcar como completado".
- **Pestaña Estrés del dashboard:** las barras "Fisiológicos / Psicoemocionales / Cognitivos / Sociales" **siempre salen vacías**. El motor no calcula esas subescalas porque el manual dice que no se baremizan (sección 4 del `.md`). Recomendación: quitar esas barras y dejar solo el consolidado, o calcularlas solo como descriptivas si se requieren.
- **Porcentajes que no suman 100.** `dashboardUtils.ts` redondea cada nivel por separado (33 + 33 + 33 = 99). Es menor; se puede ajustar el último valor para que sume 100.
- **Ayuda de la ficha:** el JSON dice "Ingrese 0 si lleva menos de 1 año" (P12 y P15) y `Pendientes.md` pide "escriba 1". Unificar el criterio; el backend acepta ambos.

---

## 6. Datos actuales en tu base (`bateria_db`, solo lectura)

Hice únicamente consultas `SELECT`; no se modificó nada.
- 3 empresas, 3 evaluaciones, 31 participantes (30 completados), 5.938 respuestas y 1.018 resultados. **Los 30 completados parecen datos demo** generados por `seed_demo_data.py`: tienen respuestas de estrés "Casi nunca" (opción que no existe en ese cuestionario) y las preguntas filtro respondidas con valores Likert en lugar de Sí/No.
- **Preguntas huérfanas** `FA_90106` y `FA_90115` (de una versión anterior del JSON). Tienen el mismo `numero` que las preguntas filtro reales (`FA_FILTRO_90106` y `FA_FILTRO_90115`). Con datos digitados desde la app no estorban (nadie responde las huérfanas), pero en los datos demo pisan el valor del filtro. Antes de cargar datos reales:
  ```sql
  -- Revisar primero cuántas respuestas tienen:
  SELECT q.codigo, count(a.id) FROM questions q LEFT JOIN answers a ON a.question_id=q.id
  WHERE q.codigo IN ('FA_90106','FA_90115') GROUP BY 1;
  -- Si solo son de datos demo: borrar esas respuestas y desactivar las preguntas
  -- DELETE FROM answers WHERE question_id IN (SELECT id FROM questions WHERE codigo IN ('FA_90106','FA_90115'));
  -- UPDATE questions SET activa=false WHERE codigo IN ('FA_90106','FA_90115');
  ```
- **Categorías duplicadas confirmadas:** estado civil "Soltero(a)" y "Soltero (a)"; nivel educativo "Profesional" y "Profesional completo".
- **Recomendación:** antes de digitar encuestas reales, hacer un backup y empezar con una base limpia (o borrar las empresas demo), para que los datos de prueba no se mezclen con los reales.

---

## 7. Plan de acción sugerido

**Fase 1 — Antes de digitar encuestas reales (1–2 días)**
1. BUG-10: Excel con los datos reales de la ficha.
2. BUG-08: filtrar por forma en el cálculo y borrar resultados obsoletos.
3. BUG-07: subir el límite de los listados.
4. Unificar las categorías demográficas (tomarlas de la ficha) y limpiar los datos demo y las preguntas huérfanas.
5. BUG-05: estado "inactivo" de empresa.
6. Verificar en el manual impreso los ítems 19 y 22 del estrés.

**Fase 2 — Robustez (2–3 días)**
7. BUG-01, BUG-02, BUG-12: validación de respuestas y de completitud en el backend.
8. BUG-03, BUG-06, BUG-11: errores claros en lugar de 500 y validación del año de nacimiento.
9. Advertencia si la P14 contradice la forma.
10. Registrar los errores de cálculo en lugar de ocultarlos.

**Fase 3 — Calidad (opcional)**
11. Corregir los 62 errores de TypeScript y activar `tsc` en el build.
12. Redondeo half-up (BUG-09), BUG-04, limpieza de código muerto.
13. Backups automáticos, `alembic stamp head`, ejecución de pruebas en cada entrega.
14. Mejoras del digitador (teclado, autoguardado, aviso al salir).

Cada bug tiene su test. Al corregirlo, se quita la marca `@pytest.mark.xfail` de su test y ese test queda protegiendo la corrección.
